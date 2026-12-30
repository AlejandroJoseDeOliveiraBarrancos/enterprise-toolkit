# Healthcare reference application

Document verification and healthcare payment intelligence. Status: planned, not implemented. See the [shared rules and acceptance criteria](../README.md).

## Workflow

Extract healthcare documents, verify providers and investigate payment records.

```mermaid
flowchart LR
    docs["Healthcare documents"] --> extract["Extract data"]
    extract --> verify["Verify provider"]
    verify --> investigate["Investigate<br/>payment records"]
    investigate --> report["Demonstration report"]
```

## What this application owns

Healthcare document schemas, policies and contracts, and the definition of an accurate medical extraction.
