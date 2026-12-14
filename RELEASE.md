# Release inventory

**Paper:** How reliable are local open-weight language model agents in customer
relationship management? A multi-trial evaluation.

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
| Harness source | <https://github.com/AllanMogley/23-tau2-bench> |

## Analysis commands

```bash
# Tables 4, 4.1 and 5
python harness/report_table.py --runs harness/runs --out harness/results

# Paired sign-flip test
python harness/paired_test.py --runs harness/runs

# Failure distribution (corrected F7 coding)
python harness/failure_distribution.py --review-csv harness/failure_distribution/failures_to_code_final.csv
```

## Known gaps

- **Throughput.** No run-level `llama-bench` CSV is released. The paper's
  Figures 4, 4.1, 5 and 5.1 are approximate manual readings, not a regenerable
  benchmark output.
- **Submodules.** `openwebui`, `crm-environment/tau2-bench` and
  `crm-environment/twenty-crm` use SSH remotes. An anonymous clone fetches the
  outer repository only. The harness can be cloned separately over HTTPS from
  <https://github.com/AllanMogley/23-tau2-bench>.
- **Failure worksheet.** The corrected worksheet is
  `failures_to_code_final.csv`. The older
  `harness/failure_distribution/failures_to_code.csv` in the submodule is
  superseded; the four GPT-OSS T4 `too_many_errors` rows are F7.
- **Tag/DOI.** A release tag and Zenodo DOI are pending.
