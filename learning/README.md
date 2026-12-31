# Pydantic AI Learning Guide

Pydantic AI is a Python agent framework built on Pydantic validation and typed dependency injection. This guide gives developers a clear mental model of the repository, its runtime flow, and its core design principles.

## Project Summary

Pydantic AI provides a provider-agnostic interface for building Large Language Model (LLM) agents in Python. The repository uses a `uv` workspace that separates the core runtime from optional integrations and terminal clients.

| Package | Directory | Role |
|---|---|---|
| `pydantic-ai` | `.` | Meta-package bundling core, common model providers, CLI, MCP, evals, web, and Logfire |
| `pydantic-ai-slim` | `pydantic_ai_slim/` | Core agent framework with minimal dependencies and opt-in provider extras |
| `pydantic-graph` | `pydantic_graph/` | Type-hinted state machine library that drives the agent loop |
| `pydantic-evals` | `pydantic_evals/` | Evaluation framework for stochastic LLM and agent runs |
| `clai` | `clai/` | Command-Line Interface (CLI) for chatting with agents |
| `pydantic-ai-harness` | `src/pydantic_ai_harness/` | Official capability Software Development Kit (SDK) for guardrails, compaction, and sandboxes |
| `pydantic-ai-pax` | `src/pydantic_ai_pax/` | Capability-aware streaming terminal client built on the harness |

## Reading Order

| Order | Guide | Focus | Best For |
|---|---|---|---|
| 1 | [00-setup.md](./00-setup.md) | Prerequisites, install commands, verification tests, and environment variables | Running the project locally without guessing |
| 2 | [01-architecture-and-flow.md](./01-architecture-and-flow.md) | Workspace layout, core components, and a concrete end-to-end trace | Mapping code directories to runtime execution |
| 3 | [02-technical-concepts.md](./02-technical-concepts.md) | Core abstractions, protocols, and runtime mechanisms | Understanding how types, graphs, tools, and hooks interact |
| 4 | [03-unique-ideas-and-principles.md](./03-unique-ideas-and-principles.md) | Design rationale, trade-offs, constraints, and anti-patterns | Avoiding common mistakes and aligning with maintainer standards |

## Diagram Index

| Diagram | Shows | Used In |
|---|---|---|
| [architecture.svg](./diagrams/architecture.svg) | Entry points, core slim runtime, and adapter layers | [01-architecture-and-flow.md](./01-architecture-and-flow.md) |
| [end-to-end-flow.svg](./diagrams/end-to-end-flow.svg) | Step-by-step execution trace of a single agent run | [01-architecture-and-flow.md](./01-architecture-and-flow.md) |
| [concept-map.svg](./diagrams/concept-map.svg) | Relationships between core classes, state, and protocols | [02-technical-concepts.md](./02-technical-concepts.md) |

## Coverage & Gaps

Every claim in this guide comes from files directly read in this repository.

### Inspected in Depth

| Area | Files Inspected |
|---|---|
| Build & tooling manifests | `Makefile`, `pyproject.toml`, `.pre-commit-config.yaml`, `pydantic_ai_slim/pyproject.toml` |
| Core agent & graph spine | `pydantic_ai_slim/pydantic_ai/__init__.py`, `agent/__init__.py`, `agent/abstract.py`, `_agent_graph.py`, `run.py` |
| Protocols, models, tools & output | `messages.py`, `models/__init__.py`, `providers/__init__.py`, `profiles/__init__.py`, `tools.py`, `toolsets/abstract.py`, `tool_manager.py`, `_tool_execution.py`, `output.py`, `_run_context.py`, `usage.py` |
| Capabilities & design docs | `capabilities/abstract.py`, `agent_docs/index.md`, `agent_docs/pydantic-ai-slim.md`, `agent_docs/agent-loop.md`, `docs/authority.md`, `docs/install.md`, `docs/contributing.md`, `docs/AGENTS.md` |
| Docs & cost test guards | `tests/test_examples.py`, `tests/test_docs_model_aliases.py`, `tests/test_docs_skip_reasons.py`, `tests/cost_guards.py` |

### Sampled

| Area | Files Sampled |
|---|---|
| Workspace sub-packages | `pyproject.toml` and `__init__.py` in `pydantic_graph/`, `pydantic_evals/`, `clai/`, `examples/`, `src/pydantic_ai_harness/`, `src/pydantic_ai_pax/` |
| Model & provider adapters | `models/test.py`, `models/openai/__init__.py`, `providers/openai.py`, `providers/gateway.py` |
| Durable execution & UI adapters | `durable_exec/_base.py`, `ui/_adapter.py` |
| Core test suite | `tests/conftest.py`, `tests/test_agent.py` |

### Skipped and Unconfirmed Gaps

- **Skipped bulk artifacts**: Lockfiles, VCR cassettes, example app bodies, web UI assets, and non-sampled provider or capability modules.
- **Unconfirmed live backends**: Live provider API calls and cloud sandboxes (`modal`, `e2b`, `daytona`) were not executed remotely.
- **Uninspected subsystems**: Realtime sessions, embeddings, image generation, transcription, and individual `pydantic_ai_harness` capabilities were not audited in depth.
