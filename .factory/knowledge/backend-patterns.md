# Backend patterns

Derived from `bot/tools/inbox.py` and `bot/services/brief.py`.

## Tool registration

- **BE-001 (must)**: Register tools through Core's `@tool` decorator from `core.sdk`. Each tool has a name, schema, kind (`read` or `action`), and an `untrusted` flag. See the `TOOLS` tuple in `bot/tools/inbox.py`.
- **BE-002 (must)**: Tools that send data externally (like `email.send`) must be in `approval_required` in `bot/bot.yaml`.

## Data access

- **BE-003 (must)**: Use Core's `store` for settings (`store.get_setting`, `store.set_setting`). Never access the SQLite database directly in bot code except for config.
- **BE-004 (must)**: The inbox cache is JSON-serialized and stored through the store interface as `inbox.cache`. Treat it as transient; it's rebuilt from IMAP on sync.
- **BE-005 (should)**: Purge stale cache entries (older than `retention_days`) on each brief build.

## Mail handling

- **BE-006 (must)**: IMAP is read-only. The bot uses EXAMINE and BODY.PEEK only. Never mark, move, or delete messages.
- **BE-007 (must)**: Mail bodies are truncated to `BODY_KEEP` (8192) characters to limit memory and storage.
- **BE-008 (must)**: Demo mail fixtures are used when `IMAP_HOST` is unset, so the bot works out of the box.

## Classification

- **BE-009 (should)**: Triage classification (`classify`) is rule-based using regex patterns. Categories: clients, billing, vendors, newsletters, other. Urgency: now, today, FYI.
- **BE-010 (must)**: Classification patterns must remain deterministic and testable. No LLM calls in the classification path; the LLM can rephrase in chat but cannot change category or urgency.

## Jobs

- **BE-011 (must)**: Scheduled jobs are registered via `Job` from `core.sdk.jobs`. The daily brief job is `daily_brief`, scheduled `daily 07:00`.
- **BE-012 (should)**: Jobs log their execution through `store.log` with event type `job`.

## Routes

- **BE-013 (must)**: Bot-specific routes live under `/r/<slug>/` (e.g., `/r/inbox-triage/brief`). This is the only allowed pattern for bot HTTP endpoints. (Shared rule BOT-011.)
- **BE-014 (must)**: Form submissions use CSRF tokens via `core.auth.csrf`. Validate every POST with `csrf.valid(request, form)`.
