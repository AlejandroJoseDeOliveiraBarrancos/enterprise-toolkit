# 0001. Build order and effort estimates

**Status:** amended by [0002](0002-coordination-documents-and-bdd.md), which adds two projects and renumbers later ones. Project numbers below are the original ones.

## Context

The plan was drafted twice. The first draft ordered ten components by strategic value. The second turned them into twelve projects with specifications, adding the repository foundation and the reference applications. The two differ in both order and hours.

## Decision

Follow the second plan:

| Order | Project | MVP effort |
|---:|---|---:|
| 1 | Repository and release foundation | 3–5 h |
| 2 | AI Runtime | 7–10 h |
| 3 | AI Evaluations | 8–12 h |
| 4 | Telemetry | 5–8 h |
| 5 | Knowledge Engine | 10–14 h |
| 6 | Enterprise Tool Registry | 6–9 h |
| 7 | Agent Runtime | 9–13 h |
| 8 | API Foundation | 4–6 h |
| 9 | PostgreSQL Toolkit | 6–9 h |
| 10 | AWS Infrastructure | 10–14 h |
| 11 | Data Pipeline Toolkit | 10–14 h |
| 12 | Cross-industry Reference Applications | 8–12 h |
| | **Total** | **86–126 h** |

It was planned as 16 weeks at 6–8 hours per week. The current order and estimates are in the [roadmap](../roadmap/README.md).

## Alternative: the first draft

| Order | Component | MVP effort | Strategic value |
|---:|---|---:|---|
| 1 | AI evaluation framework | 8–12 h | Very high |
| 2 | Enterprise tool registry and MCP | 6–10 h | Very high |
| 3 | AI runtime and model adapters | 6–10 h | Very high |
| 4 | Knowledge engine | 10–14 h | Very high |
| 5 | Agent runtime | 10–14 h | Very high |
| 6 | Observability toolkit | 6–10 h | High |
| 7 | Terraform infrastructure modules | 10–16 h | High |
| 8 | Data pipeline toolkit | 10–16 h | High |
| 9 | API foundation | 4–8 h | High |
| 10 | PostgreSQL toolkit | 6–10 h | High |
| | **Total** | **76–120 h** | |

That total covers initial functional versions. It excludes full reference applications and long-term maintenance.

## Consequences

- The repository foundation comes first, so every package shares the same tooling from the start.
- `ai-runtime` precedes `ai-evals`, giving evaluations a standard way to invoke the models they compare. Evaluation remains the highest-priority capability.
- `telemetry` moves into Phase I, so later components can be instrumented as they are built.
- `tool-registry` moves from second to sixth, immediately before the agent runtime that uses it.
- The API and PostgreSQL work precedes the infrastructure and pipelines that build on it.
