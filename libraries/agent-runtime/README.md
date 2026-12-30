# agent-runtime

A thin, reusable layer around LangGraph for reliable enterprise agent execution.

**Project 8** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when an agent must survive interruptions, stay within a budget and ask a person before doing something sensitive. Typical uses are insurance processing, financial investigations, RPA, automated code review and document processing.

It does not replace LangGraph, and it contains no industry-specific agents. See [Domain independence](../../docs/architecture/domain-independence.md#example).

**Technologies:** LangGraph, Python, Pydantic, PostgreSQL checkpointing, MCP.

## How it works

```mermaid
flowchart TB
    start(["Start execution"]) --> load["Load workflow and<br/>last checkpoint"]
    load --> budget{"Budget and<br/>time left?"}
    budget -->|"no"| stopped(["Stopped: limit reached"])
    budget -->|"yes"| select["Select next action"]
    select --> review{"Review needed?"}
    review -->|"yes"| approval["Human approval"]
    approval -->|"rejected"| budget
    approval -->|"approved"| execute["Execute authorized tool"]
    review -->|"no"| execute
    execute -->|"failure: retry or fallback"| budget
    execute -->|"success"| validate["Validate result and<br/>save checkpoint"]
    validate --> complete{"Complete?"}
    complete -->|"no"| budget
    complete -->|"yes"| final(["Final result"])
```

Approval comes before execution, because a restricted operation must not run until a person has allowed it.

## Capabilities

- Typed workflow state
- Persistent checkpoints
- Tool orchestration with tool permissions
- Human approval checkpoints
- Execution timeouts and retry policies
- Step and token budgets
- Failure and cancellation handling

**After the MVP:** cost budgets. These belong to the component's overall scope but not to the project's MVP feature list.

**Optional:** execution and token budgets shared between concurrent agents, through [`redis-toolkit`](../redis-toolkit/README.md).

## Acceptance criteria

- [ ] At least two unrelated business workflows run.
- [ ] Interrupted workflows can resume from persisted state.
- [ ] Execution terminates when its configured budget is exhausted.
- [ ] Restricted operations require human approval.
- [ ] Failed tools follow configurable retry or fallback behavior.
- [ ] Agent state remains isolated across concurrent executions.
- [ ] Execution produces OpenTelemetry traces.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
