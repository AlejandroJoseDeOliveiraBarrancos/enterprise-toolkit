# tool-registry

Turns existing business functionality into typed, auditable tools that agents can use safely, directly from Python or through MCP.

**Project 7** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when agents need to call capabilities an application already has. Examples are SQL reporting, invoice lookup, document retrieval, calculations and API integrations.

**Technologies:** MCP Python SDK, Pydantic, JSON Schema, Python.

## How it works

Both entry points share one execution path, so neither can skip validation, permissions or auditing.

```mermaid
flowchart TB
    python["Python caller"] --> registry["Registry"]
    mcp["MCP client"] --> server["MCP server"] --> registry
    registry --> input{"Input valid?"}
    input -->|"no"| rejected["Normalized error"]
    input -->|"yes"| auth{"Application<br/>authorizes?"}
    auth -->|"no"| rejected
    auth -->|"yes"| execute["Run function"]
    execute --> output["Validate output"]
    output --> result["Typed result"]
    rejected --> audit[("Audit record")]
    result --> audit
```

## Capabilities

- Registration and discovery of typed tools
- Automated input and output schema generation
- Input and output validation
- Tool execution
- Permission checks, with authentication and authorization hooks
- Error normalization
- Execution auditing
- MCP server exposure

**Optional:** idempotency keys that stop a repeated request from running a tool twice at once, through [`redis-toolkit`](../redis-toolkit/README.md).

## Acceptance criteria

- [ ] At least five independently implemented tools are exposed through MCP.
- [ ] Invalid inputs are rejected before tool execution.
- [ ] Unauthorized tool invocations are blocked.
- [ ] Every invocation generates a traceable execution record.
- [ ] Local functions can be registered without rewriting their business logic.
- [ ] Tools work both directly from Python and through an MCP client.
- [ ] Tool execution cannot bypass the consuming application's permissions.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.
