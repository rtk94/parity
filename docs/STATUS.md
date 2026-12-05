# Status

Per-phase history of what has landed. Update this as phases land.
Current work-in-progress state goes in `docs/HANDOFF.md`; decisions go in `docs/adr/`.

## Phase log

- Phase 1 ✓: backend skeleton (auth, health, ORM schema).
- Phase 2 ✓: relationships, expenses, payments, balance.
- Phase 3 ✓: hardening — DB-level immutability triggers, rate
  limiting, login response-timing equalisation.
- Phase 4 ✓: bundled invite + first expense, list-endpoint
  pagination, password change, token expiry (idle + absolute) and
  refresh.
- Phase 5 ✓: per-relationship currency (fixed, immutable
  `currency_code` set at invite time).
- Phase 6 ✓: Android client skeleton + auth (Kotlin + Compose;
  see `android/`).
- Backend, post-Phase 5: bundled invite + first *payment* (the
  payment-flavoured parallel of the Phase 4 first-expense flow);
  reject now cascade-discards pending payments as well as expenses.
- Backend, post-Phase 5 top-shelf batch (commits `f7f49ba`,
  `acf09d5`): free-text **comments** on expenses and payments
  (`app/services/comments.py`, create/list endpoints on both entry
  types, `comment` table — closes #13); expense **categories** (a
  nullable `expense.category` column, validated in the service —
  closes #10); **audit logging** (`app/services/audit.py` +
  `audit_log` table — closes #9); **multi-currency per pair** (the
  Phase 2 symmetric-uniqueness index relaxed to include
  `currency_code`, so a user pair can hold one accepted relationship
  per currency — closes #5); and an `auth_token` cleanup command
  (`flask cleanup-tokens` + `/admin/cleanup-tokens` — closes #8).
- Phase 7 ✓: Android ledger UI on top of the auth skeleton (relationships, expenses, payments, balances).
- Phase 8 ✓: Android UI overhaul — branded Material 3 theme
  (light/dark), dashboard home tab (per-currency net position, invite
  nudges), richer relationship list/detail (avatars, status chips,
  dated ledger rows, confirm dialogs for destructive actions, error
  snackbars), settings with profile editing + password change, and
  bug fixes (stale lists on back-navigation, settings logout not
  revoking/clearing the token, float money math in expense splits,
  one-frame session-expired banner).
- Post-Phase 8, system administration: `user.is_admin` +
  `flask create-admin` (operator-only, prints a generated access key
  once), admin API (`/admin/stats`, `/admin/cleanup-tokens`,
  `/admin/reset-ledger` with confirmation phrase), `flask
  reset-ledger --yes-i-mean-it` CLI, an admin panel in the Android
  Settings screen (visible only to the admin account), and a
  migration repairing the two relationship immutability triggers
  silently dropped by the Phase 5 table recreate (plus a regression
  test that runs the real migration chain).
- Post-Phase 8, "Paper" design system: a full Android restyle
  replacing the Phase 8 Material 3 teal theme. Ink-on-warm-paper
  palette with a single forest-green accent, an amber channel reserved
  for pending (needs-a-party) state, and red for you-owe/destructive;
  Spectral serif for titles + money figures, Hanken Grotesk for UI
  (both bundled offline under `res/font/`, no Google Play Services
  fetch); pill-shaped controls and a flat, editorial layout (all-caps
  section labels, hairline dividers, no card elevation). Every screen
  was rebuilt in Paper (home, relationship ledger/detail, add-expense,
  log-payment, people list + pull-to-refresh, login/register,
  settings), plus a Compose-drawn `ParityLogo` mark and
  transparent-fill ink-outline initials avatars. Follow-up fixes:
  mapped the remaining Material 3 tonal-container roles to Paper tones
  (the FAB, currency chips, nav bar, and snackbars were falling back
  to baseline lavender) and stopped the Settings profile placeholder
  flashing before load.
- Post-Phase 8, account data export + deletion (backend): a
  GDPR-style `GET /me/export` (machine-readable JSON dump of the
  caller's user record, relationships, expenses, payments, and
  authored comments) and password-confirmed `DELETE /me`. Deletion is
  **anonymization, not hard delete** — the owner's ledger rows are part
  of the counterparty's financial record, so the row is retained but
  renamed to "Deleted user"/`deleted_user_<id>`, its password hash
  replaced with a random value, `is_admin` cleared, `deleted_at` set,
  and all tokens revoked; login and `login_required` reject deleted
  accounts (login keeps the constant-time dummy-verify), and the freed
  username is reusable. Adds a nullable `user.deleted_at` column
  (native SQLite `ADD COLUMN` migration) and `User.is_deleted`. The
  Android Settings screen exposes both (a "Download my data" export and
  a password-confirmed account deletion).
- Post-Phase 8, push notifications (FCM — see
  `docs/adr/0001-push-notification-transport.md`): a `device_token`
  model with `/auth/devices` register/unregister endpoints; a
  best-effort, transport-agnostic sender that pushes on the two
  core-loop events (a new pending entry → the counterparty; a
  confirmation → the creator) for expenses and payments, gated on
  `FCM_CREDENTIALS_FILE` (a no-op sender when unset); and an Android FCM
  client — `firebase-messaging`, a per-build-type environment split
  (release→production, debug→staging, each pairing `BASE_URL` with its
  own `google-services.json`), `POST_NOTIFICATIONS` handling, token
  register-on-login / unregister-on-logout, and notification-tap
  deep-linking. Real `google-services.json` files are gitignored (a
  committed placeholder keeps CI/fresh-clone builds working). Go-live
  steps are in `docs/DEPLOYMENT.md`.
- Post-Phase 8, push-notification catalogue extension (backend):
  broadened the sender beyond the two core-loop events to cover the
  remaining two-party ledger dispatches — a discard → the other party
  (whose pending entry is gone), a reversal → the counterparty who must
  confirm the new reversing entry, and a relationship invite → the
  invited user. New `notify_*` functions in
  `app/services/notifications.py` wired into the expense/payment
  `discard`/`reverse` services and `relationships.invite_by_username`
  (both commit branches); the bundled invite + first-entry flow fires
  only the invite (the entry isn't actionable until the relationship is
  accepted). Data payloads follow the existing `<kind>_<state>` deep-link
  shape (`expense_discarded`, `payment_reversed`, `relationship_invite`,
  …).
- Post-Phase 8, recurring expenses (backend, closes #11): a
  `recurring_expense` template table (+ `recurring_expense_share` child,
  mirroring expense/expense_share) holding a payer, total, description,
  optional category, shares, a `daily`/`weekly`/`monthly` `interval`,
  and a `next_run_on` date. Templates are mutable config, not ledger
  rows: a `/api/v1/recurring` CRUD blueprint (create/list/get/PATCH
  pause-resume-reschedule-edit/DELETE) manages them, and
  `app/services/recurring.py::run_due` materialises a pending expense
  (via the shared `expenses._stage_expense_against`) for every active
  template on an accepted relationship that has come due. Generation
  fires **at most one entry per template per run** (advancing
  `next_run_on` by one interval), so a daily `flask run-recurring` cron
  is idempotent within a day and a dormant template catches up one
  period per run instead of flooding the ledger; monthly advances clamp
  to the last valid day of short months. Generated entries flow through
  the normal two-party confirmation and fire the usual new-expense push.
- Post-Phase 8, password reset (backend, closes #7 — see
  `docs/adr/0002-password-reset-transport.md`): accounts gained an
  optional, unique `user.email` (settable at registration and
  `PATCH /me`, in `to_private_dict` + the data export but **never**
  `to_public_dict`, cleared on account deletion); a transport-agnostic,
  config-gated email sender (`app/services/email_sender.py` — a no-op
  `NullEmailSender` until `MAIL_SERVER` is set, an stdlib
  `SmtpEmailSender` otherwise, mirroring the FCM `push_sender`); a
  hashed, single-use, short-lived `password_reset_token` (only the
  SHA-256 of the raw token is stored, like `auth_token`); and two
  endpoints — `POST /auth/password-reset/request` (enumeration-resistant,
  always `204`; mints a token and best-effort emails it) and `/confirm`
  (validates the token, sets the new password, and revokes **every**
  session). Email transport stays off (safe no-op) until SMTP is
  configured, rollable-out staging-first like push. The Android
  forgot-password UI is a planned follow-up.
- Post-Phase 8, attachments on expenses (backend, closes #12 — see
  `docs/adr/0003-attachment-storage.md`): receipt photos / PDFs attached
  to an expense. File bytes live in **S3-compatible object storage** via
  a config-gated, provider-agnostic transport
  (`app/services/object_store.py` — an `S3ObjectStore` when
  `ATTACHMENT_S3_BUCKET` is set, working with S3/R2/OCI via
  `ATTACHMENT_S3_ENDPOINT_URL`; a `LocalObjectStore` filesystem fallback
  for dev/test, mirroring the push/email sender seams). Only metadata
  lives in the DB (`attachment` table: filename, content-type, size,
  sha256 checksum, opaque storage key, uploader). `app/api/attachments.py`
  exposes upload (`multipart/form-data`, party-only), list, download
  (streamed bytes), and uploader-only delete; a content-type allowlist
  (jpeg/png/webp/heic/pdf) and `ATTACHMENT_MAX_BYTES` (default 10 MB)
  gate uploads. Attachment metadata is included in the account export.
  The Android UI is a planned follow-up.
- Post-Phase 8, password reset made real (backend — amends ADR-0002):
  the first internal-testing release shipped a reset path that could not
  work — `MAIL_SERVER` was never configured (so every request returned
  its enumeration-resistant `204` while `NullEmailSender` dropped the
  mail), email was optional (so most accounts had no address), and the
  credential was a 43-char token the UI asked users to hand-type as a
  "code". Fixed on three fronts: **email is now required** (mandatory at
  registration, no longer clearable via `PATCH /me`; the column stays
  nullable because deletion anonymizes it, so enforcement is
  service-layer); the credential is an **8-digit code whose digest is
  scoped to its owner** (`sha256("<user_id>:<code>")`, so a short code
  cannot be guessed across accounts) with a **per-code attempt budget**
  (`PASSWORD_RESET_MAX_ATTEMPTS`, default 5) and a 15-minute lifetime;
  and registration sends a **welcome email** naming the recovery address
  as a live delivery check. `POST /auth/password-reset/confirm` now takes
  `{email, code, new_password}` — a breaking change for the shipped
  build. `PASSWORD_RESET_URL_BASE` removed (no web client to land on).
  Deployment uses **Resend** SMTP; `docs/DEPLOYMENT.md` carries the DNS
  and verification runbook.
- Phase 9+ (planned): remaining roadmap items (offline, etc.).
