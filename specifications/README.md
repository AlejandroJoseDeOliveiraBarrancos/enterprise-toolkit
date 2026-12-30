# Specifications

Executable descriptions of how the toolkit behaves, written in Gherkin and run with `pytest-bdd`. Behavior-driven development (BDD) is the standard for every library: acceptance criteria become scenarios that can be run.

Feature files go in `features/`. None have been written yet.

Scenarios take the place of a separate integration test suite. They do not replace the other [engineering practices](../docs/engineering/engineering-practices.md), such as unit tests, property-based tests and benchmarks. Unit tests stay with their package.

## Examples

### Permissions

```gherkin
Feature: Tool permissions

  Scenario: An agent cannot run a tool it is not authorized to use
    Given a registered tool that requires the "approve_payment" permission
    And an agent without that permission
    When the agent tries to run the tool
    Then the tool does not run
    And the denied attempt is recorded in the audit log
```

### Shared budgets

This scenario combines Redis, Lua, concurrency, AI resource management and observability.

```gherkin
Feature: Agent execution budget

  Scenario: Concurrent agents cannot exceed a shared budget
    Given a tenant has 1000 available tokens
    When two agents request 600 tokens concurrently
    Then only one reservation is accepted
    And the remaining available budget is 400 tokens
    And both reservation attempts are recorded
```

### Reports

```gherkin
Feature: Automated financial report generation

  Scenario: Generate a report from verified financial data
    Given a validated financial dataset
    And a configured corporate document template
    When the financial report is generated
    Then a valid PDF document is produced
    And every reported financial value matches the dataset
    And the report contains its source and version information
```

## Planned features

| Behavior | Packages |
|---|---|
| One trace follows an API request through a model call and a database query | `api-foundation`, `ai-runtime`, `postgres-toolkit`, `telemetry` |
| `ai-runtime` works with and without `telemetry` installed | `ai-runtime`, `telemetry` |
| An agent runs registered tools and cannot bypass permissions | `agent-runtime`, `tool-registry` |
| An agent run produces traces | `agent-runtime`, `telemetry` |
| Concurrent agents cannot exceed a shared budget | `agent-runtime`, `redis-toolkit`, `telemetry` |
| A report matches its validated source data | `document-engine` |
| A live Amazon Bedrock call succeeds | `ai-runtime` |

## Rules

- Describe observable behavior, not implementation details.
- Turn a component's acceptance criteria into scenarios where they describe behavior.
- Keep client business rules out. Scenarios for a business workflow belong to its [reference application](../examples/README.md).
- Tag scenarios that need live credentials with `@live`, so that the rest can run without them.
