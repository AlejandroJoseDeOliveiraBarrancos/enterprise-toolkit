# 0001. Build order and effort estimates

**Status:** accepted

## Context

The plan was drafted twice. The first draft ordered ten components by strategic value. The second turned them into twelve projects with specifications, adding the repository foundation and the reference applications. The two differ in both order and hours.

## Decision

Follow the second plan. Its order and estimates are maintained in the [roadmap](../roadmap/README.md).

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
