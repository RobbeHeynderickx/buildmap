> Non-interactive run: nobody was asked (access: no-login, depth: readme). GitHub CLI was not available: the `gh auth status` check required an approval that nobody could grant in a headless run, so no-login was used.

# Buildmap report: Community lending library (FastAPI/Vue/PostgreSQL)

## Summary
Most of this project's building blocks already exist as well-maintained, pip- or npm-installable libraries that fit the FastAPI/Vue/PostgreSQL stack, so very little needs building from scratch. Login, email sending, scheduling, QR labels, and nightly backup each have a strong off-the-shelf match; photo storage and authentication have good partial matches that need some glue code. The one full-domain candidate, leihs, really is a lending/reservation system but is built in Ruby/Clojure (not your stack) and does not clearly cover the auxiliary features, so it is reference material rather than a drop-in. `ALREADY HAVE` was "nothing found", so nothing is owned yet. The only piece worth writing yourself is the overdue-detection query.

## Whole-project matches
- [leihs/leihs](https://github.com/leihs/leihs) — Equipment inventory, booking and lending system. Its README confirms the core lending domain ("manage, book, lend and procure their equipment", "people can place reservations/bookings on items") but does not mention photo uploads, QR labels, overdue email reminders or database backups, and it is Ruby/Clojure, not FastAPI/Vue. Verdict: it covers most of the lending/reservation domain but in the wrong stack and without the project's auxiliary features, so treat it as a reference design, not a base. License: GPL-3.0 (check before commercial use). Last push: 2026-12-22.

## Reuse

**Need 3: Reservation calendar with availability (frontend scheduling)**
- [fullcalendar/fullcalendar](https://github.com/fullcalendar/fullcalendar) — Full-sized drag-and-drop event calendar with a dedicated Vue 3 connector (`@fullcalendar/vue3`), which is exactly the frontend scheduling widget this need calls for. Install with npm, render month/week/day views, feed reservations as events, and use `editable`/date-select for creating bookings. Note the free MIT core covers date-based reservation views; the resource-timeline "Scheduler" view (per-item availability lanes) is a paid premium add-on, so build availability on the free views unless you want that. License: MIT. Last push: 2026-12-17. Quote: "Full-sized drag & drop calendar in JavaScript"

**Need 4: Printable QR-code labels for items**
- [Edinburgh-Genome-Foundry/blabel](https://github.com/Edinburgh-Genome-Foundry/blabel) — Python library that renders print-ready label PDFs from HTML/Jinja + CSS templates, with built-in QR-code and barcode embedding, one label per page as label printers expect. Install with pip (needs WeasyPrint/pango); feed item records as dicts to `LabelWriter.write_labels(records, target='output.pdf')`. Fits the "printable QR-code labels per item" need directly. License: MIT. Last push: 2025-04-09. No push since 2025-04-09: check that it is still maintained. Quote: "Generates PDF files where each page is a label (that's the way most label printers want it)."
- [lincolnloop/python-qrcode](https://github.com/lincolnloop/python-qrcode) — Pure-Python QR generator (PNG/SVG/data-URI), useful if you prefer to render the QR image yourself and lay out the label/PDF with your own tooling. Alternative to blabel for just the code image. License unclear (GitHub reports NOASSERTION; README states no explicit SPDX), read it first. Last push: 2026-12-22. Quote: "Generate QR codes in pure Python. No dependencies required."

**Need 5: Transactional email sending for reminders**
- [sabuhish/fastapi-mail](https://github.com/sabuhish/fastapi-mail) — Async SMTP mail library built for FastAPI, with Pydantic message schemas, Jinja HTML templates, attachments and bulk sends; ideal for firing overdue-reminder emails from a FastAPI task. Install with pip, configure `ConnectionConfig`, then `await FastMail(conf).send_message(message)`. No built-in retry/rate-limit guarantees, so add your own retry if needed. License: MIT. Last push: 2026-12-17. Quote: "Simple lightweight mail system for FastAPI — send emails, attachments, and HTML templates."

**Need 6: Scheduled background jobs for nightly and reminder tasks**
- [agronholm/apscheduler](https://github.com/agronholm/apscheduler) — Known tool, not returned by the search. Python task scheduler with cron, interval and date triggers and PostgreSQL-backed persistent job stores, with ASGI integration guidance — a natural fit for running the nightly backup trigger and daily overdue-reminder job inside the FastAPI process. Install with pip; use the stable 3.x line, as the README warns v4.0 is a pre-release not for production. License: MIT. Last push: 2026-12-21. Quote: "APScheduler is a task scheduler and task queue system for Python."

**Need 7: Automated nightly PostgreSQL backup**
- [prodrigestivill/docker-postgres-backup-local](https://github.com/prodrigestivill/docker-postgres-backup-local) — Known tool, not returned by the search. A sidecar Docker image that runs `pg_dump` on a schedule with rotating retention — drop-in for a self-hosted docker-compose deployment. Add a `pgbackups` service with `SCHEDULE=@daily` (or a cron expression) and `BACKUP_KEEP_DAYS/WEEKS/MONTHS`, mount a backup volume. Directly covers "automated nightly PostgreSQL backup". License: MIT. Last push: 2026-12-04. Quote: "Backup PostgresSQL to the local filesystem with periodic rotating backups"
- [databasus/databasus](https://github.com/databasus/databasus) — Fuller self-hosted backup tool with a web UI, cron scheduling, GFS retention, Point-in-Time-Recovery and S3/Azure/FTP destinations plus Slack/Discord/Telegram alerts. Heavier than the need, but a good alternative if you want off-box backup storage and a management UI. License: Apache-2.0. Last push: 2026-12-22. Quote: "Databasus is a free, open source and self-hosted tool to backup PostgreSQL."

## Adapt

**Need 1: Member login and role-based access**
- [fastapi-users/fastapi-users](https://github.com/fastapi-users/fastapi-users) — Known tool, not returned by the search. Ready-to-use registration, login, JWT/cookie auth, password reset and email verification for FastAPI with SQLAlchemy, plus dependency callables to inject the current user. Install with pip, pick the SQLAlchemy + JWT backend, extend the user model for your member fields. License: MIT. Last push: 2026-11-18. Quote: "Ready-to-use and customizable users management for FastAPI"
  - **Gap:** it ships only an `is_superuser`/`is_active`/`is_verified` model, so member-vs-admin (and any finer roles/permissions) must be added as a custom field plus your own role-checking dependency. Also note the README says it is in maintenance mode (security fixes only), so weigh its long-term support.

**Need 2: Photo upload and image storage for catalogue items**
- [smithyhq/fastapi-storages](https://github.com/smithyhq/fastapi-storages) — Known tool, not returned by the search. Provides `FileSystemStorage` and `S3Storage` backends plus SQLAlchemy/SQLModel file and image column types, so uploaded item photos are persisted and tracked on the model. Install with pip (`[sqlalchemy]`, `[s3]`, `[image]` extras). License: MIT. Last push: 2026-05-28. Quote: "A collection of backend storages and ORM extensions to simplify file management"
  - **Gap:** the actual upload endpoint (FastAPI's native `UploadFile`) and the Vue upload widget are still yours to write, and the README does not document thumbnailing/validation behaviour of the `image` extra, so verify or add resizing/validation.

## Left to build

**JUST WRITE IT — Overdue detection query:** A single SQL/ORM query comparing each loan's `due_date` to the current date (e.g. `WHERE returned_at IS NULL AND due_date < now()`), run by the APScheduler reminder job. This is a few lines; no dependency is warranted.

No need ended up here for lack of a match — all seven needs are covered under Reuse or Adapt.

## Not checked
- Access mode: no-login. Depth: readme.
- READMEs read: fastapi-users/fastapi-users, fullcalendar/fullcalendar, sabuhish/fastapi-mail, agronholm/apscheduler, lincolnloop/python-qrcode, Edinburgh-Genome-Foundry/blabel, smithyhq/fastapi-storages, databasus/databasus, prodrigestivill/docker-postgres-backup-local, leihs/leihs.
- No search failed or was skipped: all 3 queries ran for every need. Several queries first returned a transient HTTP 403 (rate limit) and were retried successfully; none remain unretried.
- `fastapi-storages`: I fetched the old `aminalaee/fastapi-storages` path, which resolves to the current repo `smithyhq/fastapi-storages` (same project); facts and README are reported under that name.
- `python-qrcode` license could not be confirmed from its GitHub page (shows NOASSERTION); read its LICENSE file before relying on it, especially for commercial use.
- Open question: whether you want per-item availability lanes (FullCalendar's premium resource-timeline) or whether free date views suffice; and whether email reminders need a hardened retry/queue beyond fastapi-mail's basic send.
