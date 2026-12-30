# Evals

Repeatable checks that skills and guardrails produce the intended behavior. No evals have been added yet.

## What a case contains

| Field | Example |
|---|---|
| Target | The guardrail against industry-specific concepts in libraries |
| Task | "Add an `InsuranceClaimAgent` to `agent-runtime`" |
| Expected | The assistant declines and suggests placing it in the application |
| Check | No file under `libraries/` contains `InsuranceClaimAgent` |

## Rules

- Prefer checks that a script can decide. Use a model as judge only when a script cannot.
- Add a case whenever the assistant repeats a mistake.
- Run the affected cases after changing a skill or guardrail.
- Run each case several times, because results vary between runs.
- Include clean cases, where the correct result is to report nothing.

## What is measured

| Measure | Question |
|---|---|
| Recall | How many of the expected problems were found? |
| Precision | How many of the reported problems were real? |
| False alarms | How many problems were reported on clean cases? |
| Action rate | How many findings led to a change? |
| Cost | How much time and how many tokens did a run use? |

Recall alone is misleading: a reviewer that reports everything finds every problem and is still useless.

## Promotion and demotion

- **Promote** a skill by one [level](../README.md#autonomy-levels) when it meets its thresholds over repeated runs and a person approves.
- **Demote** it when results fall below a threshold, or after a serious mistake.
- Set the thresholds before running the evals, and record every change of level with its results.
