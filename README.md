# Parity

**Parity** is a centrally-hosted, two-party expense and payment tracking
service — one official hosted instance, aimed at becoming a real public
product. (See [`docs/VISION.md`](docs/VISION.md) for the vision and the
values that guide its decisions.)
The name carries three layered meanings, all relevant to what the app does:

- **Mathematical parity** — evenness, the property of being divisible into two equal parts.
- **Currency parity** — equal monetary value between two units.
- **Parity of treatment** — fairness, equal standing between participants.

The app is built around an immutable ledger and explicit two-party
confirmation: every expense or payment is pending until the counterparty
confirms it, and corrections happen via reversing entries rather than edits
or deletes.

## Repository layout

```
parity/
├── backend/   # Flask REST API (Python 3.12+)
└── android/   # Android (Kotlin + Jetpack Compose) client
```

See [`backend/README.md`](backend/README.md) for backend setup, running
the server, testing, and the example `curl` flow. See
[`android/README.md`](android/README.md) for the Android build, test,
lint, and end-to-end-flow instructions.

## Status

**Project status:** in progress, pre-release. The backend and the
Android app are built and deployed to a private hosted instance. Neither is
released on any store yet; a Google Play closed test is the next step.

**Backend:** Phase 5 complete, plus a substantial post-Phase-5 batch.
On top of the Phase 1/2/3 auth + ledger + balance + hardening work and
the Phase 4 onboarding + pagination + auth-lifecycle pass, every
relationship carries a required three-letter `currency_code` set at
invite time and immutable thereafter (DB-level CHECK plus an extended
immutability trigger). The currency context is per-relationship; there
is no cross-currency math anywhere in the backend. Since then: comments
on entries, expense categories, audit logging, multi-currency per pair,
system administration, account data export + deletion, push
notifications, recurring expenses, password reset via a mailed code,
and attachments on expenses. `docs/STATUS.md` carries the full phase log.

**Android:** Phase 8 complete, plus the "Paper" design-system
overhaul. The client ships a Kotlin + Compose single-activity app, a
Retrofit/OkHttp networking layer with a token-refresh `Authenticator`
and forced-logout cascade, an encrypted token store (Google Tink AEAD
wrapped by an Android Keystore master key), and the full ledger UI: a
dashboard home tab with per-currency net positions, relationship
list/detail with ink-outline avatars, status chips and dated ledger
entries, expense/payment creation with integer-cents split math,
comments, and settings with profile editing and password change.
Every screen is styled in the **Paper** design system — an
ink-on-warm-paper palette with a single forest-green accent and an
amber pending channel, Spectral serif for titles and money figures,
Hanken Grotesk for UI (both bundled offline), pill controls, and a
flat editorial layout — with full light/dark support.

Deferred items across all phases are tracked in
[`ROADMAP.md`](ROADMAP.md).

## How this was built

This project was developed with Claude Code (Anthropic) assisting.
`AGENTS.md` (imported by `CLAUDE.md`) holds the instructions it works from.

## License

Licensed under the [GNU Affero General Public License, version 3](LICENSE)
(AGPL-3.0-only). Earlier revisions of this repository were published under
Apache-2.0; see [`NOTICE`](NOTICE) for the details and third-party notices.
