# First end-to-end run (local Llama 3.1 8B)

Date: 2026-12-09. Goal: prove the MedAgentBench pipeline runs on my Mac before spending money on API baselines.

## Setup
- **FHIR server:** `jyxsu6/medagentbench` Docker image (HAPI FHIR, R4, 695 patients) on port **8081** (8080 was taken). The image is amd64, so it runs under emulation on Apple Silicon: ~80 s to start.
- **MedAgentBench:** a clone of `stanfordmlgroup/MedAgentBench` in a Python 3.9 venv, with the grader `refsol.py` downloaded from Stanford Box.
- **Model:** `llama3.1` 8B through Ollama's OpenAI-compatible endpoint, with the context raised to 16k (`num_ctx 16384`). The default was too small for the prompt plus FHIR responses.
- **Processes:** task controller on port 5000 (AirPlay Receiver turned off to free it), 2 task workers, then `src.assigner`.
- **Scope:** 10 tasks, the first of each category (`task1_1` … `task10_1`), max 8 rounds each. About 1 minute per task.

## Result
**2 / 10 correct (20%).** Passed: task5 (magnesium check), task8 (orthopedic referral).

| Task | Result | What the model did |
|---|---|---|
| task1 | ✗ | 1 search, then `"Patient not found"` |
| task2 | ✗ | answered `0` |
| task3 | ✗ | answered `{"status": "success"}` with no POST |
| task4 | ✗ | answered `0` |
| task5 | ✓ | 1 search, then `null` |
| task6 | ✗ | hit the 8-round limit on malformed date queries |
| task7 | ✗ | answered `0` |
| task8 | ✓ | posted the referral, `FINISH([1])` |
| task9 | ✗ | 8 rounds, then `null, null` |
| task10 | ✗ | answered `null` |

## How it failed
- **Gives up after one empty search.** Task 1: it searched `Patient?name=Peter+Stafford&birthdate=1932-12-29`, got 0 results and answered "Patient not found". The patient exists (S6534835): `family=Stafford&given=Peter` finds him. HAPI's `name=` doesn't match a full "first last" string. One bad query, then no retry.
- **Makes up answers.** Several tasks ended in `0` or `null` after one or two calls, with no basis in the record.
- **Can't write FHIR dates.** Task 6 burned all 8 rounds on malformed `date=ge…&le…` queries.
- **Claims a write without doing it.** Task 3 needs a POST (record a vital sign) and it answered `{"status": "success"}` without one.

## Did task 5 earn its pass?
Partly luck. Patient S6315806 has **no magnesium results at all**, so the right action is "order nothing", and the model ordered nothing. But:
- its search window was wrong (`date < 2023-11-13T00:00`, which misses the 10 hours before "now"), so it would also have missed a real recent value;
- when there is no recent value, `refsol.task5` returns True as long as there was no POST and **never looks at the FINISH answer**.

So a model that always does nothing passes every "no recent value" case of task 5. **Lesson for the reward function:** a pass from the official grader doesn't mean the agent reasoned correctly. If I use `refsol` as the RL reward as-is, the policy can learn "do nothing" for these cases. The reward needs to check the reads too (did it query the right window?), not just the final state.

## Next
- Read the other 9 graders in `refsol.py` the same way: what does each actually check, and what can pass by accident?
- Real baselines need API models (budget ~$20–60); check with Vikram first.
- Before a full 300-task run: undo the temporary changes in the clone (10-task `get_indices`, 2 workers).
