# Research protocol — v0.1

Status: proposed methodology; no comparative results established.

## Research question and hypotheses

RQ1: Under matched budgets and tool access, does a coordinated multi-agent workflow improve verified task success relative to a single agent?

- H1: Curator–executor separation improves verified artifact quality.
- H2: Explicit handoffs and checkpoints reduce recovery time after failures.
- H3: Resource-aware execution improves time or cost on heterogeneous infrastructure.
- H4: Coordination introduces measurable overhead that may outweigh its benefits on small tasks.

Null hypotheses: no measurable improvement for the respective outcomes. Negative and inconclusive results are valid outcomes.

## Study design

| Condition | Definition |
|---|---|
| A — single agent | One agent performs planning, execution and self-checking |
| B — coordinated | A curator delegates execution and evaluates returned evidence |
| C — independent review | Condition B plus a separate reviewer |
| D — human-supervised reference | Optional reference with recorded human interventions |

Use the same task specification, starting artifacts, permitted tools, acceptance tests, model capability where possible and aggregate time/token/financial budgets. When model capability or available compute differs, disclose the confound rather than attributing the difference to orchestration.

Start with at least five paired pilot tasks per applicable condition; use pilot variability to design a larger evaluation. Alternate or randomize run order where feasible. Reset the starting state for each run. Keep held-out acceptance tests separate from execution prompts when practical.

## Candidate workloads

1. Produce and validate a small software artifact against deterministic tests.
2. Diagnose a reproducible hardware/backend compatibility issue.
3. Produce a layered creative asset against a predefined technical checklist.
4. Resume a benign task following a simulated interruption or tool failure.

Specify acceptance criteria before execution. Use only permitted tools, accounts and datasets. No real service disruption is required for fault injection.

## Metrics

| Metric | Measurement |
|---|---|
| Verified success | Passed acceptance criteria / total criteria; report complete success separately |
| Quality | Predefined rubric; blinded independent assessment when feasible |
| Time | Wall-clock elapsed time and active execution time |
| Resource consumption | Tokens, compute time, peak RAM/VRAM, actual billed cost where available |
| Human intervention | Number, type and duration of interventions |
| Recovery | Time to a valid resumed state; retries; lost work |
| Reproducibility | Independent rerun outcome with the recorded configuration |
| Coordination overhead | Messages, handoff latency and curator/reviewer resource use |

Record unavailable measurements as unknown, not zero. Report all attempts, including failed and aborted runs. Summarize paired differences, sample sizes and dispersion; avoid broad claims from pilot samples.

## Evidence policy

- Proposed: architecture, hypothesis or planned experiment.
- Observed: recorded outcome from a specific run.
- Verified: outcome supported by inspectable artifacts and acceptance tests.
- Replicated: outcome reproduced independently under documented conditions.

Record model and tool versions, environment, task revision, prompts or sanitized summaries, commands, timestamps, artifact hashes where practical, and limitations. Do not equate an agent's statement of completion with a verified artifact.

## Safety and authorization

Human approval is required for consequential external actions, new spending, disclosure of private data and privilege changes. Use scoped credentials; keep secrets outside version control. Stop on access denial, budget exhaustion or ambiguous authorization. Record service restrictions as constraints, not targets for bypass.

Use the [experiment template](../experiments/TEMPLATE.md) for all runs.
