# Release inventory

**Paper:** How reliable are local open-weight language model agents in customer
relationship management? A multi-trial evaluation.

**Publication branch:** `main` of `20-local-crm-ai-research` and `main` of
`23-tau2-bench`.

## Final artifacts

| Artifact | Location |
|---|---|
| Per-trial logs (400 trials) | `crm-environment/tau2-bench-results/crm-tasks-runs/` |
| Per-model task tables | `crm-environment/tau2-bench-results/crm-tasks-results/` |
| Corrected failure worksheet | `crm-environment/tau2-bench-results/failures_to_code_final.csv` |
| Corrected failure aggregate | `crm-environment/tau2-bench-results/failure_distribution_final.md` |
| Dev/test split | `crm-environment/tau2-bench/harness/split_tasks_v2.json` (submodule) |
| Tasks and assertions | `crm-environment/tau2-bench/harness/tasks_v2.json` (submodule) |
| Fixtures | `crm-environment/tau2-bench/harness/fixtures_v2.json` (submodule) |
| Harness source | <https://github.com/AllanMogley/23-tau2-bench> (`main` branch) |
| DeepSeek reference metadata | `README.md` section “DeepSeek reference run metadata” |

## Analysis commands

```bash
# Check the released run set: expected 400 logs
find crm-environment/tau2-bench/harness/runs -name simulation.json | wc -l

# Per-model tables and pass^k summaries
python crm-environment/tau2-bench/harness/report_table.py \
  --runs crm-environment/tau2-bench/harness/runs \
  --out crm-environment/tau2-bench/harness/results

# Paired sign-flip test
python crm-environment/tau2-bench/harness/paired_test.py \
  --runs crm-environment/tau2-bench/harness/runs

# Failure distribution (corrected F7 coding)
python crm-environment/tau2-bench/harness/failure_distribution.py \
  --runs crm-environment/tau2-bench/harness/runs \
  --review-csv crm-environment/tau2-bench-results/failures_to_code_final.csv
```

## DeepSeek reference run metadata

- Provider / model label: `deepseek` / `deepseek/deepseek-chat` (remote API)
- 80 trials (10 tasks × 8), run on 22 November 2026
- Temperature 0.0, timeout 120 s, configured `max_tokens` 6144 (masked as `***`
  in `meta.json`); fixed Qwen 3.5 9B Q4 user simulator
- Exact served snapshot/checkpoint: not recorded; requests used the provider
  alias `deepseek-chat`

## Known gaps

- **Throughput.** No run-level `llama-bench` CSV is released. The paper's
  throughput figures (Figures 3–6 in the journal manuscript) are approximate
  manual readings, not a regenerable benchmark output.
- **Submodules.** `openwebui`, `crm-environment/tau2-bench` and
  `crm-environment/twenty-crm` intentionally remain on SSH remotes. An
  anonymous clone fetches the outer repository only. The harness can be cloned
  separately over HTTPS from <https://github.com/AllanMogley/23-tau2-bench>.
- **Failure worksheet.** The corrected worksheet is
  `failures_to_code_final.csv`. The older
  `harness/failure_distribution/failures_to_code.csv` in the submodule is
  superseded; the four GPT-OSS T4 `too_many_errors` rows are F7.
- **Release tag/DOI.** No release tag or Zenodo DOI is planned; `main` is the
  publication branch.
