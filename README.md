# CRM AI Research

A local-first CRM testbed for evaluating open-weight language models on
realistic customer-relationship workflows.

![CRM AI Research](.assets/CRM%20Research.png)

## Overview

The repository combines **Twenty CRM** with OpenAI-compatible model endpoints
and a **τ²-bench** harness. For each trial the harness resets the CRM, seeds a
fixed task, runs an agent against the CRM through MCP, and verifies the final
database state. The publication branch is `main`.

## Stack

| Component | Purpose |
|---|---|
| Twenty CRM | CRM under test, with Postgres and Redis |
| τ²-bench harness | Reset, seed, run, and report CRM trials |
| Open WebUI | Optional chat interface |
| Model endpoints | Agent on port 8081, user simulator on port 8080 |

## Repository layout

```text
.docker/                          Compose files for the local stack
crm-environment/                  Twenty CRM and the tau2-bench harness
crm-environment/tau2-bench/       Harness, tasks, fixtures, results
scripts/                          Helper scripts
```

## Prerequisites

- Docker Engine with Compose v2
- Git
- Python 3.12 or 3.13 with the tau2-bench dependencies
- Two OpenAI-compatible model endpoints: an agent and a user simulator

## 1. Clone the repository

```bash
git clone https://github.com/AllanMogley/20-local-crm-ai-research.git
cd 20-local-crm-ai-research
```

The publication branch is `main`. The submodules intentionally remain on SSH
remotes (`openwebui`, `crm-environment/tau2-bench`,
`crm-environment/twenty-crm`); they have not been switched to HTTPS. If you
have SSH access, initialise them with:

```bash
git submodule update --init --recursive
```

Anonymous readers can clone the harness source separately over HTTPS from
<https://github.com/AllanMogley/23-tau2-bench> (`main` branch).

## 2. Start Twenty CRM

Create the shared Docker network once (skip if it already exists):

```bash
docker network create docker_crm
```

Start the CRM stack. Copy `.env.example` to `.env` first and fill in the
values; the config compose file reads `APP_SECRET`, `POSTGRES_PASSWORD`,
`ENCRYPTION_KEY`, `FALLBACK_ENCRYPTION_KEY`, `PG_DATABASE_URL` and `REDIS_URL`
from the environment.

```bash
SERVER_URL=http://localhost:3000 \
  docker compose -f .docker/docker-compose-twenty.yaml up -d
```

Twenty is available at <http://localhost:3000>. Create a workspace, then
generate an API key for the MCP endpoint under **Settings → API & Webhooks**.

## 3. Configure the harness

Create `crm-environment/tau2-bench/.env`:

```env
# OpenAI-compatible model endpoints
LLAMA_AGENT_BASE_URL=http://127.0.0.1:8081/v1
LLAMA_USER_BASE_URL=http://127.0.0.1:8080/v1
OPENAI_API_KEY=local

# Twenty CRM MCP
TWENTY_MCP_URL=http://127.0.0.1:3000/mcp?mode=direct
TWENTY_MCP_TOKEN=your-twenty-api-key

# Optional hard SQL reset, if soft deletes remain visible to find_many_*
# TWENTY_PSQL_CMD=docker exec -i twenty-db-1 psql -U postgres -d default
```

For the DeepSeek API reference, also set `DEEPSEEK_API_KEY`. The harness reads
this file from the `--repo` root. Keep it out of version control.

## 4. Run the model comparison

Use a Python environment with the tau2-bench dependencies, then set the
checkout path:

```bash
export TAU2_REPO="$PWD/crm-environment/tau2-bench"
```

The commands below all use task 0 and eight trials as a smoke run. Remove
`--task-ids 0` for the ten-task paper run and use a fresh `--out` directory.

### 4.1 Reference: Qwen 9B Q4 agent + Qwen 9B Q4 user, task 0

```bash
python "$TAU2_REPO/harness/run_trials.py" \
  --repo "$TAU2_REPO" \
  --models openai/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --user-model openai/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --agent-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --user-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --task-ids 0 --trials 8 --max-steps 60 \
  --out "$TAU2_REPO/harness/runs/qwen9b_q4"

python "$TAU2_REPO/harness/report_table.py" \
  --runs "$TAU2_REPO/harness/runs/qwen9b_q4" \
  --out "$TAU2_REPO/harness/results/qwen9b_q4/task_table_qwen9b_q4.md"
```

### 4.2 GPT-OSS 20B agent + Qwen 9B Q4 user, task 0

Make sure the model served on the agent endpoint matches the `--models` label
before starting, or the results will be mislabelled.

```bash
python "$TAU2_REPO/harness/run_trials.py" \
  --repo "$TAU2_REPO" \
  --models openai/gpt-oss-20b-UD-Q4_K_XL.gguf \
  --user-model openai/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --agent-args '{"temperature":0.0,"timeout":120,"max_tokens":6144,"reasoning_effort":"low","extra_body":{"chat_template_kwargs":{"enable_thinking":false,"reasoning_effort":"low"}}}' \
  --user-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --task-ids 0 --trials 8 --max-steps 60 \
  --out "$TAU2_REPO/harness/runs/gptoss20b_q4"

python "$TAU2_REPO/harness/report_table.py" \
  --runs "$TAU2_REPO/harness/runs/gptoss20b_q4" \
  --out "$TAU2_REPO/harness/results/gptoss20b/task_table_gptoss20b_q4.md"
```

