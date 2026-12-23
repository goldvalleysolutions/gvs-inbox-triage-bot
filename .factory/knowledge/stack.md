# Stack

Derived from `bot/bot.yaml`, `bot/Dockerfile`, `tests/e2e/requirements.txt`, and code patterns.

| Layer | Choice | Version |
| --- | --- | --- |
| Runtime | Python | 3.12 |
| Base image | Gold Valley Bot Core (`goldvalleysolutions/core-bot`) | 0.3 |
| Web framework | FastAPI (via Core) | (Core-provided) |
| Testing | pytest + Playwright | pytest 9.x, playwright 1.x |
| Lint | ruff | 0.17.x |
| Mail (IMAP) | Core's read-only IMAP connector | (Core-provided) |
| Mail (SMTP) | Core's SMTP connector | (Core-provided) |
| Secret scan | gitleaks | 8.x |
| Security scan | Semgrep (p/ci rules) | 1.x |
| Dependency audit | pip-audit | 2.x |

## Rules

- **ST-001 (must)**: Pin Core by `X.Y` or `X.Y.Z` in `bot/bot.yaml` (`core:`) and `bot/Dockerfile` (`ARG CORE`). Never use `latest`. (Shared rule BOT-010.)
- **ST-002 (must)**: Bot version lives in `bot/bot.yaml` (`version:`); update it for each release. (Shared rule BOT-016.)
- **ST-003 (must)**: The repo uses Python 3.12; ensure imports and syntax remain compatible.
- **ST-004 (should)**: Use `ruff` for linting and formatting; check passes before merge.
- **ST-005 (should)**: E2E tests pin `CORE_SHA` in `tests/e2e/conftest.py` to match the Core version.
