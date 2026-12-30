# Factoring reference application

Invoice investigation and financing scenarios. Status: planned, not implemented. See the [shared rules and acceptance criteria](../README.md).

## Workflow

Investigate invoices, verify contracts and calculate financing scenarios.

```mermaid
flowchart LR
    invoice["Invoice"] --> investigate["Investigate invoice"]
    investigate --> verify["Verify contract"]
    verify --> calculate["Calculate<br/>financing scenarios"]
    calculate --> report["Demonstration report"]
```

## What this application owns

The factoring approval workflow and the financing calculations.
