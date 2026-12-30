# Financial intelligence reference application

Financial analysis with evidence-backed reports. Called "Finance" elsewhere in the documentation. Status: planned, not implemented. See the [shared rules and acceptance criteria](../README.md).

## Workflow

Analyze financial statements and generate evidence-backed company reports.

```mermaid
flowchart LR
    statements["Financial statements"] --> analyze["Analyze statements"]
    analyze --> evidence["Link findings<br/>to evidence"]
    evidence --> report["Company report"]
```

## What this application owns

Financial statement schemas, analysis rules and the report format.
