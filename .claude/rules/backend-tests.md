---
paths:
  - "backend/tests/**"
  - "backend/pyproject.toml"
---

# Backend testing conventions

- Run with `SECRET_KEY=test pytest` from `backend/`. Tests use an
  in-memory SQLite DB and a fresh schema per test.
- `pyproject.toml` sets `filterwarnings = ["error"]`, so any warning
  fails the suite. The `conftest.py` `app` fixture calls
  `db.engine.dispose()` in teardown to close pooled sqlite connections
  — required on Python 3.13 to avoid `ResourceWarning` exit-time noise.
- **Factories drive the HTTP API, not the ORM.** Add helpers to
  `tests/factories.py` (`make_user`, `make_logged_in_user`,
  `make_relationship`, `make_expense`, `make_payment`). They double as
  smoke tests for the routes they touch.
- Cover the happy path, every error code, and authorization (non-party
  returns 404, self-confirm returns 403, etc.). Existing test files in
  `backend/tests/` show the pattern.
- All three must pass before commit:

  ```bash
  cd backend
  SECRET_KEY=test pytest
  ruff check .
  ruff format --check .
  ```
