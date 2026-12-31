# Technical Concepts

This guide explains the core abstractions, protocols, and runtime mechanisms that power Pydantic AI. Each concept appears here once as the primary reference for the rest of this guide.

## Concept Map

![Core technical concept map](./diagrams/concept-map.svg)

## Concept Summary

| Concept | Purpose | Key Symbols | Primary File |
|---|---|---|---|
| Typed Agent & DI | Parameterizes dependencies and validated outputs | `Agent`, `RunContext` | `pydantic_ai/agent/__init__.py` |
| Graph Loop | Executes runs as typed state transitions | `GraphAgentState`, `GraphAgentDeps` | `pydantic_ai/_agent_graph.py` |
| Message & Event Protocol | Normalizes prompts, responses, and stream deltas | `ModelMessage`, `AgentStreamEvent` | `pydantic_ai/messages.py` |
| Model, Provider & Profile | Splits wire translation, auth, and model facts | `Model`, `Provider`, `ModelProfile` | `pydantic_ai/models/__init__.py` |
| Tools & Toolsets | Discovers, validates, and runs tool calls | `AbstractToolset`, `ToolManager` | `pydantic_ai/toolsets/abstract.py` |
| Structured Output | Constrains and validates final model outputs | `ToolOutput`, `NativeOutput`, `OutputSchema` | `pydantic_ai/output.py` |
| Capabilities & Hooks | Composes instructions, tools, and middleware | `AbstractCapability`, `CapabilityOrdering` | `pydantic_ai/capabilities/abstract.py` |
| Usage & Cancellation | Tracks tokens, enforces budgets, cancels cleanly | `RunUsage`, `UsageLimits`, `RunCancellation` | `pydantic_ai/usage.py` |
| Durability & UI Adapters | Replays workflows and streams frontend protocols | `BaseDurabilityCapability`, `UIAdapter` | `pydantic_ai/durable_exec/_base.py` |

## Typed Agent and Dependency Injection

`Agent[AgentDepsT, OutputDataT]` is generic over its Dependency Injection (DI) container type and final output type. Tools, dynamic instructions, and output validators receive `RunContext[AgentDepsT]`, which exposes dependencies, messages, and usage.

```python
from pydantic_ai import Agent, RunContext

agent = Agent('test', deps_type=dict[str, str])


@agent.instructions
def add_user(ctx: RunContext[dict[str, str]]) -> str:
    return f"User role: {ctx.deps['role']}"


result = agent.run_sync('Hi', deps={'role': 'admin'})
assert isinstance(result.output, str)
```

## Graph-Driven Agent Loop

`build_agent_graph()` constructs a graph state machine over `GraphAgentState` and `GraphAgentDeps`. The state object stores serializable run state, while the deps object holds live runtime objects.

- **UserPromptNode**: Sanitizes message history, handles resumed deferred tool results, and appends the user prompt.
- **ModelRequestNode**: Represents one model step, runs `before_model_request`, and retries attempts on transient errors.
- **CallToolsNode**: Processes tool calls under `end_strategy` and either loops to `ModelRequestNode` or finishes.
- **SetFinalResult**: Ends a `run_stream()` run when streaming already committed the final output.

## Normalized Message and Event Protocol

The message module defines `ModelMessage` as a union of `ModelRequest` and `ModelResponse`. Every provider adapter translates between this normalized protocol and vendor wire payloads.

| Message Type | Common Parts | Role |
|---|---|---|
| `ModelRequest` | `SystemPromptPart`, `UserPromptPart`, `ToolReturnPart`, `RetryFeedbackPart` | Inputs sent to the model |
| `ModelResponse` | `TextPart`, `ThinkingPart`, `ToolCallPart`, `NativeToolCallPart` | Outputs received from the model |

During streaming or tool execution, `RunContext.emit()` pushes events onto `EventStreamBuffer` inside `GraphAgentState`. Node streams drain that buffer into `run_stream_events()` or UI adapters.

## Model, Provider, and Profile Split

Pydantic AI splits LLM connectivity into three independent layers in `models/`, `providers/`, and `profiles/`.

