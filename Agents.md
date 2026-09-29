# Agents

## Primary agents

| Agent | Permissions | Purpose |
|-------|-------------|---------|
| `build` | everything allowed | default agent, executes tasks |
| `plan` | edit/bash ask, read allow | read-only analysis |

## Subagents (invoked by the `task` tool or @mention)

| Agent | Access | Purpose |
|-------|--------|---------|
| `general` | all tools, no todos | multi-step tasks |
| `explore` | read-only | fast codebase search |
| `scout` | read + web | external docs & dependency research |

## System agents (automatic)

- **compaction** — runs when context passes ~80% tokens.
- **title** — generates a 3–5 word session title after the first message.
- **summary** — generates a session summary on session switch.

## Switching

Use `/build` or `/plan`, or mention an agent with `@name` in your message.
