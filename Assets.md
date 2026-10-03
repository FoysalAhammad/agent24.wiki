# 📦 Assets

Downloadable extras live in the repository under
[`assets/`](https://github.com/FoysalAhammad/agent24/tree/main/assets) — get
them one by one, or ask the agent to install.

## 🗂️ What is where

| Folder | Install into |
|--------|--------------|
| `skills/` | `~/.config/agent24/skills/` |
| `commands/` | `~/.config/agent24/commands/` |
| `config/tui.json` | `~/.config/agent24/tui.json` *(back yours up first)* |
| `fonts/` | `/data/data/com.agnt24/cache/fonts/` |
| `termux/` | terminal banner — ships in the APK, source copy here |

## ⬇️ Download pattern

```text
https://raw.githubusercontent.com/FoysalAhammad/agent24/main/assets/<folder>/<file>
```

```bash
curl -L -o ~/.config/agent24/skills/settings-customization.md \
  https://raw.githubusercontent.com/FoysalAhammad/agent24/main/assets/skills/settings-customization.md
```

## ✅ After installing

- **Skills / commands** — live next turn; `/skills` lists them
- **Settings** — apply on the next config read
- **Fonts** — PDF tools pick them up immediately (UI/terminal fonts are baked
  into the APK)

## 🤖 Let the agent do it

> "install the skills from the repo"
> "add the Fira Code font"

It fetches only from this repository, installs to the right folder and shows
`ls -la` proof when done.


---

<div align="center">

**[🏠 Home](Home)** · [Docs site](https://foysalahammad.github.io/agent24) ·
[Repository](https://github.com/FoysalAhammad/agent24) ·
[Report an issue](https://github.com/FoysalAhammad/agent24/issues)

</div>
