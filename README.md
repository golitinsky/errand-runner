# errand-runner

Simple ReAct agent
Agent generated with `agents-cli` version `1.3.0`

## Project Structure

```
errand-runner/
├── app/         # Core agent code
│   ├── agent.py               # Main agent logic
│   ├── fast_api_app.py        # FastAPI Backend server
│   └── app_utils/             # App utilities and helpers
├── tests/                     # Unit, integration, and load tests
├── GEMINI.md                  # AI-assisted development guide
└── pyproject.toml             # Project dependencies
```

> 💡 **Tip:** Use [Antigravity CLI](https://antigravity.google/) for AI-assisted development - project context is pre-configured in `GEMINI.md`.

## Requirements

Before you begin, ensure you have:
- **uv**: Python package manager (used for all dependency management in this project) - [Install](https://docs.astral.sh/uv/getting-started/installation/) ([add packages](https://docs.astral.sh/uv/concepts/dependencies/) with `uv add <package>`)
- **agents-cli**: Agents CLI - Install with `uv tool install google-agents-cli`
- **Google Cloud SDK**: For GCP services - [Install](https://cloud.google.com/sdk/docs/install)


## Quick Start

Install `agents-cli` and its skills if not already installed:

```bash
uvx google-agents-cli setup
```

Install required packages:

```bash
agents-cli install
```

Test the agent with a local web server:

```bash
agents-cli playground
```

You can also use features from the [ADK](https://adk.dev/) CLI with `uv run adk`.

## Commands

| Command              | Description                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------- |
| `agents-cli install` | Install dependencies using uv                                                         |
| `agents-cli playground` | Launch local development environment                                                  |
| `agents-cli lint`    | Run code quality checks                                                               |
| `agents-cli eval`    | Evaluate agent behavior (generate, grade, analyze, and more — see `agents-cli eval --help`) |
| `uv run pytest tests/unit tests/integration` | Run unit and integration tests                                                        || [A2A Inspector](https://github.com/a2aproject/a2a-inspector) | Launch A2A Protocol Inspector                                                        |

## 🛠️ Project Management

| Command | What It Does |
|---------|--------------|
| `agents-cli scaffold enhance` | Add CI/CD pipelines and Terraform infrastructure |
| `agents-cli infra cicd` | One-command setup of entire CI/CD pipeline + infrastructure |
| `agents-cli scaffold upgrade` | Auto-upgrade to latest version while preserving customizations |

---

## Development

Edit your agent logic in `app/agent.py` and test with `agents-cli playground` - it auto-reloads on save.

## Deployment

```bash
gcloud config set project <your-project-id>
agents-cli deploy
```

To add CI/CD and Terraform, run `agents-cli scaffold enhance`.
To set up your production infrastructure, run `agents-cli infra cicd`.

## Observability

Built-in telemetry exports to Cloud Trace, BigQuery, and Cloud Logging.

## A2A Inspector

This agent supports the [A2A Protocol](https://a2a-protocol.org/). Use the [A2A Inspector](https://github.com/a2aproject/a2a-inspector) to test interoperability.
See the [A2A Inspector docs](https://github.com/a2aproject/a2a-inspector) for details.

---

## 📓 Project Onboarding & Setup Session Summary

### 📅 Log Entry: August 5, 2026 (2026-08-05)
**Participants**: @litinsky & Antigravity (AI Pair Programmer)

This section records everything covered during the initial setup of **`errand-runner`**, including architecture decisions, core ADK concepts, environment troubleshooting, and terminal customization.

### 1. GitHub SSH & Repository Structure Setup
* **Initial Setup**: Configured Ed25519 SSH keys (`~/.ssh/id_ed25519_github`) for GitHub authentication.
* **Repository Structure Fix**: Originally, the repository contained a nested folder (`errand-runner/errand-runner`). We re-initialized Git at `/usr/local/google/home/litinsky/argolis/errand-runner` so that `app/`, `GEMINI.md`, `pyproject.toml`, and `tests/` sit directly at the root of `golitinsky/errand-runner`.
* **Pushing Changes**: Configured pushing via HTTPS (`git remote set-url origin https://github.com/golitinsky/errand-runner.git`) or SSH (`git@github.com:...`).

### 2. ADK Agent Scaffolding via `agents-cli`
* **Language & Template**: Selected **Python** for a **Multi-Agent Orchestrator** project.
* **Scaffolding Command**:
  ```bash
  agents-cli scaffold create errand-runner -a adk -p -s -o .
  ```
  Ran in prototype mode (`-p`) with verification checks skipped (`-s`) to produce a clean, minimal project structure.
* **Core Artifacts Created**:
  * `app/agent.py`: Main agent definition, LLM model selection, and tool declarations.
  * `GEMINI.md`: AI-assisted development instructions and repo rules.
  * `agents-cli-manifest.yaml`: Project metadata for `agents-cli`.
  * `tests/eval/`: Automated evaluation dataset schemas and grading configuration.

### 3. Hackathon Constitution: AgentOps Code Review Matrix (95 Points)
We incorporated the complete **95-point AgentOps Evaluation Matrix** directly into [GEMINI.md](file:///usr/local/google/home/litinsky/argolis/errand-runner/GEMINI.md) across 5 categories to govern our design:
1. **Tool & Interface Design (20 pts)**: Comprehensive tool docstrings, descriptive naming, explicit Pydantic/JSON schemas, and guided LLM error recovery.
2. **Context & Memory (20 pts)**: System constitution prompts, ADK history compaction, persistent session state, and async memory tasks.
3. **Orchestration & Logic (20 pts)**: ADK Multi-Agent patterns (Coordinator/Sequential), strategic model routing (`gemini-2.5-flash` vs `pro`), policy guardrails, and human-in-the-loop confirmation stops.
4. **Observability & Tracing (20 pts)**: Structured JSON logging, Intent vs. Outcome capture, OpenTelemetry distributed tracing, and active PII redaction.
5. **Infrastructure & CI/CD (15 pts)**: Automated evaluation suites (`agents-cli eval`), Terraform IaC (`agents-cli infra`), and Secret Manager integration.

### 4. Dependency & Package Manager Troubleshooting (`uv` & `pyproject.toml`)
* **`a2a-sdk` Version Resolution**: Relaxed `a2a-sdk[http-server]>=1.0,<2` to `a2a-sdk[http-server]` in `pyproject.toml` to resolve a dependency solver conflict.
* **Internal Artifact Registry 401 Authentication**: Google internal Cloudtop environments sometimes intercept package queries via Artifact Foundry. Resolved by running `uv` against PyPI directly:
  ```bash
  uv sync --default-index https://pypi.org/simple
  ```

### 5. Google Cloud Authentication, Quota Projects & Argolis Sandbox Rules
* **Application Default Credentials (ADC)**:
  Authenticated via browserless flow:
  ```bash
  gcloud auth application-default login --no-launch-browser
  ```
  Credentials saved to `~/.config/gcloud/application_default_credentials.json`.
* **Understanding Quota Projects**: Every GCP API call requires a project to anchor billing and rate limits. On Cloudtop VMs, ADC defaults to `cloudtop-prod-us-west`, which lacks user `serviceusage.services.use` IAM permissions.
* **Argolis Project Solution**: Set the personal Argolis sandbox project (`cs-poc-kc2w1hzlq81lorw55pehjjj`) as the ADC quota project:
  ```bash
  gcloud auth application-default set-quota-project cs-poc-kc2w1hzlq81lorw55pehjjj
  ```
* **Model Selection & Region Availability**:
  * Set `GOOGLE_CLOUD_LOCATION="global"` in `.env` to resolve 404 NOT_FOUND errors for Vertex AI endpoints.
  * Added `python-dotenv` (`load_dotenv()`) to `app/agent.py` to automatically load `.env` secrets and API keys.
  * Standardized model configuration to `gemini-2.5-flash`.

### 6. Jetski Chat vs. `agents-cli` & The 7 ADK Skillsets
* **Jetski Chat (Pair Programmer)**: Runs on internal corporate infrastructure with managed token quotas. Best for architecture, code writing, debugging, and document parsing without billing your Argolis GCP project.
* **`agents-cli` (Terminal Engine)**: Runs your standalone agent application. Best for interactive playground testing (`agents-cli playground`), running pytest suites, generating/grading automated evaluation datasets (`agents-cli eval`), and deploying to Cloud Run.
* **The 7 ADK Skillsets in this Codebase**:
  1. `scaffold` -> `agents-cli-manifest.yaml` & CLI scaffolding commands.
  2. `adk-code` -> `app/agent.py` ADK Python SDK implementation.
  3. `workflow` -> `GEMINI.md` 6 development phases.
  4. `eval` -> `tests/eval/` golden datasets & `eval_config.yaml`.
  5. `observability` -> OpenTelemetry & Google Cloud Trace bindings.
  6. `deploy` -> Cloud Run / Agent Runtime deployment metadata.
  7. `publish` -> Gemini Enterprise & Agent Registry integration.

### 7. Terminal Prompt & Zsh Customization (`~/.zshrc`)
* Configured a clean, text-only, emoji-free 2-line Zsh prompt displaying present working directory in cyan and current Git branch as `(origin/branch)` in green.
* Overrode default Cloudtop corporate `precmd_functions` hooks in `~/.zshrc`:
  ```zsh
  autoload -Uz vcs_info
  zstyle ':vcs_info:git:*' formats '(%F{green}origin/%b%f)'
  zstyle ':vcs_info:git:*' actionformats '(%F{yellow}origin/%b|%a%f)'
  setopt prompt_subst

  function set_my_custom_prompt() {
    vcs_info
    PROMPT="%F{cyan}%~%f ${vcs_info_msg_0_}
  > "
  }
  precmd_functions=(set_my_custom_prompt)
  ```

