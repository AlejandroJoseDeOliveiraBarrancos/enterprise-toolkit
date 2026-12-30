# api-foundation

Reduces repetitive backend setup across new Python services.

**Project 10** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when starting a FastAPI service that should handle errors, pagination, health checks and configuration in the same way as your other services.

**Technologies:** FastAPI, Pydantic, ASGI middleware, OpenAPI.

## How it works

```mermaid
flowchart LR
    request["Request"] --> context["Request context<br/>middleware"]
    context --> auth["Authentication hook<br/>supplied by the application"]
    auth --> validation["Validation"]
    validation --> handler["Application handler"]
    handler --> response["Response with<br/>standard pagination"]
    auth -.->|"denied"| error["Standard error response"]
    validation -.->|"invalid"| error
    handler -.->|"exception"| error
```

## Capabilities

- Application initialization
- Configuration management
- Standardized error responses
- Request validation and context
- Health and readiness endpoints
- Pagination
- Authentication extension points

**Optional:** rate limiting shared between service instances, through [`redis-toolkit`](../redis-toolkit/README.md).

## Acceptance criteria

- [ ] A new service can use the foundation without importing unrelated toolkit packages.
- [ ] At least two example APIs use identical error and pagination conventions.
- [ ] Invalid requests are handled consistently.
- [ ] Health endpoints detect configured dependency failures.
- [ ] Authentication remains configurable by the consuming application.
- [ ] OpenAPI documentation is generated for each service.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
