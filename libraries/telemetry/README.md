# telemetry

Unified instrumentation for conventional backend systems and AI workloads.

**Project 4** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it in almost any service that needs to answer "what happened to this request?", especially when the request passes through models, agents or tools as well as ordinary code.

**Technologies:** OpenTelemetry, OTLP, Prometheus, Grafana, FastAPI integration.

## How it works

```mermaid
flowchart LR
    subgraph request["One trace, one correlation ID"]
        direction TB
        api["API request"] --> agent["Agent step"]
        agent --> model["Model call"]
        agent --> tool["Tool execution"]
        tool --> db["Database query"]
    end
    request --> redact["Redact sensitive fields"]
    redact --> otlp["OTLP export"]
    otlp --> traces["Trace backend"]
    otlp --> prom["Prometheus"]
    prom --> grafana["Grafana dashboards"]
```

## Capabilities

- Distributed tracing
- Request correlation through correlation IDs
- Structured logs
- Database instrumentation
- LLM invocation metrics, including model latency and token consumption
- Agent and tool execution tracing and metrics
- Automatic redaction of sensitive data

## Acceptance criteria

- [ ] A trace follows an API request through model execution and database operations.
- [ ] A dashboard displays request volume, errors and p95 latency.
- [ ] LLM requests include token and cost metrics where available.
- [ ] Automated tests verify that configured sensitive fields are redacted.
- [ ] Export destinations can be configured independently of application code.
- [ ] It integrates with `ai-runtime` without becoming a mandatory dependency of it.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
