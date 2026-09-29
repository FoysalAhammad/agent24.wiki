# Sessions

## Lifecycle

1. **startNewSession** — id `session_<timestamp>`, metadata created, system message saved.
2. **loadSession** — loads messages, updates timestamp.
3. **deleteSession** — removes db, folders and metadata.

## Queue

If a session is busy, new messages go into a queue and show `Queued (N pending)`; they drain when the current task finishes.

## Auto features

| Feature | Trigger |
|---------|---------|
| Auto-title | first user message |
| Auto-summary | session switch |
| Auto-compaction | tokens > 80% |
| Auto-queue | session busy |

## Data

Per-session SQLite db under `.local/share/agent24/sessions/<id>/session.db` (tables: `messages`, `todos`). Global db holds `settings`, `logs`, `projects`, `session_metadata`.
