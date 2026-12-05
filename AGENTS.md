# AGENTS.md

Guidance for coding agents (Claude Code, Gemini, others) in this repo.

## Project

Parity is a **centrally-hosted** two-party expense and payment tracking
service (one official hosted instance holding user accounts and data),
aimed at becoming a real public product.

- `backend/`: Flask REST API (Python 3.12+), SQLAlchemy 2.0, SQLite,
  Flask-Migrate, Flask-Limiter rate limiting. All endpoints under `/api/v1`, Bearer-token auth.
- `android/`: Kotlin + Jetpack Compose client, styled with the in-house
  "Paper" design system.

**Read [`docs/VISION.md`](docs/VISION.md) before any decision touching
deployment, data, or third-party dependencies.** It is the source of
truth. "Self-hosted" is legacy framing (now a possible *future fork*,
not a mainline constraint); some docs still carry it.

Design notes, the endpoint surface and the example curl flow live in
`README.md` and `backend/README.md`. Phase history: `docs/STATUS.md`.
Decisions: `docs/adr/`.

## Commands

Backend, from `backend/`. Needs `SECRET_KEY`: prefix `SECRET_KEY=test`
for local commands; for a real server copy `backend/.env.example` to
`backend/.env` and set a real value.

```bash
pip install -e ".[dev]"     # re-run after the working tree moves
flask db upgrade
flask run
SECRET_KEY=test pytest      # in-memory SQLite, fresh schema per test
ruff check . && ruff format --check .
```

Android, from `android/`: `./gradlew assembleDebug`, `./gradlew test`,
`./gradlew lint`, `./gradlew installDebug`.

**Gate before every commit:** pytest, `ruff check`, and
`ruff format --check` all pass with no warnings (`filterwarnings =
["error"]` makes any warning a failure). Android changes also pass
`./gradlew test` and `./gradlew lint`. New logic comes with unit tests
(backend: in-memory DB; Android: MockWebServer).

## Environment

The maintainer's workstation: tree at `~/Programming/parity/`, remote
`git@github.com:rtk94/parity.git`, system Python 3.13, backend installed
editable. On remote dev boxes and cloud containers:

- Derive the tree path (`git rev-parse --show-toplevel`); don't hardcode it.
- Provision with `scripts/bootstrap-dev.sh` (venv, editable backend,
  JDK 17 + Android SDK; `--verify` runs the full gate). Its system
  packages need root, so run it in the image build or setup script: agent
  sandboxes usually set `no_new_privileges`, which defeats `sudo`.
- Use the venv explicitly: `backend/.venv/bin/pytest`,
  `backend/.venv/bin/ruff`. Nothing is on `PATH` by default.
- `gh` may be absent; use the GitHub MCP tools there.
- Sandboxes can mount config files into the tree as untracked entries.
  `.gitignore` covers the known ones; `.gitmodules` is deliberately not
  ignored (a real one must stay committable), so expect it as noise.
  Stage explicit paths, never `git add -A`.

## Invariants (do not break without asking)

- **Immutable ledger.** Confirmed expenses and payments are never edited
  or deleted. Corrections are reversing entries via `reverses_*_id`;
  reversals of reversals are rejected (`original_is_reversal`). SQLite
  triggers are the DB-level backstop.
- **Two-party confirmation.** Entries start `pending` and don't affect
  the confirmed balance until the counterparty confirms. Pending entries
  appear in the `projected` balance view.
- **Money is integer cents.** Never floats, backend or Android.
- **Timestamps are UTC in the DB** (`DateTime(timezone=True)`), serialized
  with a `Z` suffix via `api/_serializers.iso8601_z`. Never `+00:00`.
- **Currency is fixed per relationship** at invite time.
- **N-party-capable schema, two-party UX.** Shares live in their own
  table; current flows assume exactly two parties.

## Backend architecture

- **Routes are thin**: parse input, call a service, serialize. No
  business logic in routes.
- **Services own validation and mutation** (`backend/app/services/`).
  They raise `ServiceError` subclasses (`BadRequestError`,
  `NotFoundError`, `ConflictError`, `ForbiddenError`, `ValidationError`);
  the `translates_service_errors` decorator maps them to JSON.
- **Fixed error envelope.** Use `app.errors.error_response` or raise a
  `ServiceError`; never `flask.abort()` or a raw `jsonify`. Single
  resources return the object; lists wrap in `{"items": [...]}`; errors
  wrap in `{"error": {"code": "...", "message": "...", "details": {}}}`.
- **Authorization first, then service.** Resolve the row and check the
  caller is a party before touching anything. Non-party access returns
  404 (`not_found`), not 403, to avoid leaking existence.

## Android architecture

- Retrofit 2 + OkHttp 4 + kotlinx.serialization; coroutines + StateFlow;
  type-safe Compose Navigation.
- Manual DI: `ParityApplication` holds the global `ServiceLocator`.
- `TokenAuthenticator` handles transparent 401 recovery and refresh.
- `SecureTokenStore` keeps tokens encrypted (Tink, Android Keystore);
  the server URL lives in Preferences DataStore.
- `ParityNavHost` centralizes routing and session-expiry cascades.
- Tests: JUnit 4, MockWebServer, Turbine.
- Keep `allowBackup="false"` in the manifest; it protects Keystore-backed keys.

## Git

- `main` plus short-lived branches. **Never push to `main`**; always a PR.
- Branch names: `phase-N`, `feature/<slug>`, `fix/<slug>`, `chore/<slug>`.
- Before branching, `git log origin/main..HEAD --oneline` must print nothing.
- Commit title `<topic>: <one-line summary>` (`Phase N: <summary>` for
  phase work); body of 2–4 paragraphs on what and why. PR title matches.
- **No AI attribution** anywhere: no `Co-Authored-By`, no "Generated
  with…", no tool or model footer.
- Full step-by-step recipe: [`docs/git-workflow.md`](docs/git-workflow.md).

## Don't

- Don't commit `.env`, `instance/parity.db`, caches, or anything
  `.gitignore` covers. Check `git status` before staging.
- Don't amend or force-push a branch with an open PR without asking first.
- Don't paste tokens or secrets into commits, PRs or conversation. If one
  appears in conversation, remind the user to rotate it.
- Don't log tokens or passwords.
- Don't bypass service-layer validation for expenses and payments.
- Don't add features, error handling, validation or abstractions beyond
  what the task requires.
