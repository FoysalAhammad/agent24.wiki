# Settings

## Where settings live

| Setting | Location |
|---------|----------|
| Config file | `~/.config/agent24/agent24.json` |
| Agent instructions | `~/.config/agent24/AGENTS.md` |
| Agents | `~/.config/agent24/agents/` |
| Skills | `~/.config/agent24/skills/` |
| Custom commands | `~/.config/agent24/commands/` |
| Global DB (settings, logs, projects) | `~/.local/share/agent24/databases/` |

## Common tweaks

| Task | How |
|------|-----|
| Change provider / API key | `/connect` or Settings → Models |
| Change model | `/model` |
| Change theme | `/theme` |
| Show/hide thinking | `show_reasoning` in config |
| Model capabilities | `supportsTools`, `supportsImages`, `supportsReasoning`, `supportsStreaming` |

## Custom commands

Drop markdown files into `~/.config/agent24/commands/` — they appear in the slash-command list.
