# Skills

Skills are markdown instruction files that extend the agent with specialized knowledge.

## Location

`~/.config/agent24/skills/` — one `.md` file per skill.

## Usage

| Action | How |
|--------|-----|
| List skills | `/skills` |
| Load a skill | the agent calls the `skill` tool with `{ "name": "skill-name" }` |
| Add a skill | drop a new `.md` file into the skills folder |

Loaded skills are listed in the system prompt, so the agent knows what is available before you ask.

## Example

```
skill -> { "name": "settings-customization" }
```

## Writing a skill

- One focused topic per file.
- Use headings and tables — the agent parses them well.
- Keep it short; the skill is injected into context when loaded.
