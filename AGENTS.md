# Car Maintenance Tracker Guide

## Project Layout

### Directory Structure
* `src/` Rust Axum backend (`car_maintenance_tracker` binary): JSON API + serves `public/`
* `src/main.rs` entrypoint: tracing init, env config, service wiring, background tasks, router and middleware assembly
* `src/domain.rs` domain models (`User`/`UserRole` admin|readonly, `Event`, session/audit types) and repository/service traits (`EventRepository`, `UserRepository`, `SessionRepository`, `AuditRepository`, `IdGenerator`, `IpExtractor`)
* `src/error.rs` `AppError` (plain enum with manual `Display`) and `Result<T>`; `IntoResponse` maps variants to status + `{"error": msg}`
* `src/features/` one feature module per area:
  * `auth/` (`service.rs`, `handlers.rs`, `commands.rs`, `queries.rs`) — register_admin setup gate, login, sessions, lockout, audit, settings
  * `events/` (same file split) — event CRUD, yearly recurrence rules, admin-only writes
  * `email.rs` — SMTP client, upcoming-event notification job, test email support
  * `health/` — setup status check
* `src/infra/` stateful adapters: `event_repository.rs`, `user_repository.rs`, `session_repository.rs`, `audit_repository.rs` (single-file JSON persistence), `backup.rs` (daily snapshots), `id_generator.rs` (epoch-millis + atomic counter), `ip_extractor.rs` (proxy-aware from `X-Forwarded-For`/`X-Real-IP`)
* `public/` vanilla JS SPA served statically: `index.html`, `app.js` (calendar + timeline + settings, ~2000 lines), `styles.css` + `styles.desktop.css` + `styles.mobile.css`, `device-detect.js`, `locales/` (`en-US`, `bg`, `ja-JP`, `th-TH`, `pirate`), `images/`, `favicon.ico`
* `data/` runtime state (`users.json`, `events.json`, `sessions.json`, `audit.json`, `backup/`) — production copies live in the deployment volume; never commit real user data to this directory
* `Cargo.toml` single crate, no workspace; no frontend build step
* No `src/lib.rs` — the binary wires `mod domain; mod error; mod features; mod infra;` directly

### Key Components
* **API surface**: routes are declared directly in `src/main.rs`, grouped per feature (`/api/setup`, `/api/login`, `/api/logout`, `/api/current_user`, `/api/active_users`, `/api/users`, `/api/settings`, `/api/change_password`, `/api/events` + `/api/events/{id}`, `/api/email/test`). There is no auth middleware — each handler authenticates itself from the session cookie; `/api/email/test` re-checks the cookie and admin role inline. Unknown paths fall back to static `public/` serving with `index.html` as SPA fallback (the backend has no JSON 404 for unknown `/api` paths — add handlers through the feature modules, not inline in `main.rs`).
* **Auth**: `AuthService` keeps active sessions in a `tokio::sync::Mutex<HashMap>` and persists them to `data/sessions.json` (30-day expiry, pruned every 5 minutes by a background task). Cookies are `HttpOnly; SameSite=Strict` with `Secure` added when `COOKIE_SECURE=true` (TLS deployments via reverse proxy); every authenticated response refreshes the cookie. Passwords are bcrypt-hashed; setup (`/api/setup`) only while no user exists (otherwise `Conflict`); login is rate-limited with a `governor` direct limiter (5/min) and failed-attempt lockout is tracked and persisted. Security-relevant actions are written to the audit log (`data/audit.json`).
* **Events**: one JSON file rewritten atomically per change (temp file + rename behind a per-file `Mutex`); whole-file load/save via the repository trait, no partial updates. IDs come from `TimestampIdGenerator` (`<millis>-<counter>`). Date bounds 1900–2100 are enforced in the handlers. Writes are admin-only; readonly users GET only.
* **Yearly recurrence model**: a series has one base row (`repeat: "yearly"`, `origin_id: null`) plus optional per-year override rows (`origin_id` set, `created_year`, empty `title`/`repeat`) pinned to each year. The frontend generates occurrences in memory (`getEventOccurrences`); overrides are materialized when the user edits or completes a year (`toggleEventDone` / edit path, and by the email job — see below). Moving a yearly override's date splits the recurrence (`service.rs`): the parent gets `end_date` in the prior year and a new base series starts at the moved date. `done` marks completion (a row with `done` never emails); `email_sent` is the one-shot notification marker.
* **Email**: `EmailService` runs at startup and every 6 hours from `main.rs`. It reads admin user settings (`notification_threshold_onetime`/`notification_threshold_yearly`, default 7 days, clamped ≥ 1; `notification_recipients` comma-separated) and sends an HTML table of pending events (`reminder: 0 ≤ days_until ≤ threshold`, not `done`, not `email_sent`). Before filtering it materializes due yearly occurrences as override rows (`materialize_due_yearly_occurrences`), mirroring the frontend's generation semantics — lazy (only on entering the window), Feb 29 → Mar 1 rollover like JS `Date`, `end_date` year cap, (parent, year) uniqueness — so recurring series notify once per year while `done` still wins. All rows are marked `email_sent` and persisted only after a successful SMTP send; nothing is written on failure, so the next tick retries. SMTP uses lettre STARTTLS relay configured from env; emailing is disabled when `SMTP_SENDER` is empty or `sender@example.com`, or `SMTP_HOST` is unset.
* **Backups**: `BackupManager` snapshots `data/events.json` to `data/backup/events_YYYY-MM-DD.json` at startup, then checks hourly for the day's first snapshot.

