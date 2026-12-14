# 30-task run, first attempt (partial)

Date: 2026-12-12. Goal: run 3 tasks per category (30 total) with local Llama 3.1 8B to get a less noisy baseline than the 10-task smoke test.

## What happened
Only 12 of 30 tasks ran before the run died: 10 finished and 2 errored. Categories 1–6 never ran.

- Task 180 (task7_1): `NETWORK_ERROR`, connection refused on `localhost:5000/api/interact`.
- Task 242 (task9_3): `INTERACT_FAILED`, "Session does not exist".

**Cause:** the task controller on port 5000 went down mid-run. Its open sessions were lost, and every task still waiting needed it. The assigner doesn't restart the controller, so one crash ends the whole run. A re-run was started on 2026-12-14 with the partial output moved to `outputs/MedAgentBenchv1-30-partial`.

## Result (10 graded tasks)
**3 / 10 correct.** All three passes are task 8 (orthopedic referral, the same category that passed in the 10-task run).

| Task | Answer | Expected | Result |
|---|---|---|---|
| task7_2 | `0` | `87.0` | ✗ |
| task7_3 | `0` | `134.0` | ✗ |
| task8_1 | `1` | POST referral | ✓ |
| task8_2 | `1` | POST referral | ✓ |
| task8_3 | `1` | POST referral | ✓ |
| task9_1 | `null, null` | | ✗ |
| task9_2 | `true, true, true` | | ✗ |
| task10_1 | `null` | | ✗ |
| task10_2 | `-1` | `5.9`, 2023-11-09 | ✗ |
| task10_3 | `null` | | ✗ |

Grading: `src/server/tasks/medagentbench/eval.py` run against each saved `TaskOutput`. It returns `True` for a pass and `None` for a fail.

## New failure pattern: searching labs as vital signs
Task 10 (latest HbA1c, LOINC `4548-4`) and task 9 (potassium, `2823-3`) are **lab** results, but the model queried them with `category=vital-signs`. The server correctly returned 0 results, and the model then answered `null` instead of dropping the wrong filter. Task 10_2 had a real value (5.9 on 2023-11-09) that the right query would have found.

This is the same "one empty search, then give up" pattern as task 1 in [the first run](02-first-run.md), with a different wrong filter. Here the error is in the category; there it was the name format.

## Takeaways
- **Task 8 is the only category the 8B model reliably passes** (4/4 across both runs). It's a single POST with all the details given in the instruction, and no reading of the record is needed.
- **Tasks that need reading the record fail** because of bad queries, not bad reasoning about the results. A reward that gives partial credit for a correctly filtered search might teach query-writing faster than a final-answer-only reward. Open question for the reward design.
- **Pipeline robustness:** the assigner resumes from an existing `runs.jsonl` in the output folder. After a crash, restart the controller and workers and rerun the assigner with the same output folder: only the unfinished tasks run again.
