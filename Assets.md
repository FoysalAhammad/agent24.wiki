# Assets

Skills, slash commands, default settings and fonts live in the repository under
`assets/` — download them one by one, or just tell the agent
*"install the X skill from the repo"* and it does the setup for you.

| Folder | Install into |
|--------|--------------|
| `skills/` | `~/.config/agent24/skills/` |
| `commands/` | `~/.config/agent24/commands/` |
| `config/tui.json` | `~/.config/agent24/tui.json` (back yours up first) |
| `fonts/` | `/data/data/com.agnt24/cache/fonts/` |

## Download pattern

```
https://raw.githubusercontent.com/FoysalAhammad/agent24/main/assets/<folder>/<file>
```

Example:

```bash
curl -L -o ~/.config/agent24/skills/settings-customization.md \
  https://raw.githubusercontent.com/FoysalAhammad/agent24/main/assets/skills/settings-customization.md
```

Skills and commands work from the next turn (`/skills` lists them). Fonts in
`cache/fonts/` are picked up by the PDF tools right away.

Browse everything: https://github.com/FoysalAhammad/agent24/tree/main/assets
