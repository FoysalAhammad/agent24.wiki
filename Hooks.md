# Hooks

Hooks let you run your own commands at fixed points in the agent's lifecycle.

## Concepts

| Hook | Fires when |
|------|------------|
| Pre-tool | before a tool executes (can block or modify) |
| Post-tool | after a tool returns (can post-process output) |

## Example use cases

- Auto-format on every `edit` (`prettier`, `ktlint`)
- Run tests after a `write`
- Log every `bash` command to a file
- Block dangerous commands before they run

## Config

Hooks are declared in `~/.config/agent24/agent24.json`. Each entry has a hook type, the tool it targets, and the shell command to run.

## Notes

- Hooks run in the terminal environment, so they can use `pkg`/`python3` and your PATH.
- A failing hook reports its output back to the agent.
- Keep hooks fast — they sit in the tool execution path.
