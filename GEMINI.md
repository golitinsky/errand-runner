# Coding Agent Guide

## Prerequisites

Install the CLI (one-time):
```bash
uv tool install google-agents-cli
```

---

## Development Phases

### Phase 1: Understand Requirements
Before writing any code, understand the project's requirements, constraints, and success criteria.

### Phase 2: Build and Implement
Implement agent logic in `app/`. Use `agents-cli playground` for interactive testing. Iterate based on user feedback.

### Phase 3: The Evaluation Loop (Main Iteration Phase)
Start with 1-2 eval cases, run `agents-cli eval generate`, then `agents-cli eval grade`, iterate by making changes and rerunning both commands until satisfied. Expect 5-10+ iterations. Once you have a baseline, reach for `agents-cli eval compare` (regression diffs), `agents-cli eval analyze` (cluster failure modes), and `agents-cli eval optimize` (auto-tune prompts). See the **Evaluation Guide** for metrics, dataset schema, LLM-as-judge config, and common gotchas.

### Phase 4: Pre-Deployment Tests
Run `uv run pytest tests/unit tests/integration`. Fix issues until all tests pass.

### Phase 5: Deploy to Dev
**Requires explicit human approval.** Run `agents-cli deploy` only after user confirms. See the **Deployment Guide** for details.

### Phase 6: Production Deployment
Ask the user: Option A (simple single-project) or Option B (full CI/CD pipeline with `agents-cli infra cicd`).

## Development Commands

| Command | Purpose |
|---------|---------|
| `agents-cli playground` | Interactive local testing |
| `uv run pytest tests/unit tests/integration` | Run unit and integration tests |
| `agents-cli eval dataset synthesize` | Synthesize multi-turn eval scenarios for your agent |
| `agents-cli eval generate` | Run agent on eval dataset, produce traces |
| `agents-cli eval grade` | Run agent evaluations on the traces |
| `agents-cli eval compare` | Compare two grade-results files (regression check) |
| `agents-cli eval analyze` | Cluster failure modes from grade results |
| `agents-cli eval metric list` | List built-in metrics available in the SDK |
| `agents-cli eval optimize` | Auto-tune agent prompts using eval data |
| `agents-cli lint` | Check code quality |
| `agents-cli infra single-project` | Set up project infrastructure (Terraform) |
| `agents-cli deploy` | Deploy to dev |
| `agents-cli scaffold enhance` | Add deployment target or CI/CD to project |
| `agents-cli scaffold upgrade` | Upgrade project to latest version |

---

## Operational Guidelines for Coding Agents

- **Code preservation**: Only modify code directly targeted by the user's request. Preserve all surrounding code, config values (e.g., `model`), comments, and formatting.
- **NEVER change the model** unless explicitly asked.
- **Model 404 errors**: Fix `GOOGLE_CLOUD_LOCATION` (e.g., `global` instead of `us-east1`), not the model name.
- **ADK tool imports**: Import the tool instance, not the module: `from google.adk.tools.load_web_page import load_web_page`
- **Run Python with `uv`**: `uv run python script.py`. Run `agents-cli install` first.
- **Stop on repeated errors**: If the same error appears 3+ times, fix the root cause instead of retrying.
- **Terraform conflicts** (Error 409): Use `terraform import` instead of retrying creation.

---

## Hackathon Competition Constitution: AgentOps Code Review Matrix (95 Points)

Every feature in `errand-runner` must be built to satisfy this evaluation matrix:

### Category 1: Tool & Interface Design (20 Points)
- **Comprehensive Tool Docstrings (5 pts)**: All tool functions must include clear, human-readable descriptions of their purpose and parameters.
- **Descriptive Naming (5 pts)**: Tool names must be highly specific and clear (e.g., `create_critical_bug` instead of `update_jira`).
- **Explicit JSON Schemas (5 pts)**: Use strict input/output schemas (Pydantic / type annotations) to validate tool arguments.
- **Guided Error Handling (5 pts)**: Tool errors must return descriptive recovery instructions back to the LLM instead of crashing.

### Category 2: Context & Memory (20 Points)
- **Robust System Instructions (5 pts)**: Define a clear "constitution" in the system prompt for persona, domain knowledge, and constraints.
- **History Compaction (5 pts)**: Implement context bloat management (ADK compaction, memory bank, context caching).
- **Persistent Session State (5 pts)**: Connect to persistent session storage (Vertex AI Search, Cloud SQL, or Agent Platform Sessions).
- **Async Memory Operations (5 pts)**: Background/async tasks for memory generation and consolidation to prevent UI blocking.

### Category 3: Orchestration & Logic (20 Points)
- **Multi-Agent Patterns (5 pts)**: Use proven ADK multi-agent design patterns (Coordinator, Sequential, etc.).
- **Strategic Model Routing (5 pts)**: Route fast tasks to Flash (`gemini-3.6-flash`) and complex planning to Pro (`gemini-2.5-pro`).
- **Guardrails & Policy Plugins (5 pts)**: Implement security and self-eval guardrails via ADK / Google Cloud plugins.
- **Human-in-the-Loop Hooks (5 pts)**: High-stakes actions require explicit confirmation code stops.

### Category 4: Observability & Tracing (20 Points)
- **Structured JSON Logging (5 pts)**: Rich structured metadata logging rather than simple print statements.
- **Intent vs. Outcome Capture (5 pts)**: Explicitly record both intended action before execution and actual outcome after.
- **Distributed Tracing (5 pts)**: OpenTelemetry / Cloud Trace to trace requests end-to-end.
- **PII Redaction (5 pts)**: Active scrubbing mechanisms for sensitive data before storage.

### Category 5: Infrastructure & CI/CD (15 Points)
- **Automated Evaluation Suites (5 pts)**: Harness against golden datasets using `agents-cli eval`.
- **Infrastructure as Code (5 pts)**: Programmatic Terraform provisioning via `agents-cli infra`.
- **Secure Secret Management (5 pts)**: Zero hardcoded keys; secret injection via Google Secret Manager.