### 4.3 DeepSeek chat API agent + Qwen 9B Q4 user, task 0

This is a remote API reference, not a local model endpoint. Set
`DEEPSEEK_API_KEY` in the environment before starting.

```bash
python "$TAU2_REPO/harness/run_trials.py" \
  --repo "$TAU2_REPO" \
  --models deepseek/deepseek-chat \
  --user-model openai/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --agent-args '{"temperature":0.0,"timeout":120,"max_tokens":6144}' \
  --user-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --task-ids 0 --trials 8 --max-steps 60 \
  --out "$TAU2_REPO/harness/runs/deepseek_chat"

python "$TAU2_REPO/harness/report_table.py" \
  --runs "$TAU2_REPO/harness/runs/deepseek_chat" \
  --out "$TAU2_REPO/harness/results/deepseek_chat/task_table_deepseek_chat.md"
```

### 4.4 Qwen 3.5 4B agent + Qwen 9B Q4 user, task 0

Verify `/v1/models` on port 8081 matches `--models` before running.

```bash
python "$TAU2_REPO/harness/run_trials.py" \
  --repo "$TAU2_REPO" \
  --models openai/Qwen3.5-4B-UD-Q4_K_XL.gguf \
  --user-model openai/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --agent-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --user-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --task-ids 0 --trials 8 --max-steps 60 \
  --out "$TAU2_REPO/harness/runs/qwen4b_q4"

python "$TAU2_REPO/harness/report_table.py" \
  --runs "$TAU2_REPO/harness/runs/qwen4b_q4" \
  --out "$TAU2_REPO/harness/results/qwen4b/task_table_qwen4b_q4.md"
```

### 4.5 Phi-4-mini-instruct 3.8B agent + Qwen 9B Q4 user, task 0

Phi-4-mini has no Qwen thinking toggle, so send plain agent arguments. Use
Q4_K_M from `unsloth/Phi-4-mini-instruct-GGUF`.

```bash
python "$TAU2_REPO/harness/run_trials.py" \
  --repo "$TAU2_REPO" \
  --models openai/Phi-4-mini-instruct-Q4_K_M.gguf \
  --user-model openai/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --agent-args '{"temperature":0.0,"timeout":120,"max_tokens":4096}' \
  --user-args '{"temperature":0.0,"timeout":120,"max_tokens":4096,"extra_body":{"chat_template_kwargs":{"enable_thinking":false}}}' \
  --task-ids 0 --trials 8 --max-steps 60 \
  --out "$TAU2_REPO/harness/runs/phi4mini_instruct_q4km"

python "$TAU2_REPO/harness/report_table.py" \
  --runs "$TAU2_REPO/harness/runs/phi4mini_instruct_q4km" \
  --out "$TAU2_REPO/harness/results/phi4mini/task_table_phi4mini_instruct_q4km.md"
```

### 4.6 Summarize and verify the run set

After all five agents have completed ten tasks × eight trials:

```bash
find "$TAU2_REPO/harness/runs" -name simulation.json | wc -l
# Expected: 400 (5 agents × 10 tasks × 8 trials)

python "$TAU2_REPO/harness/summarize.py" \
  --runs "$TAU2_REPO/harness/runs" \
  --out "$TAU2_REPO/harness/summary"
```

The summarizer should report 400 trials and 80 trials per model.

## DeepSeek reference run metadata

- **Provider / model label:** `deepseek` / `deepseek/deepseek-chat` (remote API)
- **Trials:** 80 (10 tasks × 8 trials), run on 22 November 2026
- **Settings:** temperature 0.0, timeout 120 s, configured `max_tokens` 6144
  (redacted as `***` in `meta.json`), fixed Qwen 3.5 9B Q4 user simulator
- **Exact served snapshot/checkpoint:** not recorded; requests used the
  provider alias `deepseek-chat`
- **Logs:** `crm-environment/tau2-bench-results/crm-tasks-runs/deepseek_chat/`

## Outputs

- `harness/runs/<run>/<model>/task_<id>/trial_<n>/simulation.json` — transcript and reward.
- `harness/runs/<run>/<model>/task_<id>/trial_<n>/meta.json` — provider, model, seeds, timing.
- `harness/results/<model>/task_table_*.md` — per-model task table.

## Release artifacts

- `crm-environment/tau2-bench-results/failures_to_code_final.csv` — corrected
  F7 coding worksheet with `coder`, `reviewed` and `evidence` columns.
- `crm-environment/tau2-bench-results/failure_distribution_final.md` —
  corrected aggregate: F4 13 / F5 75 / F6 80 / F7 4.
- `RELEASE.md` — release inventory, analysis commands and known gaps.
- `LICENSE` — MIT for code.
- `LICENSE-DATA` — CC BY 4.0 for logs, tasks and fixtures.

## Licence

Code is released under the MIT licence (`LICENSE`). Logs, task definitions and
fixtures are released under CC BY 4.0 (`LICENSE-DATA`). The τ²-bench fork keeps
Sierra's MIT notice.

## Research context

The harness and task set were developed for a multi-trial evaluation of local
open-weight agents in CRM workflows. See
`crm-environment/tau2-bench/harness/README.md` for the full protocol and the
[`23-tau2-bench`](https://github.com/AllanMogley/23-tau2-bench) repository for
the harness source.