1. `infer_model()` parses a `'provider:model'` string and resolves the matching model and provider classes.
2. `Provider` owns authentication (`credential_env_vars`), HTTP clients, and `canonical_system`.
3. `ModelProfile` is a `TypedDict` of model-family facts such as `supports_json_schema_output`.
4. `Model` translates normalized `ModelMessage` lists into API requests using the active `ModelProfile`.

`Provider.canonical_system` and `shares_server_state_with()` prevent replaying encrypted reasoning or server IDs to incompatible endpoints.

## Tools, Toolsets, and Execution Strategies

`AbstractToolset` defines how tools are listed (`get_tools`) and executed (`call_tool`). Built-in wrappers such as `PrefixedToolset` and `ApprovalRequiredToolset` compose around leaf toolsets like `FunctionToolset`.

During a step, `ToolManager` collects tools into `ToolsetTool` entries with Pydantic Core `SchemaValidator` instances. `process_tool_calls()` in `_tool_execution.py` then runs calls according to `end_strategy`:

| `end_strategy` | Behavior When Output and Function Tools Co-occur |
|---|---|
| `'graceful'` (default) | Runs function tools before the output tool, then validates output |
| `'early'` | Runs output tools first and skips function tools if an output succeeds |
| `'exhaustive'` | Runs all tools in parallel and picks the first valid output in emission order |

Unresolved `ApprovalRequired` or `CallDeferred` calls pause the run and return `DeferredToolRequests` instead of failing.

## Structured Output and Validation

`OutputSpec` configures how the agent extracts and validates `OutputDataT` in `_output.py`.

| Output Marker | Mechanism | When Used |
|---|---|---|
| `ToolOutput` | Registers a JSON-schema tool call (`final_result`) | Default (`output_mode='auto'`) when models support tools |
| `NativeOutput` | Uses the provider's native JSON-schema response mode | Models setting `supports_json_schema_output=True` |
| `PromptedOutput` | Injects JSON schema instructions into the prompt | Models without tool or native schema support |
| `TextOutput` | Passes plain text to a custom parser function | Custom text post-processing |

```python
from pydantic import BaseModel

from pydantic_ai import Agent, ModelRetry, RunContext

class Score(BaseModel):
    value: int

agent = Agent('test', output_type=Score)

@agent.output_validator
def check_range(ctx: RunContext[None], output: Score) -> Score:
    if output.value < 0:
        raise ModelRetry('Score must be non-negative')
    return output

assert agent.run_sync('Score this').output.value == 0
```

Raising `ModelRetry` sends `RetryFeedbackPart` back to the model until retries exhaust and raise `OutputRetriesExceeded`.

## Capabilities and Middleware Hooks

`AbstractCapability` in `capabilities/abstract.py` packages reusable instructions, tools, model settings, and lifecycle hooks. Multiple capabilities compose as middleware layers ordered by `CapabilityOrdering`.

Each hook stage runs in a fixed order: wrapper enter, `before_*`, the operation, `after_*`, and wrapper exit. On failure, `on_*_error` runs instead of `after_*`. Standalone capabilities like compaction, guardrails, and sandboxes live in `src/pydantic_ai_harness/`.

## Usage Limits, Reservations, and Cancellation

`RunUsage` aggregates `RequestUsage` counters (input, output, and cache tokens plus requests) across every model request. `UsageLimits` enforces token, cost, and request caps by reserving requests and tool calls before execution.

First-party cancellation uses `CancellationToken` backed by `_cancel.RunCancellation`. It cancels the driving task, records completed sibling tool returns, and raises `RunCancelled` with message history intact.

## Durable Execution and UI Adapters

`BaseDurabilityCapability` adapts `Model` requests and `AbstractToolset` calls into deterministic activities for Temporal, DBOS, Prefect, and Hatchet. It replays recorded side effects and events in call order.

`UIAdapter` in `ui/_adapter.py` bridges an `Agent` run to frontend streaming protocols such as AG-UI and Vercel AI. It sanitizes client-submitted message histories before starting the run.
