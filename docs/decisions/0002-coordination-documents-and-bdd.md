# 0002. Add distributed coordination, document generation and BDD

**Status:** accepted. Amends [0001](0001-build-order.md).

## Context

The twelve-project plan had no shared way to coordinate concurrent processes, no way to produce professional documents, and no executable form for its acceptance criteria. The aim is a stronger engineering identity without adding technologies for their own sake.

## Decision

Adopt these technologies, each for a specific problem:

| Technology | Application | Libraries affected | Professional value |
|---|---|---|---|
| BDD / Gherkin | Executable business and system specifications | All libraries | Engineering quality |
| Lua and Redis | Atomic operations and distributed coordination | Agent Runtime, AI Runtime, API Foundation | Distributed systems |
| Lua and Pandoc | Programmable document transformations | Knowledge Engine, Document Engine | Document engineering |
| LaTeX | High-quality, automated PDF reports | AI Evaluations, Document Engine | Enterprise document automation |
| Lua scripting extensions | Configurable, trusted application behavior | Data Pipelines, Knowledge Engine | Extensible architectures |

In practice:

- Add two libraries, [`redis-toolkit`](../../libraries/redis-toolkit/README.md) and [`document-engine`](../../libraries/document-engine/README.md).
- Write acceptance criteria as Gherkin scenarios in [`specifications/`](../../specifications/README.md), run with `pytest-bdd`.
- Use BDD scenarios in place of a separate integration test suite. The proposal suggested keeping both; one suite avoids describing the same behavior twice.
- Adopt the [engineering practices](../engineering/engineering-practices.md) that match each package's risks.

## Consequences

- The [roadmap](../roadmap/README.md) grows from 12 to 14 projects and by 14–22 hours. Projects after the fourth are renumbered.
- The Redis toolkit precedes the Agent Runtime, so execution budgets can be shared between processes.
- The API Foundation, PostgreSQL Toolkit and AWS modules come later than before.
- Redis, Pandoc and LaTeX are additional system dependencies. They stay optional for packages that can work without them.
- Lua scripting extensions run only trusted scripts. Running untrusted scripts would need a separate decision about isolation.

## Open question

The AWS modules do not include managed Redis. Decide whether to add a module before deploying an application that uses `redis-toolkit`.