## Rust Rules

* Avoid `unwrap()` / `expect()` in code paths that can actually fail.
* Exceptions used in this codebase:

  * tests;
  * infallible constants and startup-only constants: date bounds in handlers (`NaiveDate::from_ymd_opt(1900, 1, 1)`), the login limiter's `Quota`, reading `public/index.html` / binding the listener in `main.rs`;
  * env/default fallbacks written as `unwrap_or_default()` / `unwrap_or_else(...)`;
* Otherwise prefer the `error::Result<T>` alias + `?` or explicit handling. `AppError` messages are user-visible JSON error bodies — word them accordingly.
* Do not ignore errors silently. Log with `tracing::warn!`/`error!` when a failure can't be propagated back to the caller; `let _ = ...` only for best-effort cleanup.
* Avoid unnecessary `.clone()`. Prefer borrows; clone at state boundaries (handler-owned inputs, per-`Arc` service payload flows).
* Do not add dependencies unless needed. The web stack (axum 0.8 / tokio / tower-http), bcrypt/uuid (auth), governor (rate limit), lettre (SMTP), chrono and html-escape are the anchors; check the existing graph before reaching for a new crate.
* Keep code simple and idiomatic.

### Logging

* Backend logging is `tracing` with `EnvFilter` (reads `RUST_LOG`, defaults to `info`) writing to stdout: what appears in container logs is exactly what the level allows.
* Request-flow and per-item logs (one per event load/save, per occurrence materialized, per session pruned) use `debug!` — see the repositories. Never raise routine high-frequency events to `info` or `warn` — at the default level they flood a container's stdout every 6-hour/5-minute tick.
* `info!` is for startup, lifecycle and notification outcomes (a sent notification batch is a real operational event — `info!` is right); `warn!`/`error!` are for faults worth seeing in a user's log (SMTP failures, unparseable data files, failed logins/lockouts).
* Never log secrets: passwords, password hashes, session ids, cookie values, SMTP credentials, or recipient addresses' content. Username/IP/login-attempt data is intentionally recorded — through the audit repository, not log lines.

## Tokio Rules

