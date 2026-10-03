# 🤖 Agents

## 🎯 Primary agents

| Agent | Permissions | Purpose |
|-------|-------------|---------|
| `build` | everything allowed | default agent — executes tasks |
| `plan` | read allow; edit/bash/write **ask** | analysis first, touches nothing silently |

## 🧩 Subagents (via the `task` tool or `@name`)

| Agent | Access | Purpose |
|-------|--------|---------|
| `general` | all tools | autonomous multi-step tasks |
| `explore` | read-only | fast codebase search & summaries |
| `scout` | read + web | external docs & dependency research |

## ⚙️ System agents (automatic)

<details>
<summary>Run in the background — you never call these yourself</summary>

- **compaction** — summarises context when it passes ~80% of the window.
- **title** — writes a 3–5 word session title after your first message.
- **summary** — builds a session summary when you switch away.

</details>

## 🔀 Switching

- `/build` or `/plan` for primary modes
- `@explore` inside a message to borrow a subagent for one turn
- `/agents` to list everything available


---

<div align="center">

**[🏠 Home](Home)** · [Docs site](https://foysalahammad.github.io/agent24) ·
[Repository](https://github.com/FoysalAhammad/agent24) ·
[Report an issue](https://github.com/FoysalAhammad/agent24/issues)

</div>
