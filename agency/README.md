# Agency

The AI engineering team for this repository: its skills, its rules, and the evidence that decides how much it may do alone.

The name has two meanings: a group of agents that does work, and the freedom to act. Here, that freedom is earned through measured results.

> **Status: planned.** The structure, initial guardrails and plugin manifests exist. Skills, hooks, profiles and evals do not exist yet.

## Principles

1. **Autonomy is earned.** Each skill starts with little freedom and gains more only when its evals support it.
2. **Claims carry evidence.** "Fixed" or "tested" comes with the command that was run and its result.
3. **Mistakes become evals.** A mistake that matters is recorded as a case, so the same failure is caught next time.
4. **Knowledge is separate from the tool.** Rules are plain Markdown. Only thin adapters, such as the plugin manifests and hooks, are specific to one assistant.
5. **The toolkit is used to build itself.** As libraries become available, Agency adopts them and becomes one of their first real users.

## What is inside

| Part | Responsibility |
|---|---|
| [skills](skills/README.md) | How to carry out recurring tasks |
| [guardrails](guardrails/README.md) | Limits that apply to every task |
| [hooks](hooks/README.md) | Automatic enforcement of the critical limits |
| [profiles](profiles/README.md) | What is particular about each repository or package |
| [evals](evals/README.md) | Proof that the other parts work |
| `.claude-plugin/` | Manifests that package this folder for Claude Code |

Engineering standards are not copied here. They live in the [documentation](../docs/README.md), and people and assistants follow the same ones.

## How it works

```mermaid
flowchart TB
    task["Task"] --> context["Load guardrails and<br/>repository profile"]
    context --> plan["Plan"]
    plan --> build["Build"]
    build --> verify["Verify and<br/>collect evidence"]
    verify -->|"fails"| build
    verify -->|"passes"| review["Independent AI review"]
    review -->|"finding confirmed"| build
    review -->|"clear"| human["Human decision"]
    human --> record[("Outcome record")]
    record --> evals["Eval cases"]
    evals -.->|"improve"| context
    evals -.->|"raise or lower"| autonomy["Autonomy level"]
    autonomy -.->|"limits"| build
    hooks["Hooks"] -.->|"block unsafe actions"| build
```

## Capabilities

| Capability | What it does |
|---|---|
| Plan | Turns a roadmap project into small changes tied to its acceptance criteria |
| Build | Writes code, BDD scenarios and documentation to the repository's standards |
| Verify | Runs the checks and attaches the evidence to each claim |
| Review | Examines a change through separate lenses, such as security, failure recovery, compatibility and domain independence, and tries to disprove each finding before reporting it |
| Follow up | Checks whether earlier findings were resolved and what each fix changed or removed |
| Write | Drafts commits, pull requests, decisions and changelogs, screened for secrets and personal data |
| Protect | Blocks access to secrets and other unsafe actions |
| Measure | Records quality, cost and whether findings were acted on |

## Autonomy levels

A level belongs to one skill, not to the assistant as a whole.

| Level | The skill may | Human role |
|---:|---|---|
| 0. Observe | Read and report | Does the work |
| 1. Propose | Suggest changes without applying them | Applies them |
| 2. Edit | Change files locally | Reviews before commit |
| 3. Deliver | Open a pull request | Reviews before merge |

There is no level for merging, releasing or changing cloud resources without approval. New skills start at level 1 or below. The [promotion rules](evals/README.md#promotion-and-demotion) explain how a level changes.

## Relationship with the toolkit

Agency starts without depending on any toolkit library, then adopts each one when it has a usable release:

| Library | Use in Agency |
|---|---|
| [`ai-evals`](../libraries/ai-evals/README.md) | Run the eval cases and stop regressions |
| [`telemetry`](../libraries/telemetry/README.md) | Trace runs, cost and latency |
| [`tool-registry`](../libraries/tool-registry/README.md) | Give the assistant tools with permissions and an audit record |
| [`knowledge-engine`](../libraries/knowledge-engine/README.md) | Find past decisions and findings |
| [`agent-runtime`](../libraries/agent-runtime/README.md) | Run long tasks with checkpoints, budgets and approvals |

The dependency goes one way: no library may depend on Agency. `ai-evals` evaluates AI features in any application, while [Agency's evals](evals/README.md) are the cases that test this assistant.

## Build order

| Stage | Delivers | Complete when |
|---:|---|---|
| 1 | Guardrails and a hook that protects secrets | Tests show that the hook blocks secret files and allows ordinary documentation |
| 2 | Review skill and its first evals | It is measured on changes with known defects and on clean changes |
| 3 | Plan, build, verify and write skills | One toolkit project is delivered with them |
| 4 | Outcome records and autonomy levels | A skill changes level because of recorded results |
| 5 | Toolkit libraries replace the temporary scripts | Evals run on `ai-evals`, and runs are traced with `telemetry` |
| 6 | Support for a second assistant | The same rules work in both without being duplicated |

## Use it in Claude Code

From the repository root, run once:

```text
/plugin marketplace add ./agency
/plugin install agency@enterprise-toolkit
```

Skills then appear as `agency:<skill-name>`. Claude Code installs a copy, so update the plugin after changing it. The guardrails need no installation, because the root `CLAUDE.md` imports them.

## Boundaries

Agency is an independent work. Do not copy prompts, rules, evals or repository profiles from an employer or client. See [ownership boundaries](../docs/vision.md#ownership-boundaries).
