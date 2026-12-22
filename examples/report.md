> Non-interactive run: nobody was asked (access: no-login, depth: readme); the GitHub CLI was not available (gh auth status not permitted), so your own repos were not searched.

# Buildmap report: Neighbourhood tool-lending web app

## Summary
Almost every piece of this project maps onto an existing, permissively-licensed library in your own stack (Python/FastAPI, Vue 3, PostgreSQL). All seven needs have a Use-as-is recommendation: authentication, file storage, calendar, QR-label PDFs, SMTP mail, job scheduling and nightly Postgres backup are all solved by maintained components. What remains to write yourself is the application glue (the catalogue and reservation domain model, the UI, and the overdue-detection query), not the hard infrastructure. Neither whole-project match is a drop-in: both are different stacks and neither does QR labels or backups, so they are references, not a base to fork. The hand-off reports nothing found in `ALREADY HAVE`, and says your own GitHub repos were not searched (gh CLI not permitted), so nothing you already own is counted here.

| Need | Verdict | Best repo |
|---|---|---|
| 1. Member accounts with login and authentication | Use as-is | [fastapi-users/fastapi-users](https://github.com/fastapi-users/fastapi-users) |
| 2. Item catalogue with photo upload and storage | Use as-is | [smithyhq/fastapi-storages](https://github.com/smithyhq/fastapi-storages) |
| 3. Reservations shown on a calendar (frontend) | Use as-is | [schedule-x/schedule-x](https://github.com/schedule-x/schedule-x) |
| 4. Printable QR-code labels for items | Use as-is | [Edinburgh-Genome-Foundry/blabel](https://github.com/Edinburgh-Genome-Foundry/blabel) |
| 5. Overdue reminders sent by email | Use as-is | [sabuhish/fastapi-mail](https://github.com/sabuhish/fastapi-mail) |
| 6. Scheduled background jobs (reminders, backups) | Use as-is | [agronholm/apscheduler](https://github.com/agronholm/apscheduler) |
| 7. Nightly PostgreSQL database backup | Use as-is | [prodrigestivill/docker-postgres-backup-local](https://github.com/prodrigestivill/docker-postgres-backup-local) |
| Overdue-item detection query | Build: just write it | none |

## Whole-project matches

- [leihs/leihs](https://github.com/leihs/leihs) — Equipment booking, inventory and procurement/lending system. On reading the README it covers member accounts/login, an item catalogue and reservations/bookings, but covers less than the full project: it does not mention QR-code labels, overdue email reminders or database backup, and the README does not state a Python/Vue stack (so it is not a reusable base for your stack). License GPL-3.0 (check before commercial use). Last push 2026-12-22.
- [rubyforgood/babywearing](https://github.com/rubyforgood/babywearing) — A lending-library app for babywearing communities. On reading the README it covers most of the lending domain: member accounts/login, an inventory catalogue with photos, reservations with checkout/check-in and due dates, and due-date email reminders. It does not cover QR-code labels or database backup, and it is Ruby on Rails 5.2 with PostgreSQL 11 — not Python/Vue. License MIT. Last push 2020-09-07 (long dormant). Useful as a domain reference, not as a base for this stack.

Neither match covers the whole project, so there is no single repo to fork.

## Reuse

**Need 1: Member accounts with login and authentication**

- [fastapi-users/fastapi-users](https://github.com/fastapi-users/fastapi-users) — Ready-to-use user management for FastAPI: registration, login, password reset, and pluggable auth backends including a JWT strategy, with dependency callables that inject the current user into routes. Install with pip and mount its routers; works with SQLAlchemy models, which fits your PostgreSQL backend. The README states it is now in maintenance mode (security and dependency updates only, no new features), which is acceptable for a stable auth layer. Known tool, not returned by the search. License MIT. Last push 2026-11-18. "Ready-to-use and customizable users management for FastAPI" **Maintenance:** latest release v15.0.5 on 2026-03-27; real commits since 2025-12-22, the newest a PyJWT security fix on 2026-03-27 (later commits in 2026 were dependabot updates).

**Need 2: Item catalogue with photo upload and storage**

- [smithyhq/fastapi-storages](https://github.com/smithyhq/fastapi-storages) — Backend storage layer and ORM extensions for FastAPI: a `FileType`/`ImageType` column for SQLAlchemy/SQLModel models plus `FileSystemStorage` and `S3Storage` backends, wired directly to FastAPI's `UploadFile`. This covers the photo upload-and-store part of the catalogue so you only build the catalogue model and endpoints; switching from local disk to S3 later is a config change. Known tool, not returned by the search. License MIT. Last push 2026-05-28. "A collection of backend storages and ORM extensions to simplify file management in FastAPI" **Maintenance:** latest release 0.5.0 on 2026-05-18; real commits since 2025-12-22, the newest on 2026-05-18 adding S3 encryption and `upload_to` support.

**Need 3: Reservations shown on a calendar (frontend)**

- [schedule-x/schedule-x](https://github.com/schedule-x/schedule-x) — A modern JavaScript event calendar with a first-class Vue 3 component, month/week/day views, i18n and custom event rendering; a good fit for displaying reservations as events. Install `@schedule-x/calendar` plus the Vue adapter from npm. License MIT. Last push 2026-12-21. "Schedule-X is an event calendar focused on covering the needs of modern web apps" **Maintenance:** latest release v4.9.2 on 2026-11-25; real commits since 2025-12-22, the newest a calendar fix on 2026-11-25.
- [fullcalendar/fullcalendar-vue](https://github.com/fullcalendar/fullcalendar-vue) — The official Vue 3 component for FullCalendar, with named-slot event templating and a large plugin ecosystem (resource/timeline views suit per-item availability). Note the README points to v7 as the current line with different install requirements. License MIT. Last push 2026-10-15. Code not inspected. "The official Vue 3 component for FullCalendar"
- [nathanreyes/v-calendar](https://github.com/nathanreyes/v-calendar) — An elegant Vue calendar/datepicker with date-range selection, highlights and multi-pane display; good for picking reservation dates but it is a datepicker, not an event/booking calendar, so it does not manage event blocks. License MIT. Last push 2024-08-07. No push since 2024-08-07, over 24 months (self-contained): check that it is still maintained. Code not inspected. "An elegant calendar and datepicker plugin for Vuejs."

**Need 4: Printable QR-code labels for items**

- [Edinburgh-Genome-Foundry/blabel](https://github.com/Edinburgh-Genome-Foundry/blabel) — Generates print-ready PDF label sheets from HTML/Jinja templates and CSS, with built-in QR-code, barcode and datamatrix support and multiple items per page; exactly the QR-label-for-items job. Install with pip; depends on WeasyPrint (needs Pango on macOS/Linux), which is the main setup caveat. License MIT. Last push 2025-04-09. "Builtin support for various barcodes, QR-codes, datamatrix, and more." **Maintenance:** latest release v0.1.7 on 2025-04-09; no real commits since 2025-12-22 — the newest commit is 2025-04-09 (a version bump and test fixes), before the 12-month window, so treat it as stable-but-quiet rather than actively developed.

**Need 5: Overdue reminders sent by email**

- [sabuhish/fastapi-mail](https://github.com/sabuhish/fastapi-mail) — Async SMTP mail for FastAPI with HTML templates and attachments, configured through a `ConnectionConfig` and sent with `FastMail`. Fits sending formatted overdue reminders once your scheduler finds the overdue items; the README notes no built-in bulk/rate-limiting, which matters only at large volume. Known tool, not returned by the search. License MIT. Last push 2026-12-17. "Simple lightweight mail system for FastAPI — send emails, attachments, and HTML templates." **Maintenance:** latest release v1.6.9 on 2026-12-17; real commits since 2025-12-22, the newest a template-mutation fix on 2026-08-22 (the December activity was library/dependency updates).

**Need 6: Scheduled background jobs (reminders, backups)**

- [agronholm/apscheduler](https://github.com/agronholm/apscheduler) — The standard Python task scheduler: cron-style, interval and one-off triggers with persistent job stores (including PostgreSQL), usable inside an asyncio FastAPI process to fire the nightly reminder and backup jobs. Note the README warns the v4 line is pre-release; the stable v3 series is the production choice. License MIT. Last push 2026-12-21. "Advanced Python Scheduler (APScheduler) is a task scheduler and task queue system for Python." **Maintenance:** latest release 3.11.4 on 2026-12-21; real commits since 2025-12-22, several on 2026-12-20 (scheduling fixes and docs).

**Need 7: Nightly PostgreSQL database backup**

- [prodrigestivill/docker-postgres-backup-local](https://github.com/prodrigestivill/docker-postgres-backup-local) — A Docker image that runs scheduled, rotating `pg_dump` backups to a local volume with daily/weekly/monthly retention, configured entirely through environment variables; drops straight into a docker-compose stack for a self-hosted app. Caveat: the `/backups` volume must be POSIX (no SMB/CIFS/exFAT). License MIT. Last push 2026-12-04. "Backup PostgresSQL to the local filesystem with periodic rotating backups, based on schickling/postgres-backup-s3." **Maintenance:** no GitHub releases published (versioned via Docker tags); real commits since 2025-12-22, the newest on 2026-12-04 adding PostgreSQL 19 support.
- [databasus/databasus](https://github.com/databasus/databasus) — Self-hosted Postgres backup tool with a web UI, cron scheduling, multiple storage backends (S3/Azure/FTP), retention (GFS), encryption and point-in-time recovery; more capable than a plain dump, at the cost of running an extra service. License Apache-2.0. Last push 2026-12-22. Code not inspected. "continuously captures the database write stream, enabling Point-in-time recovery (PITR)"
- [pgbackrest/pgbackrest](https://github.com/pgbackrest/pgbackrest) — Full/differential/incremental Postgres backup and restore with parallelism, checksums and cloud targets; the heavyweight option, with no built-in scheduler of its own (you drive it from cron/APScheduler). README states it is MIT (the search showed NOASSERTION; the README resolves it). License MIT (stated in README). Last push 2026-12-21. Code not inspected. "pgBackRest is completely free and open source under the MIT license."

## Adapt
None.

## Left to build

**Overdue-item detection query (JUST WRITE IT)** — A single SQL/ORM query selecting reservations whose due date is past and not yet returned. A few lines against your own schema; no dependency is warranted.

## Not checked

- Access mode: no-login. Depth: readme.
- READMEs read: leihs/leihs, rubyforgood/babywearing, schedule-x/schedule-x, fullcalendar/fullcalendar-vue, nathanreyes/v-calendar, fastapi-users/fastapi-users, smithyhq/fastapi-storages, sabuhish/fastapi-mail, agronholm/apscheduler, Edinburgh-Genome-Foundry/blabel, prodrigestivill/docker-postgres-backup-local, databasus/databasus, pgbackrest/pgbackrest.
- Need 7 fresh search (`postgresql automated backup docker pushed:>2025-12-22`) returned HTTP 403 and was not retried; skipped because a fitting repo pushed after 2025-12-22 (databasus/databasus, pushed 2026-12-22) was already among the candidates.
- During the run GitHub's search API returned several 403 (rate-limit) responses; all affected queries were retried successfully, except the skipped Need 7 fresh search above.
- Own GitHub repos: per the hand-off they were not searched (gh CLI not permitted), so anything you may already have built for these needs is unknown.
- No other search failed or was skipped: all three queries ran for every need (Need 3 and Need 7 fresh searches returned no new candidates / were covered as noted), the npm registry search for the calendar need ran, and no need required a synonym search because each has a fitting repo.
