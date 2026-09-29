# Troubleshooting

**Invalid API key (401)** — check Settings → Models, reconnect with `/connect`.

**Quota exhausted (402)** — add credits or switch provider/model.

**Model not found (404)** — pick another model via `/model`.

**Rate limited (429)** — wait; automatic backoff retries 5s/10s/15s.

**Provider 5xx** — auto fallback to Pollinations kicks in.

**Context too long** — run `/compact`; chat history is kept, only context is summarized.

**Stuck agent** — the `doom_loop` permission triggers recovery; start fresh with `/new`.

**UI dump not working** — enable the accessibility service when prompted, retry.

**Wrong mode** — if edits ask for approval, you are in `/plan`; switch with `/build`.

## Reset

- `/clear` — clear current chat.
- `/new` — brand new session.
- Delete a session from the session list if you want it gone permanently.
