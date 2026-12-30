# BDD scenarios

Executable descriptions of how the toolkit behaves, written in Gherkin and run with `pytest-bdd`. They take the place of a separate integration test suite. Unit tests stay with their package. None have been written yet.

## Example

```gherkin
Feature: Tool permissions

  Scenario: An agent cannot run a tool it is not authorized to use
    Given a registered tool that requires the "approve_payment" permission
    And an agent without that permission
    When the agent tries to run the tool
    Then the tool does not run
    And the denied attempt is recorded in the audit log
```

## Planned features

| Behavior | Packages |
|---|---|
| One trace follows an API request through a model call and a database query | `api-foundation`, `ai-runtime`, `postgres-toolkit`, `telemetry` |
| `ai-runtime` works with and without `telemetry` installed | `ai-runtime`, `telemetry` |
| An agent runs registered tools and cannot bypass permissions | `agent-runtime`, `tool-registry` |
| An agent run produces traces | `agent-runtime`, `telemetry` |
| A live Amazon Bedrock call succeeds | `ai-runtime` |

## Rules

- Describe observable behavior, not implementation details.
- Turn a component's acceptance criteria into scenarios where they describe behavior.
- Keep client business rules out. Scenarios for a business workflow belong to its [reference application](../examples/README.md).
- Tag scenarios that need live credentials with `@live`, so that the rest can run without them.
