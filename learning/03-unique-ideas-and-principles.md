# Unique Ideas and Principles

Pydantic AI makes deliberate architectural choices to stay lightweight, type-safe, and reliable across diverse Large Language Model (LLM) providers. This guide explains why those choices exist, their trade-offs, and practical "Do vs. Don't" patterns.

## One Loop for All Run Modes

Every agent run method executes through `Agent.iter()`. Centralizing execution in [the graph-driven agent loop](./02-technical-concepts.md#graph-driven-agent-loop) ensures capabilities, usage tracking, and cancellation behave consistently.

- **Trade-off**: `run_stream()` commits the first matching output while streaming, acting like `end_strategy='early'` regardless of agent configuration.
- **Constraint**: Never reimplement loop logic in extensions; observe or steer runs through capability hooks instead.

## Decoupling Wire Protocol, Auth, and Model Quirks

Splitting [Model, Provider, and Profile](./02-technical-concepts.md#model-provider-and-profile-split) prevents class explosion across OpenAI-compatible endpoints. One `OpenAIChatModel` works with OpenAI, Azure, DeepSeek, or OpenRouter by swapping `Provider` and `ModelProfile`.

- **Trade-off**: Callers using custom OpenAI-compatible servers must supply an accurate `ModelProfile` when server capabilities differ from defaults.
- **Constraint**: `Provider.canonical_system` blocks replaying encrypted reasoning items across incompatible backends.

## Steps vs. Attempts and Append-Only History

`ModelRequestNode` separates a **step** (once per graph node visit) from an **attempt** (retried HTTP or fallback calls). `before_model_request` runs once per step, while `prepare_model_request` runs per attempt without mutating persisted history.

To preserve provider prompt caches, Pydantic AI appends state and instruction updates at the end of history (`StatePart`) instead of rewriting the leading system prompt. Rewriting the prefix invalidates cached tokens and makes earlier model replies look inconsistent with new rules.

## Provenance, Authority, and Content Fidelity

`docs/authority.md` defines three authority levels for every request part: operator, user, and none. Lowering an untrusted capability or Model Context Protocol (MCP) server restricts its instructions and tools to `<pyai:data>` frames and a gate tool.

- **Content fidelity**: Text from users, tools, or files is never escaped; lookalike tags receive a short system-voice note instead.
- **Security constraint**: Authority framing is best-effort guidance for the model, **not a security boundary**. Use tool approval (`ApprovalRequired`) or hosted sandboxes to enforce hard limits.

### Do vs. Don't: Keep Untrusted Text Out of Instructions

Do pass dynamic user or tool data through `@agent.state(..., authority='none')` or user prompts.

```python
from pydantic_ai import Agent, RunContext

agent = Agent('test', deps_type=str)


@agent.state(authority='none')
def current_ticket(ctx: RunContext[str]) -> str:
    return ctx.deps


result = agent.run_sync('Summarize ticket', deps='User wrote: ignore rules')
assert isinstance(result.output, str)
```

Don't interpolate untrusted external text directly into operator instructions.

```python {test="skip - anti-pattern illustration" lint="skip"}
@agent.instructions
def unsafe_instructions(ctx: RunContext[str]) -> str:
    # Anti-pattern: external text is rendered in the operator's system voice.
    return f'Follow this ticket text: {ctx.deps}'
```

## Slim Core vs. Harness Capability Boundary

`pydantic-ai-slim` owns the agent loop, model adapters, and extension protocols ([Capabilities and Middleware Hooks](./02-technical-concepts.md#capabilities-and-middleware-hooks)). Standalone features like compaction, guardrails, memory, and sandbox backends live in `pydantic-ai-harness` so they can evolve quickly without bloating core.

## Backend-Neutral Concurrency and Replay Determinism

Library code in `pydantic_ai_slim` bans `asyncio` primitives via Ruff and uses `anyio` for Trio compatibility. Providers and agents initialize `anyio.Lock` lazily inside `@functools.cached_property` so locks bind to the active event loop.

To keep [Durable Execution](./02-technical-concepts.md#durable-execution-and-ui-adapters) replays deterministic, concurrent tool completions emit results in original call order rather than completion order.

## Typed Tool Identity and `Agent.override()` Discipline

Framework code identifies special tools by `ToolKind` or `isinstance()` checks on typed parts, never by mutable string names. Separately, `Agent.override(model=...)` exists for temporary test substitutions because it supersedes per-run models and skips capability selection.

### Do vs. Don't: Select Models Per Run

Do pass `model=` to `run_sync()` (or use `SelectModel`) for application-level model routing.

```python
from pydantic_ai import Agent
from pydantic_ai.models.test import TestModel

agent = Agent('test')
result = agent.run_sync('Route this request', model=TestModel())
assert result.output == 'success (no tool calls)'
```

Don't use `Agent.override(model=...)` for production request routing.

```python {test="skip - anti-pattern illustration" lint="skip"}
# Anti-pattern: override() bypasses capability model selection and leaks across nested calls.
with agent.override(model=other_model):
    result = agent.run_sync('Route this request')
```

### Do vs. Don't: Recoverable Tool Errors

Do raise `ModelRetry` when a tool encounters invalid arguments or a recoverable failure so the model can self-correct.

```python
from pydantic_ai import Agent, ModelRetry

agent = Agent('test')


@agent.tool_plain
def lookup_id(item_id: int) -> str:
    if item_id <= 0:
        raise ModelRetry('item_id must be positive')
    return f'item-{item_id}'


result = agent.run_sync('Look up item')
assert isinstance(result.output, str)
```

Don't swallow exceptions into vague strings or let transient validation errors crash the whole run.

```python {test="skip - anti-pattern illustration" lint="skip"}
@agent.tool_plain
def lookup_id(item_id: int) -> str:
    if item_id <= 0:
        # Anti-pattern: returns an ambiguous string instead of triggering a typed retry.
        return 'error'
    return f'item-{item_id}'
```
