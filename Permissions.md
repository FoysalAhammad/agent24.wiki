# Permissions

Each tool is gated by a permission key; values are `allow`, `ask`, `deny`.

| Key | Gates |
|-----|-------|
| `read` | read |
| `edit` | write, edit, apply_patch |
| `bash` | bash, shell |
| `glob`, `grep`, `list` | matching tools |
| `task` | task |
| `webfetch`, `websearch` | web tools |
| `skill`, `question`, `todowrite` | respective tools |
| `external_directory` | anything outside the workspace |
| `doom_loop` | recovery when the agent is stuck |

## Evaluation order

1. Agent-specific permission for the tool name
2. Wildcard `*` permission
3. Default: **allow** (build), **ask** (plan)

## Examples

- `build` → `*: allow`
- `plan` → `edit: ask, bash: ask, read: allow`
