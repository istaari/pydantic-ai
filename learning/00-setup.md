# Setup and Verification

This guide walks you through installing Pydantic AI, running a keyless agent, and verifying changes locally. Follow the library quick start for application code or the contributor setup for repository work.

## Prerequisites

| Requirement | Version / Constraint | Purpose | Source |
|---|---|---|---|
| Python | `>=3.11` (`3.11`–`3.15`; `>=3.11.5` CPython for repo lockfile) | Runtime interpreter | `pyproject.toml` |
| `uv` | `>=0.9.25` | Package manager and workspace resolver | `pyproject.toml` |
| `git` and `make` | Standard system tools | Cloning and running task recipes | `Makefile` |
| Docker / `kind` / `kubectl` | Optional | Live harness sandbox and database integration tests | `Makefile` |

## Quick Start: Install as a Library

Use this path when adding Pydantic AI to your own Python project.

1. Add the full package, or install the slim package with a single provider extra.

```bash
uv add pydantic-ai
# Or install only the slim core with one provider:
uv add "pydantic-ai-slim[openai]"
```

2. Run a keyless verification script using the built-in test model.

```python
from pydantic_ai import Agent

agent = Agent('test')
result = agent.run_sync('Hello from setup')
assert result.output == 'success (no tool calls)'
```

## Contributor Setup: Clone and Run Locally

Use this path when developing inside the `pydantic-ai` workspace repository.

1. Clone the repository and move into the root directory.

```bash
git clone https://github.com/pydantic/pydantic-ai.git
cd pydantic-ai
```

2. Install all workspace packages, optional extras, lint tools, and `pre-commit` hooks.

```bash
make install
```

Note: `make install` reinstalls `griffelib` because `griffe` 1.x overwrites its files during sync.

3. Verify the local workspace environment with a keyless agent run.

```bash
uv run python -c "from pydantic_ai import Agent; print(Agent('test').run_sync('Hello').output)"
```

## Verify and Test Commands

Pre-commit runs formatting, linting, and cognitive complexity checks automatically on every commit. Continuous Integration (CI) runs the repository-wide type check and full test suite.

| Task | Command | Notes |
|---|---|---|
| Format code | `make format` | Runs `ruff format` and `ruff check --fix` |
| Lint code | `make lint` | Checks formatting and Ruff lint rules |
| Type-check one file | `PYRIGHT_PYTHON_IGNORE_WARNINGS=1 uv run pyright pydantic_ai_slim/pydantic_ai/run.py` | Prefer targeted checks while iterating |
| Type-check changed files | `make typecheck-changed` | Checks modified files and transitive dependents |
| Run one test | `uv run pytest tests/test_agent.py -k test_agent_run` | Fast in-process execution with `pytest` |
| Run docs examples | `uv run pytest tests/test_examples.py -k "docs/agent.md"` | Lints, type-checks, and runs Markdown code fences |
| Run full test suite | `make test` | Runs `pytest -n auto --dist=loadgroup`; slow locally |
| Run tests with coverage | `make testcov` | Enforces 100% branch coverage configured in `pyproject.toml` |

## Packaging Notes

- **Transport Layer Security (TLS) certificates**: Pydantic AI uses `httpx2` with `truststore`, which reads your operating system trust store instead of `certifi`. Minimal containers need `ca-certificates` and any proxy root certificates installed.
- **Package metadata**: `pydantic_ai` and `genai-prices` read `*.dist-info` metadata at import time. Do not strip `*.dist-info` directories when bundling deployments.

## Environment Variables

### Essential (Model Provider Keys)

Set the Application Programming Interface (API) key for the provider you call, or use `Agent('test')` with no key.

| Variable | Provider | Defined In |
|---|---|---|
| `OPENAI_API_KEY` | OpenAI | `pydantic_ai_slim/pydantic_ai/providers/openai.py` |
| `ANTHROPIC_API_KEY` | Anthropic | `pydantic_ai_slim/pydantic_ai/providers/anthropic.py` |
| `GOOGLE_API_KEY` / `GEMINI_API_KEY` | Google Gemini | `pydantic_ai_slim/pydantic_ai/providers/google.py` |
| `PYDANTIC_AI_GATEWAY_API_KEY` / `PAIG_API_KEY` | Pydantic AI Gateway | `pydantic_ai_slim/pydantic_ai/providers/gateway.py` |

More than 25 additional providers follow the same `credential_env_vars` convention in `pydantic_ai_slim/pydantic_ai/providers/`.

### Advanced and Test

| Variable | Purpose | Defined In |
|---|---|---|
| `PYRIGHT_PYTHON_IGNORE_WARNINGS` | Set to `1` to skip Pyright's GitHub version check | `Makefile` |
| `PYRIGHT_PYTHON`, `PYRIGHT_THREADS`, `PYRIGHT_PARTS` | Control Pyright Python version, worker threads, and sharding | `Makefile` |
| `PYTEST_PYTHON` | Select a specific `.venv311`–`.venv315` environment for `make test` | `Makefile` |
| `PYTEST_TEST_BUDGET_SECONDS`, `PYTEST_COLLECT_BUDGET_SECONDS` | Enforce per-test and collection time limits | `tests/cost_guards.py` |
| `POSTGRES_TEST_URL`, `REDIS_TEST_URL`, `MONGODB_TEST_URL` | Point `make integration-*` harness tests at live stores | `Makefile` |
| `LOCALSTACK_AUTH_TOKEN`, `AZURE_DURABLE_TASK_TEST_ENDPOINT` | Enable LocalStack and Azure Durable Task integration targets | `Makefile` |
| `BWRAP_REQUIRE_LIVE`, `SANDBOXD_BIN` | Require live Bubblewrap or Kubernetes `sandboxd` tests | `Makefile` |
| `PYDANTIC_AI_HARNESS_KUBERNETES_LIVE`, `KUBERNETES_LIVE_KUBECONFIG` | Run live Kubernetes sandbox tests on a `kind` cluster | `Makefile` |

In Python test code, set `pydantic_ai.models.ALLOW_MODEL_REQUESTS = False` to block accidental live provider calls while allowing `TestModel` and `FunctionModel`.
