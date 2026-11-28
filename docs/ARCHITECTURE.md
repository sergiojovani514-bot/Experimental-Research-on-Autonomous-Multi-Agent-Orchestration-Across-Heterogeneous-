# Proposed architecture — v0.1

This is a conceptual specification, not an implemented service.

## Roles

| Role | Responsibility |
|---|---|
| Human supervisor | Defines objectives, budget, authorization and acceptance criteria |
| Curator | Decomposes tasks, assigns work, assesses evidence and decides next steps within scope |
| Executor | Performs a bounded task using authorized tools |
| Reviewer | Independently validates artifacts against acceptance criteria |
| Knowledge store | Preserves versioned procedures, findings and provenance |

A single model may act in different roles; this does not establish independent verification. Distinct review contexts and deterministic tests are preferred when possible.

## Execution loop

1. Define goal, acceptance criteria, resource budget and authorized actions.
2. Identify capabilities of available execution environments.
3. Dispatch a bounded work package with an explicit expected artifact.
4. Execute and capture evidence, errors and resource usage.
5. Verify the artifact; request a bounded correction or mark the run blocked.
6. Persist the outcome and update research knowledge only at the supported evidence level.

## Proposed handoff contract

```json
{
  "task_id": "pilot-001",
  "objective": "Produce a testable artifact",
  "acceptance_criteria": ["Predefined test passes"],
  "allowed_tools": [],
  "budget": {"max_attempts": 2},
  "expected_artifacts": [],
  "status": "proposed",
  "evidence": [],
  "blockers": [],
  "requires_human_approval": false
}
```

The example is illustrative, not an active task. A production schema must define units, validation rules, permission checks and mandatory stop conditions.

## Compute and tool abstraction

Describe each execution node using its CPU architecture, GPU/backend, available memory, software versions, network constraints and cost model. Candidate nodes include local CPU/GPU systems, authorized remote servers and cloud runtimes. Choose placement by measured compatibility and workload requirements, not vendor preference.

Adapters should expose bounded capabilities rather than unrestricted credentials. Treat remote output as untrusted until verified. Separate the coordination plane from execution and artifact storage.

## State and recovery

Proposed states: queued, assigned, running, awaiting verification, verified, blocked, failed, cancelled. Retain checkpoints and explicit failure reasons. Apply bounded retries, avoid duplicate external actions, and escalate when authorization or cost limits are reached.

## Trust boundaries

No credentials or raw personal data in prompts, logs or the public repository. Use official integrations and least privilege. Human authorization is required before consequential publication, payment or account changes. Research access is subject to applicable law and provider policies; the design does not assume any regulatory exemption.

## Open engineering questions

- What is the minimum useful handoff schema?
- When is independent review worth its overhead?
- How should resource budgets be normalized across different providers?
- Which state and artifact formats make interrupted work reproducible?
- How should failures be classified without relying on agent self-reports?
