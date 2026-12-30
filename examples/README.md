# Reference applications

Three small applications that prove the toolkit is genuinely reusable, with minimal or no custom frontend development.

**Project 14** · Status: planned, not implemented · [Schedule](../docs/roadmap/README.md)

| Application | Focus |
|---|---|
| [Healthcare](healthcare/README.md) | Document verification and healthcare payment intelligence |
| [Factoring](factoring/README.md) | Invoice investigation and financing scenarios |
| [Financial intelligence](financial-intelligence/README.md) | Financial analysis with evidence-backed reports |

The reports each one can produce are listed in [`document-engine`](../libraries/document-engine/README.md#what-it-can-produce).

Which components each application uses, and how reuse is measured, is recorded in [Reuse and adoption](../docs/adoption.md).

## Rules

- Applications consume toolkit packages as any external client would. They do not copy source code.
- Application-specific logic stays here, not in the shared libraries.
- No employer-confidential code or data is allowed.

## Acceptance criteria

- [ ] There are three independently runnable demonstrations.
- [ ] Each uses existing toolkit packages without copying their source code.
- [ ] Each has at least one complete business workflow.
- [ ] At least two applications use the same evaluation, agent and retrieval packages.
- [ ] Each generates a reproducible demonstration report.
- [ ] No employer-confidential code or data is included.
- [ ] Application-specific logic remains outside the shared libraries.
