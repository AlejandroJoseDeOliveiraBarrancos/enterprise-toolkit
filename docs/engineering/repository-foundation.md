# Repository and release foundation

**Project 1** · [Schedule and status](../roadmap/README.md)

## Scope

Establish a consistent development and distribution environment for all future libraries. The deliverable is a modular monorepo with independent package releases.

**Technologies:** Python, uv, GitHub Actions, Ruff, pytest, pytest-bdd (Gherkin), Docker.

**Out of scope:** custom build systems, or a complicated internal developer portal.

## Functionality

- Package generation
- Testing, including BDD scenarios
- Automated quality gates
- Linting
- Type checking
- Versioning
- Documentation
- Releases

```mermaid
flowchart LR
    template["Package template"] -->|"generates"| package["New package"]
    package --> pr["Pull request"]
    pr --> checks["Lint, type check, test"]
    checks -->|"fail"| package
    checks -->|"pass"| main["Merge to main"]
    main --> tag["Version tag for one package"]
    tag --> release["Build and publish artifact"]
```

## Acceptance criteria

- [ ] A new library can be generated from a template.
- [ ] Every package can be installed independently.
- [ ] Pull requests automatically execute quality checks.
- [ ] Tagged releases generate distributable artifacts.
- [ ] Every package follows a consistent documentation structure.

Supply-chain checks and architecture fitness functions are described in [Engineering practices](engineering-practices.md).

## Open choices

- **Type checker:** type checking is required, but no tool has been selected.
- **Registry:** releases must go to a package or container registry; none has been selected.
