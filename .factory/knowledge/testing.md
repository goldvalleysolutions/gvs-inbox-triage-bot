# Testing

Derived from `tests/unit/`, `tests/e2e/`, and `scripts/verify-local.sh`.

## Unit tests

- **TS-001 (must)**: Unit tests live under `tests/unit/`. They test business logic without network or browser.
- **TS-002 (must)**: Unit tests run with `python -m pytest tests/unit -q -p no:cacheprovider --ignore=tests/e2e`.
- **TS-003 (should)**: Parametrize classification cases to cover all categories and urgencies. See `test_inbox_triage_rules.py`.
- **TS-004 (must)**: Unit tests must import Core; set `GVS_CORE_DIR` or let the e2e fixture clone it.

## Playwright e2e

- **TS-005 (must)**: E2E tests live under `tests/e2e/`. They run against a live bot process with the stub LLM. (Shared rule E2E-002.)
- **TS-006 (must)**: E2E tests run on both desktop (1280×800) and mobile (390×844) viewports via the `page` fixture.
- **TS-007 (must)**: Every e2e failure saves a screenshot and a Playwright trace to `tests/e2e/artifacts/`. (Shared rule E2E-004.)
- **TS-008 (must)**: E2E tests run with `python -m pytest tests/e2e -q -p no:cacheprovider -rs`. This is the `commands.e2e` gate command.
- **TS-009 (must)**: The suite pins `CORE_SHA` in `conftest.py`. Point `GVS_CORE_DIR` at a matching checkout, or let the fixture clone into `.e2e/core`.

## Test fixtures

- **TS-010 (must)**: Use `FakeIMAP` and `FakeSMTP` from `scripts/` for mail testing. They record flags and messages without real network.
- **TS-011 (should)**: The `fresh_bot` fixture is for setup and walkthrough tests; `ready_bot` is for chat/page tests with setup already done.
- **TS-012 (must)**: Each bot fixture uses a throwaway GVS root key and a temp `/data` directory. Never use production keys in tests.

## Verify-local

- **TS-013 (must)**: `scripts/verify-local.sh` runs all checks and prints the Local verification block for PRs. (Shared rule CI-minutes.)
- **TS-014 (should)**: Support `--allow-missing` for local runs where optional tools are absent, but missing security scanners count as FAIL for merge.
- **TS-015 (must)**: `VERIFY_SKIP` can skip checks except gitleaks and semgrep. Document any skip in the PR.
