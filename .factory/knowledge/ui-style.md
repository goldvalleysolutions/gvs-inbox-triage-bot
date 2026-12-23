# UI style and frontend rules

Derived from `bot/theme.yaml`, `bot/services/brief.py`, and Core patterns.

## Tokens

| Token | Value |
| --- | --- |
| Primary accent | Gold #EDAA4B (Core default) |
| Background | White |
| Text | Slate-900 |
| Font | Inter (Core default) |

## Visual rules

- **UI-001 (must)**: Use Core's `page()` helper from `core.ui.html` for all bot pages. It handles layout, CSP, and CSRF tokens.
- **UI-002 (must)**: Escape all user-provided text with `esc()` before rendering. Never inject raw user input into HTML.
- **UI-003 (should)**: Brief page content uses `<br>` for line breaks, not `<pre>`, so text wraps at 390px mobile viewport.
- **UI-004 (must)**: CSP forbids inline styles. Use class-based styling only.

## Bot pages

- **UI-005 (must)**: Bot pages live under `/r/<slug>/`. The brief page is `/r/inbox-triage/brief`.
- **UI-006 (must)**: Form buttons must have an `id` attribute for e2e testing (e.g., `id="run-brief"`, `id="forget-mailbox"`).
- **UI-007 (should)**: Show error messages with `class="error"` and `role="alert"` for accessibility.

## Theme

- **UI-008 (may)**: `theme.yaml` sets `brand_name`. Bot admin can override colors live in `/admin`.
