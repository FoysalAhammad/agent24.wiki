# Tools

18 built-in tools:

| Tool | Purpose |
|------|---------|
| `bash` | run shell commands |
| `shell` | persistent shell sessions |
| `read` / `write` / `edit` | file operations |
| `grep` / `glob` / `list` | search & navigate |
| `diff` / `apply_patch` | review and apply changes |
| `webfetch` / `websearch` | internet access |
| `task` | delegate to a subagent |
| `skill` | load a specialized skill |
| `question` | ask the user interactively |
| `todowrite` / `todoread` | task lists |
| `git` | git status/diff/commit/branch/log |

## Example calls

```
bash   -> { "command": "ls -la" }
read   -> { "path": "/path/to/file" }
edit   -> { "path": "f.kt", "oldString": "a", "newString": "b" }
grep   -> { "pattern": "regex", "path": "/src" }
task   -> { "description": "find X", "prompt": "...", "subagent_type": "explore" }
```
