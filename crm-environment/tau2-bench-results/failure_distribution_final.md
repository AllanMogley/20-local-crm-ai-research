# Failure distribution after corrected coding

| Model | Failed | F1 | F2 | F3 | F4 | F5 | F6 | F7 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen 3.5 9B | 15 | 0 | 0 | 0 | 1 | 14 | 0 | 0 |
| GPT-OSS 20B | 28 | 0 | 0 | 0 | 12 | 12 | 0 | 4 |
| DeepSeek chat | 28 | 0 | 0 | 0 | 0 | 28 | 0 | 0 |
| Qwen 3.5 4B | 21 | 0 | 0 | 0 | 0 | 21 | 0 | 0 |
| Phi-4-mini 3.8B | 80 | 0 | 0 | 0 | 0 | 0 | 80 | 0 |
| **All models** | **172** | 0 | 0 | 0 | 13 | 75 | 80 | 4 |

The four GPT-OSS T4 `too_many_errors` rows are F7: the trial aborted before final-state scoring. All other rows use the first-pass `proposed_code` as `final_code`.
