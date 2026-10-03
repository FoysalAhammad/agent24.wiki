# 📚 Skills

Skills are markdown files that teach the agent a specialised workflow — they
load on demand instead of living in every prompt.

## 📍 Where they live

```
~/.config/agent24/skills/<name>.md
```

`/skills` lists what is loaded. The `skill` tool pulls one in mid-task.

## 📥 Install more from the repository

The repo ships ready-made skills under
[`assets/skills/`](https://github.com/FoysalAhammad/agent24/tree/main/assets/skills):

```bash
curl -L -o ~/.config/agent24/skills/settings-customization.md \
  https://raw.githubusercontent.com/FoysalAhammad/agent24/main/assets/skills/settings-customization.md
```

Or simply ask the agent: **"install the settings skill from the repo"** —
it downloads, installs and verifies for you. New skills work from the next
turn. See [[Assets]] for every downloadable folder.

## ✍️ Writing your own

<details>
<summary>Anatomy of a skill file</summary>

```markdown
# Skill name

One paragraph: when this skill should be used.

## Steps
1. What to do first
2. What to do next

## Notes
Constraints, examples, gotchas.
```

Drop the file in the skills folder — done.

</details>


---

<div align="center">

**[🏠 Home](Home)** · [Docs site](https://foysalahammad.github.io/agent24) ·
[Repository](https://github.com/FoysalAhammad/agent24) ·
[Report an issue](https://github.com/FoysalAhammad/agent24/issues)

</div>
