# Hooks

Code that runs automatically around an assistant's actions and can block them. Guardrails ask; hooks enforce. No hooks have been added yet.

## Planned hooks

| Hook | Blocks |
|---|---|
| Protect secrets | Reading or printing environment files, keys and password files |
| Protect history | Force pushes, and commits that contain secrets |
| Protect dependencies | Imports from `examples/` or `agency/` inside a library |

## Rules

- Match the action and file path, not just a word. A document that mentions secrets is not a secret.
- Explain what was blocked and what to do instead.
- Test every hook with actions it must block and actions it must allow.
- Keep hooks fast, because they run on every matching action.
