# Architecture and End-to-End Flow

Pydantic AI separates a lightweight core agent loop from optional provider Software Development Kits (SDKs), durable execution engines, and user interface adapters. This guide maps the repository workspace and traces one agent run from entry to validated output.

## Workspace Overview

The root `pyproject.toml` defines a `uv` workspace with seven member packages. Users install `pydantic-ai` for common providers and tools, or `pydantic-ai-slim` with only chosen extras.

```text
pydantic-ai/
├── pyproject.toml                 # Root meta-package, uv workspace, Ruff/Pyright/pytest config
├── Makefile                       # Install, lint, typecheck, test, and integration recipes
├── pydantic_ai_slim/              # Core framework package (pydantic_ai)
│   └── pydantic_ai/
│       ├── agent/                 # Public Agent facade and _PreparedAgentRun lifecycle
│       ├── _agent_graph.py        # Three-node graph loop, GraphAgentState, GraphAgentDeps
│       ├── messages.py            # Normalized ModelRequest, ModelResponse, and stream events
│       ├── models/                # Model adapters translating normalized messages to wire APIs
│       ├── providers/             # Auth, HTTP clients, base URLs, and canonical_system
│       ├── profiles/              # Model-family capabilities and schema quirks
│       ├── toolsets/              # Tool containers, wrappers, and dynamic toolsets
│       ├── capabilities/          # Composable middleware hooks and extensions
│       ├── durable_exec/          # Temporal, DBOS, Prefect, and Hatchet adapters
│       └── ui/                    # AG-UI and Vercel AI protocol adapters
├── pydantic_graph/                # Typed state-machine engine driving the agent loop
├── pydantic_evals/                # Dataset and evaluator toolkit for stochastic runs
├── clai/                          # Built-in terminal chat CLI
├── src/pydantic_ai_harness/       # Official capability SDK (compaction, guardrails, sandboxes)
├── src/pydantic_ai_pax/           # Capability-aware streaming terminal client
├── examples/                      # Runnable example apps (pydantic_ai_examples)
├── docs/                          # Published documentation (tested by tests/test_examples.py)
├── agent_docs/                    # Contributor architecture and invariant guides
├── scripts/                       # Complexity, test-wait, and typecheck helper scripts
└── tests/                         # Unit, snapshot, VCR cassette, and integration tests
```

## System Architecture

![Pydantic AI workspace and core architecture](./diagrams/architecture.svg)

| Component | Responsibility | Key Files & Symbols |
|---|---|---|
| Agent Facade | Owns construction, run methods, and resource lifecycle | `pydantic_ai/agent/__init__.py` (`Agent`, `_PreparedAgentRun`), `agent/abstract.py` (`AbstractAgent`) |
| Agent Graph Loop | Drives prompt setup, model steps, and tool calls | `pydantic_ai/_agent_graph.py` (`UserPromptNode`, `ModelRequestNode`, `CallToolsNode`), `pydantic_graph/` (`GraphRun`) |
| Message & Event Protocol | Defines normalized history parts and stream events | `pydantic_ai/messages.py` (`ModelRequest`, `ModelResponse`, `AgentStreamEvent`) |
| Models, Providers & Profiles | Translates wire formats, handles auth, tracks model quirks | `models/__init__.py` (`Model`, `infer_model`), `providers/__init__.py` (`Provider`), `profiles/__init__.py` (`ModelProfile`) |
| Tools & Toolsets | Registers, validates, and executes tool calls | `tools.py` (`Tool`), `toolsets/abstract.py` (`AbstractToolset`), `tool_manager.py` (`ToolManager`), `_tool_execution.py` |
| Output Processing | Builds output schemas and runs output validators | `output.py` (`ToolOutput`, `NativeOutput`, `PromptedOutput`), `_output.py` (`OutputSchema`) |
| Capabilities & Harness | Injects instructions, tools, and middleware hooks | `capabilities/abstract.py` (`AbstractCapability`), `src/pydantic_ai_harness/` |
| Durable Execution | Wraps model calls and tools as replay-safe units | `durable_exec/_base.py` (`BaseDurabilityCapability`), `temporal/`, `dbos/`, `prefect/`, `hatchet/` |
| UI & CLI Surfaces | Bridges runs to frontend streams and terminals | `ui/_adapter.py` (`UIAdapter`), `clai/`, `src/pydantic_ai_pax/` |
| Evaluations | Runs datasets and scores agent outputs | `pydantic_evals/pydantic_evals/dataset.py` (`Dataset`, `Case`) |

## Concrete End-to-End Trace

The runnable snippet below defines an agent with Dependency Injection (DI), a tool, and a Pydantic output model. It runs offline using `TestModel`.

```python
from pydantic import BaseModel

from pydantic_ai import Agent, RunContext
from pydantic_ai.models.test import TestModel


class CityInfo(BaseModel):
    city: str
    note: str


agent = Agent('test', deps_type=str, output_type=CityInfo)


@agent.tool
def get_note(ctx: RunContext[str]) -> str:
    return f'Checked {ctx.deps}'


result = agent.run_sync('Describe Paris', deps='travel-db')
assert isinstance(result.output, CityInfo)
```

![End-to-end agent run flow](./diagrams/end-to-end-flow.svg)

1. `AbstractAgent.run_sync()` enters an `anyio` event loop and delegates to `AbstractAgent.run()`.
2. `AbstractAgent.run()` calls `Agent.iter()` and iterates every graph node until the run finishes.
3. `Agent.iter()` calls `_prepare_run()`, resolving the model, output schema, toolsets, and capabilities into `_PreparedAgentRun`.
4. `_PreparedAgentRun.open()` enters capability lifecycles, toolsets, and `wrap_run` hooks. It then starts the graph at `UserPromptNode`.
5. `UserPromptNode.run()` cleans prior message history, appends `UserPromptPart`, and transitions to `ModelRequestNode`.
6. `ModelRequestNode.run()` resolves instructions, tools, and usage limits. It then calls `Model.request()` with `Provider` credentials and `ModelProfile` rules.
7. `Model.request()` returns a `ModelResponse` containing tool-call parts and usage data, then transitions to `CallToolsNode`.
8. `CallToolsNode.run()` dispatches parts to `process_tool_calls()` and `ToolManager`.
9. `ToolManager` validates arguments for the tool, executes it with `RunContext`, and records a `ToolReturnPart`.
10. When the model calls the output tool, `OutputSchema` validates `CityInfo`. It returns `End(FinalResult)` wrapped in `AgentRunResult`.

For detailed mechanics of each abstraction in this trace, see [02-technical-concepts.md](./02-technical-concepts.md).
