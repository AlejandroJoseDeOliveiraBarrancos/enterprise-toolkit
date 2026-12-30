# Reuse and adoption

Reuse is demonstrated by building three different applications on the same toolkit, each backed by real datasets. The applications are described in [examples](../examples/README.md).

## Planned component reuse

Every component is proposed for all three applications, except where marked "To decide". Nothing has been verified yet.

| Component | Healthcare | Factoring | Finance |
|---|:---:|:---:|:---:|
| AI evaluations | Planned | Planned | Planned |
| Agent runtime | Planned | Planned | Planned |
| Knowledge engine | Planned | Planned | Planned |
| MCP tools | Planned | Planned | Planned |
| Data pipelines | Planned | Planned | Planned |
| API foundation | Planned | Planned | Planned |
| Observability | Planned | Planned | Planned |
| PostgreSQL | Planned | Planned | Planned |
| AWS modules | Planned | Planned | Planned |
| Document engine | Planned | Planned | Planned |
| Redis toolkit | To decide | To decide | To decide |

Change a cell to **Verified** only when the application runs on a released version of the component without modifying it.

The matrix does not list `ai-runtime`, because the original plan omitted it. Add a row if it is to be measured in the same way.

## What to measure

For every reference application, record:

- how much reusable infrastructure and code was adopted without modification;
- development effort with and without the toolkit.

The strongest evidence is actual adoption: for example, two independent applications using the same agent runtime and evaluation framework without changing their source code.

## Completion, adoption and impact

These are separate objectives. Reaching one does not imply the next.

```mermaid
flowchart LR
    completion["<b>Completion</b><br/>Passes its acceptance criteria<br/>and has a usable release"]
    adoption["<b>Adoption</b><br/>Another project successfully<br/>uses that release"]
    impact["<b>Impact</b><br/>Measurably reduces effort, improves<br/>reliability or adds a new capability"]
    completion --> adoption --> impact
```

Impact means that the library measurably reduces development effort, improves reliability, or adds a business capability that was previously unavailable.
