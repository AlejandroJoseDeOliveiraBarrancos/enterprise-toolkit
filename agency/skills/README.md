# Skills

One folder per skill, each with a `SKILL.md`. No skills have been added yet.

```text
skills/
└── add-provider-adapter/
    ├── SKILL.md
    └── references/        Optional supporting files
```

## Format

```markdown
---
name: add-provider-adapter
description: Add a model provider adapter to ai-runtime. Use when asked to support a new LLM provider.
---

Steps, conventions and checks for the task.
```

The description decides when the skill is used, so state both what it does and when it applies.

## Rules

- Give each skill one task.
- Link to the repository documentation instead of copying it.
- Read third-party skills in full before adding them, including their scripts, and check their license.
- Add at least one [eval](../evals/README.md) for each skill.
