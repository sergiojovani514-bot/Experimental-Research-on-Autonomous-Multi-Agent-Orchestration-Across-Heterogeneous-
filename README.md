# Experimental Research on Autonomous Multi-Agent Orchestration Across Heterogeneous Distributed Computing Environments

> Independent, non-commercial research into reliable collaboration between AI agents, tools and distributed computing resources.

![Status](https://img.shields.io/badge/status-experimental-orange)
![Research](https://img.shields.io/badge/research-multi--agent%20systems-blue)
![Reproducibility](https://img.shields.io/badge/evidence-required-informational)

## Abstract

This project investigates how heterogeneous AI agents can cooperate on complex technical and creative tasks while operating across local computers, remote servers and authorized cloud environments. The research focuses on task decomposition, curator–executor feedback, tool interoperability, resource-aware scheduling, recovery from failures, and the reproducibility of experimental results.

The central question is whether coordinated agents can improve task completion, reliability and resource efficiency compared with a single-agent baseline under equivalent constraints.

**Status:** early-stage independent research. This repository establishes the research protocol and documentation structure. It does not yet contain a validated orchestration framework or comparative benchmark results.

## Research objectives

- Evaluate coordination between agents with different capabilities and roles.
- Develop auditable handoffs, feedback loops and independent verification.
- Investigate resource-aware execution across CPU, GPU and cloud environments.
- Measure recovery from tool failures, hardware incompatibility and interrupted execution.
- Preserve reusable procedural knowledge without treating unverified claims as facts.
- Compare multi-agent workflows with single-agent and human-supervised baselines.

## Conceptual architecture

```mermaid
flowchart TD
    H["Human supervisor"] --> C["Curator / coordinator"]
    C --> E["Executor agents"]
    E --> L["Local compute"]
    E --> R["Authorized remote compute"]
    E --> T["Specialized tools"]
    L --> A["Artifacts and logs"]
    R --> A
    T --> A
    A --> V["Independent verification"]
    V --> C
    C --> H
    A --> K["Versioned research knowledge"]
    K --> C
```

This diagram represents a proposed architecture, not a deployed system. The human supervisor retains authority over credentials, spending, publication and consequential actions.

## Research workstreams

| Workstream | Scope | Initial status |
|---|---|---|
| Agent orchestration | Task delegation, structured handoffs, curator–executor loops | Protocol design |
| Heterogeneous compute | Compatibility, workload placement, performance measurement | Exploratory |
| Creative production | Multi-stage asset generation and validation | Candidate test workload |
| Resilience | Failure recovery, bounded retries, checkpointing | Planned evaluation |
| Knowledge persistence | Versioned procedures and evidence | Protocol design |
| Governance | Authorization, privacy, resource limits and reproducibility | Design constraints |

Related public hardware research: [VEGA-Revival](https://github.com/sergiojovani514-bot/VEGA-Revival). Results from other projects are not automatically treated as evidence for the central hypothesis.

## Evaluation

Experiments compare a single-agent baseline against a coordinated multi-agent condition with equivalent tasks, tool access and predefined budgets. Outcomes include task success, artifact quality, elapsed time, cost, intervention frequency, error recovery and reproducibility.

See [research protocol](docs/RESEARCH_PROTOCOL.md) and [experiment record template](experiments/TEMPLATE.md).

## Research interviews

- [Interview 001 — Autonomy, Failure Recovery, and Agent Coordination](interviews/001-curator-interview.md), 2026-11-28. A qualitative curator self-assessment of the Vesper exploratory workflow, its failure points, and a proposed state-transfer experiment. Not a controlled benchmark.

## Technical reports

- [Technical Report 001 — Semantic State Continuity and Constraint Preservation](reports/001-semantic-state-continuity.md), 2026-11-28. Three exploratory handoff trials, including an explicitly documented shared-workspace contamination and post-correction scoring in EXP-002. Not a controlled comparison or a verified isolation test.

## Repository map

| Path | Purpose |
|---|---|
| [docs/RESEARCH_PROTOCOL.md](docs/RESEARCH_PROTOCOL.md) | Hypotheses, controls, metrics and evidence rules |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Proposed roles, interfaces and control boundaries |
| [experiments/TEMPLATE.md](experiments/TEMPLATE.md) | Standardized experimental record |
| [ROADMAP.md](ROADMAP.md) | Milestones and acceptance criteria |

## Responsible research

Use only authorized resources and supported access mechanisms. Respect provider terms, applicable sanctions and export-control requirements, privacy obligations and usage limits. Record restrictions as experimental constraints; do not circumvent them. Never publish credentials, personal records or confidential correspondence.

The project is independent and is not affiliated with any AI provider, government agency or academic institution. No regulatory approval, funding, or performance superiority is claimed.

## Contributions

Document hypotheses, methods, configurations and results. Distinguish proposed designs, observations and independently verified findings. Licensing terms for future code and research artifacts have not yet been selected; no additional reuse rights are asserted by this README.
