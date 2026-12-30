# Engineering practices

Techniques used to show that the toolkit is correct, resilient and safe to change. The [quality standards](quality-standards.md) say what every package must achieve; this page says how.

## Practices

| Practice | Where it is used | Value | What it catches |
|---|---|---|---|
| Behavior-driven development with Gherkin | All libraries | Standard for the whole toolkit | Behavior that differs from what was agreed |
| Property-based testing with Hypothesis | Financial calculations and data processing | Very high | Inputs nobody thought to test |
| Chaos and fault injection | Agents, queues and distributed systems | Very high | Failures that appear only when a dependency breaks |
| Reproducible benchmarks | All performance-sensitive libraries | Very high | Performance claims that cannot be checked |
| Architecture Decision Records | Every library | High | Decisions whose reasons have been forgotten |
| Architecture fitness functions | CI/CD and dependency boundaries | High | Imports that break the intended structure |
| Consumer-driven contract testing | APIs and MCP tools | High | Changes that break a consumer |
| Golden master testing | AI evaluations and PDF reports | High | Unintended changes in output |
| SBOM and dependency scanning | Automated releases | High | Vulnerable or unknown dependencies |
| Performance regression gates | PostgreSQL, Redis and retrieval | High | Changes that make the system slower |

None of these is in place yet. A package adopts those that match its risks, not all of them.

## How they fit together

[BDD scenarios](../../specifications/README.md) replace a separate integration test suite. They complement unit tests, property-based tests and performance benchmarks, and do not replace them.

```mermaid
flowchart LR
    change["Change"] --> fast["Unit and property-based tests,<br/>architecture fitness functions"]
    fast --> behavior["BDD scenarios, contracts<br/>and golden masters"]
    behavior --> resilience["Fault injection and<br/>performance gates"]
    resilience --> release["Release with SBOM and<br/>dependency scan"]
```

## Where the records live

- Decisions: [docs/decisions](../decisions/README.md)
- Scenarios: [specifications](../../specifications/README.md)
- Measurements: [benchmarks](../../benchmarks/README.md)