* Assume a Tokio runtime already exists: exactly one, the `#[tokio::main]` multi-thread runtime in `src/main.rs`.
* Never create nested runtimes, or a second runtime for background helpers — spawn on the shared one (see the three `tokio::spawn` background tasks: session pruning, daily backup, notifications).
* Never call `Runtime::block_on()` inside Tokio / async code.
* Do not hide runtime creation inside helpers or libraries. Handlers and services take the existing runtime for granted; nothing builds its own.
* Do not hold locks across `.await`. `tokio::sync::Mutex` here (session store, repository file locks, `write_lock`): take the guard, use it, drop it before any file/network call — collect what you need first, then release the guard (see `persist_sessions` and the repositories).
* Prefer `.await`, `tokio::spawn`, `tokio::fs`; repository file IO is all `tokio::fs` — keep new file IO on it.
* Do not use `std::thread::sleep()` in async code — background tasks use `tokio::time::sleep`.
* Blocking work: bcrypt hashing/verify runs inline in async handlers and stays acceptable only because it is short; new heavyweight work (large scans, bulk hashing, big file IO) belongs in `spawn_blocking` or a dedicated thread.

## Vanilla JS Frontend

* The frontend has no build step: `public/index.html` + plain ES in `public/app.js`, no bundler, no node tooling. Keep it that way — `node_modules` in `.gitignore` is a legacy leftover.
* All server calls are same-origin `fetch` calls carrying the session cookie; error responses are `{"error": msg}` — surface the message, and treat 401/403 as "re-authenticate" (open the login view).
* Internationalization is gettext-style: user locale lives in user settings `locale` (default `en-US`); `locales/<locale>.json` maps keys to translations. Any new UI string must be added to **all** locale files, including `pirate` (it is a real, selectable locale).
* The single source of truth for events is the `state` object loaded once via `/api/events`; render functions rebuild calendar/timeline from it. Do not invent module-level mutable globals in components/functions.
* Yearly occurrences are virtual: `getEventOccurrences` derives per-year instances (`isGenerated`, `parentId`) from base rows and looks up persisted overrides via `getYearlyOverride(parentId, year)` (keyed by `origin_id` + the occurrence's year). Toggling done on a generated instance persists an override (`toggleEventDone`) with the same shape the backend's email job materializes — keep the two in sync (empty `title`/`repeat`, copied `cost`/`notes`).
* `done` state drives completion styling (timeline strip, calendar classes) and excludes events from notifications — completing an event must be possible on both past and future occurrences.
* Escape any content-derived string before it lands in an `innerHTML` template (`escapeHtml`), including titles, notes and locale interpolations.
* `device-detect.js` picks desktop vs mobile styles; don't fork rendering paths per device, only styles.
* The backend injects `window.APP_NAME_OVERRIDE` into `index.html` for custom titles — treat it as optional and fall back to the default.

## Editing Hygiene

* Change only what is required.
* Prefer the smallest valid diff.
* Do not refactor unrelated code.
* Do not make formatting-only changes.
* Keep naming/style consistent with nearby code.

### Comments

* Avoid comments unless they explain a non-obvious reason, constraint, or workaround.
* This codebase's comments document *why* (why writes go through a temp file + rename, why the email job materializes yearly occurrences before filtering, why `done` events are excluded from notifications, why recipients come only from admin users). Never restate what the code does; prefer clearer code instead.
* If the code is self-explanatory, add no comment.

### Imports

* Match the file's existing import shape and order: `std` first (flat or braced, whichever the file uses), then external crates, then `use crate::` items.
* Group what belongs together while staying within the file's style; do not restyle existing import blocks.
* A `#[cfg(...)]` import must stand on its own — an attribute binds to one item.

### Be minimally invasive

* Prefer purely additive changes: new functions/variants around existing code instead of restructuring it.
* Do not extract or reshape existing code just to enable new code. Accept a little duplication over a restructure.
* Put new logic in the module that owns the concern; `src/main.rs` stays thin — wiring and routing only (existing route handlers there are closures escalating clones of feature-handler `Arc`s; follow that pattern instead of inventing new state-holder types).
* Before changing a widely used signature (`AppError`, `domain.rs` models, repository traits, `EmailService`/`AuthService` constructors), check whether the need is specific to one path. If it is, keep the change there unless impossible.
* If an unrelated caller needs placeholder arguments solely to satisfy a changed signature, the diff is too broad: stop and redesign.
* Do not fix unrelated pre-existing issues in the same change unless they directly block it.

### Mandatory regression-surface check

Before considering any implementation complete, perform a minimization pass over the final diff.

* Inspect every modified existing file and path. Each must be strictly necessary for the requested change; revert cleanup-only or consistency-only changes.
* Keep new implementation logic in new or feature-specific modules; changes to `main.rs` should be thin hooks (a route, a service wiring line), not rewrites.
* Before finalizing, explicitly report the regression surface: which existing runtime paths changed behavior and why each change is unavoidable.

## Configuration and Deployment

* Env vars (documented in `.env.example`, consumed via `env_file` in `docker-compose.yml`): `UID`/`GID` (container user mapped to the host data-dir owner), `APP_NAME` (browser title override, blank = default), and the SMTP group `SMTP_SENDER`/`SMTP_HOST`/`SMTP_PORT`/`SMTP_USERNAME`/`SMTP_PASSWORD` (STARTTLS relay; Gmail app passwords, no spaces/quotes). Runtime-only vars not in files: `RUST_LOG` (default `info`), `PORT` (default 3000), `COOKIE_SECURE=true` for HTTPS deployments behind a proxy.
* Adding an env var means touching, and keeping consistent: the reading code (a small parse helper if parsing is non-trivial), `.env.example`, `docker-compose.yml`'s environment mapping, and the README configuration section.
* Deployment shape: multi-stage Docker build (rust alpine builder → alpine runtime), non-root `app` user, port 3000, host `./data` mounted over `/app/data` so persistence survives rebuilds (the image's copied `data/` is only a bootstrap). `docker-compose.yml` is committed and contains no secrets itself — it references `env_file: .env`.
* `.env` and `target/` are local artifacts; never commit them (they are gitignored). Same for any real user data under `data/` — it holds password hashes, sessions and audit entries.
* The app binds `0.0.0.0` and does not terminate TLS; put it behind a reverse proxy for HTTPS and set `COOKIE_SECURE=true` there.

## Tests

* `cargo test` from the repo root runs the suite (single crate, no workspace).
* Tests live beside the code in a `#[cfg(test)] mod tests`. Behavioral coverage so far: id generation uniqueness, daily backup naming, proxy IP extraction precedence, and the email service's yearly-occurrence materialization (including a fixture reproducing the production dataset from the 2026-11-10 notification bug) plus the JS-mirrored Feb-29 rollover and threshold-window rules.
* Assert observable behavior of pure helpers (date-window math, materialization, parse functions, limits). Do not test private state or every corner raised in a review.
* Tests must not depend on ambient process env or on `data/` contents; pass values through helper parameters and build domain structs inline. SMTP-dependent paths are tested as pure functions, not against a live server.
* No test harnesses, runners, or new dev-dependencies; the suite is plain unit tests by design.

## Build and Run

* Requirements: Rust (see builder image, 1.94 alpine) — no other toolchain, no Trunk, no node.
* Dev loop: `cargo run` from the repo root (uses repo `data/`, port 3000; set `RUST_LOG=debug` for request/item logs and `SMTP_*` pointing at a test account if you need real sends).
* Release build: `cargo build --release` (keep `Cargo.lock` accurate; the Dockerfile builds without `--locked`, so update the lockfile deliberately when dependencies change).
* Docker: `docker compose up -d --build` — rebuilds both stages and serves immediately; the startup notification pass emails due notifications right after a restart.
