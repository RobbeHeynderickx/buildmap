> Non-interactive run: nobody was asked (access: no-login, depth: readme). GitHub CLI was not available: `gh auth status` was not permitted in this headless run, so no-login was used.

# Whatsleft report: Community lending web app (FastAPI / Vue 3 / PostgreSQL)

## Summary
Most of the generic plumbing of this project already exists as mature, MIT-licensed building blocks that fit the Python/FastAPI/Vue 3/PostgreSQL stack: authentication, the reservation calendar widget, QR-label PDF generation, email sending, job scheduling, and nightly database backups are all covered by off-the-shelf components. What is genuinely yours to build is the domain logic that ties them together — the reservation/availability rules, the overdue-detection query, and the role checks. The two whole-project matches (leihs, babywearing) confirm the domain is well-trodden but neither is usable here: both are Ruby stacks and neither mentions QR labels or backups. `ALREADY HAVE` was "nothing found", so nothing is pre-owned. No single repo delivers the whole project in this stack.

## Whole-project matches
- [leihs/leihs](https://github.com/leihs/leihs) — Covers most of the *core domain*: an inventory/lending system where "People can place reservations/bookings on items and then pick them up", i.e. catalogue + reservations + loan tracking. But it is Ruby/Clojure, not FastAPI/Vue, and its README says nothing about QR labels, reminder emails or backups. Less than the full project for this stack. License: GPL-3.0 (check before commercial use, especially as USE is unknown). Last push: 2026-12-22.
- [rubyforgood/babywearing](https://github.com/rubyforgood/babywearing) — Covers much of the lending domain: member accounts, multi-location inventory, check-in/out and "Due-date reminder notifications to members". Rails 5.2 / Ruby 2.6 / PostgreSQL — wrong stack, and no QR labels or backup. Covers most of the workflow conceptually, not in this stack. License: MIT. Last push: 2020-09-07 (no push since 2020: treat as unmaintained).

## Reuse
**Need 1: Member login and authentication**
- [fastapi-users/fastapi-users](https://github.com/fastapi-users/fastapi-users) — Ready-to-use registration, login, JWT, password reset, email verification and social OAuth2 for FastAPI, with SQLAlchemy-async support that suits the PostgreSQL backend. Install via pip and wire in the auth backend and user model. "Ready-to-use and customizable users management for FastAPI". Note it is in maintenance mode: "This project is now in maintenance mode...no new features will be added" — fine for a stable need, but no new features expected. License: MIT. Last push: 2026-11-18.
- [yezz123/authx](https://github.com/yezz123/authx) — Actively developed alternative: JWT in headers/cookies/query/body, access+refresh tokens, token revocation, pluggable scopes. "Add a fully featured authentication and authorization system to your FastAPI project." Useful if you want its token-revocation/blocklist. License: MIT. Last push: 2026-12-21.

**Need 3: Reservation calendar UI component**
- [fullcalendar/fullcalendar-vue](https://github.com/fullcalendar/fullcalendar-vue) — Official Vue 3 wrapper for FullCalendar; month/week/day views, drag-and-drop events, slot-based custom rendering — a natural fit for a reservation calendar. Install `@fullcalendar/vue3` + core + plugins via npm. "The official Vue 3 component for FullCalendar". Note the README covers v6 while v7 is current: "This repo shows FullCalendar v6. The current version is v7". License: MIT. Last push: 2026-10-15.
- [schedule-x/schedule-x](https://github.com/schedule-x/schedule-x) — Modern event-calendar library with a Vue 3 integration and component injection. "Schedule-X is an event calendar focused on covering the needs of modern web apps: responsive" and "If you're using a JS-framework, you can even inject components written in your own framework". License: MIT. Last push: 2026-12-21.

**Need 5: Printable scannable code label generation**
- [Edinburgh-Genome-Foundry/blabel](https://github.com/Edinburgh-Genome-Foundry/blabel) — Known tool, returned by the search. Python package that renders one-label-per-page PDFs with built-in QR codes/barcodes from HTML(Jinja)+CSS templates — exactly the "staff print scannable labels" workflow. `pip install blabel` (needs WeasyPrint). "Generates PDF files where each page is a label (that's the way most label printers want it)." and "Builtin support for various barcodes, QR-codes, datamatrix, and more (wraps other libraries)." License: MIT. Last push: 2025-04-09 (no push since 2025-04: check that it is still maintained).

**Need 7: Nightly PostgreSQL database backup**
- [prodrigestivill/docker-postgres-backup-local](https://github.com/prodrigestivill/docker-postgres-backup-local) — Known tool, not returned by the search. Drop-in Docker image doing exactly the need: cron-scheduled `pg_dump` with rotating daily/weekly/monthly retention. Add to compose and set `SCHEDULE=@daily`. "Backup PostgresSQL to the local filesystem with periodic rotating backups" and "SCHEDULE=[Cron-schedule] ... Defaults to `@daily`". Limit: "the docker volume `/backups` [must] be a POSIX-compliant filesystem" (no SMB/VFAT). License: MIT. Last push: 2026-12-04.
- [databasus/databasus](https://github.com/databasus/databasus) — Heavier self-hosted option if you want point-in-time recovery, restore verification, encryption and off-site destinations (S3/email/Slack). "Flexible scheduling: hourly, daily, weekly, monthly or cron" and "Databasus performs a real restore to confirm backups are usable". License: Apache-2.0. Last push: 2026-12-22.

## Adapt
**Need 2: Item catalogue with photo/image upload**
- [smithyhq/fastapi-storages](https://github.com/smithyhq/fastapi-storages) (formerly aminalaee/fastapi-storages) — Known tool, not returned by the search. Gives SQLAlchemy a `FileType` column backed by local `FileSystemStorage` or `S3Storage`, so item photos attach to your catalogue model without hand-rolling upload plumbing. "A collection of backend storages and ORM extensions to simplify file management in" and `file = Column(FileType(storage=FileSystemStorage(path="/tmp")))`. License: MIT. Last push: 2026-05-28. **Gap:** the catalogue model, listing/detail Vue UI, and image resizing/thumbnails (its `[image]` extra is limited) are yours to build; FastAPI's native `UploadFile` already handles the raw multipart receive.

**Need 6: Scheduled overdue reminder emails**
- [agronholm/apscheduler](https://github.com/agronholm/apscheduler) — Known tool, not returned by the search. Runs the recurring nightly job that checks for overdue loans, with cron/interval triggers and PostgreSQL-backed persistent schedules. "Advanced Python Scheduler (APScheduler) is a task scheduler and task queue system for Python." and "Support is provided for persistent storage of schedules and jobs." License: MIT. Last push: 2026-12-21.
- [sabuhish/fastapi-mail](https://github.com/sabuhish/fastapi-mail) — Known tool, not returned by the search. Sends the reminder emails (HTML templates, attachments, bulk) async from FastAPI. "Simple lightweight mail system for FastAPI — send emails, attachments," and `body="<p>Thanks for using Fastapi-mail</p>", subtype=MessageType.html`. License: MIT. Last push: 2026-12-17. **Gap:** these two cover scheduling and sending, but the overdue-detection query, the trigger-per-loan logic and the reminder email template are yours (the detection query is in JUST WRITE IT below).

## Left to build
**Need 4: Reservation booking and availability logic**
- Build. No reusable, licensed FastAPI library exists for date-range reservation/availability rules — the search returned only tiny, mostly unlicensed single-author demos (hotel/railway/parking clones), and the one domain match (leihs) is a GPL Ruby/Clojure app, not a library. The overlap-detection and double-booking prevention is small, domain-specific code better written against your own schema than adapted from a demo. Queries tried: `booking system` (stars); `fastapi booking reservation availability` (stars); `fastapi booking reservation availability pushed:>2025-12-22` (fresh).

JUST WRITE IT items (small, write directly against your schema):
- Overdue detection query — select loans where the due date has passed and the item is not yet returned; this feeds Need 6's scheduled job.
- Member vs staff role/permission check — a simple dependency on the user's role; fastapi-users (Need 1) exposes the current user to build it on.

## Not checked
- Access mode: no-login. Depth: readme.
- READMEs read: yezz123/authx, fullcalendar/fullcalendar-vue, schedule-x/schedule-x, fastapi-users/fastapi-users, leihs/leihs, rubyforgood/babywearing, Edinburgh-Genome-Foundry/blabel, databasus/databasus, agronholm/apscheduler, sabuhish/fastapi-mail, prodrigestivill/docker-postgres-backup-local, smithyhq/fastapi-storages.
- Skipped search: Need 7 fresh (`postgresql backup cron docker pushed:>2025-12-22`) — skipped because databasus/databasus (pushed 2026-12-22) already fits the need and is a candidate. All other searches ran; the initial HTTP 403 batch (needs 4-5) and the spam-truncated `email reminders` search were both retried successfully, so no search failed.
- USE is unknown: all recommended Reuse/Adapt repos are MIT (or Apache-2.0 for databasus), so no commercial-use concern there; only the leihs whole-project match is GPL-3.0 — check before any commercial use.
- Open question: whether Need 2 warrants the fastapi-storages dependency at all, since FastAPI's native `UploadFile` plus a few lines of save-to-disk may be simpler if you do not need the S3 backend or the SQLAlchemy `FileType` column.
