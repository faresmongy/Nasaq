# Nasaq · نَسَق

**A private tutoring business, run end to end from one Arabic desktop application.**

Nasaq is a Windows desktop program for private tutors and small tutoring centres in the Arab world. It replaces the notebook, the WhatsApp folder of homework photos, and the spreadsheet of who paid for which month with one Arabic interface: students, teaching groups, subscriptions, sessions, attendance, homework, exams, grades, payments, expenses and reports, all in one local database.

The application itself is written in Arabic and laid out right to left, because that is the language its users teach and invoice in.

The software is in use by 10 tutors across 2 centres, as reported by the author.

The application is titled **نسق — إدارة المدرّس الخصوصي** (Nasaq, private tutor administration). The screenshots below are cropped to the application's content.

> **This repository documents the product. It does not contain the source code.** Nasaq is proprietary software, licensed per tutor. The source is available on request: see [Licence](#licence).

---

## Demo

A screen recording of Nasaq running on Windows: the dashboard, then the groups screen and the student subscriptions screen.

[Watch the full demo, 53 seconds](docs/demo/nasaq-demo.mp4)

![Nasaq dashboard: the Arabic tutoring dashboard with the day's figures, then the groups and the student subscriptions screens](docs/demo/nasaq-dashboard.gif)

## Screenshots

| | |
|---|---|
| ![Students](docs/screenshots/students.png) | ![Subscriptions](docs/screenshots/subscriptions.png) |
| **Students** — register a student with guardian contact details, search, archive | **Subscriptions** — monthly fee, start and end date, active or paused |
| ![Expenses](docs/screenshots/expenses.png) | ![Homework](docs/screenshots/homework.png) |
| **Expenses** — every expense categorised, voidable with a reason kept | **Homework** — assign to a group and follow each student's submission |

Every screen is Arabic and right to left, and the whole program runs offline on one local database.

## Documentation

| Document | What it covers |
|---|---|
| [The problem](docs/problem.md) | What running a centre on paper and WhatsApp costs, and what Nasaq replaces |
| [Screens and features](docs/features.md) | Each screen in the application and what it does |
| [A day in the life](docs/day-in-the-life.md) | One teaching day, from the dashboard to the month-end report |
| [User guide](docs/user-guide.md) | Step by step: add a student, create a group, enrol, schedule, take a payment, read the month |
| [Installation](docs/installation.md) | Prerequisites, install, first run, where the database lives, moving to another machine |
| [Accounts and roles](docs/roles-and-permissions.md) | The three roles, what each can do, and what the published material demonstrates |
| [Security](docs/security.md) | How passwords are stored, and the plain statement that the database is not encrypted |
| [Backup and restore](docs/backup-and-restore.md) | What is documented, and the failure path that is not |
| [Licensing](docs/licensing.md) | How the licence check works, and the usage terms still to be supplied |
| [Architecture and data model](docs/architecture.md) | The stack, the architecture diagram, the ER diagram, data flow, storage and recovery |

The two diagrams in the architecture document are Mermaid, so GitHub renders them in place.

---

## Why it exists

A private tutor in Egypt or the Gulf usually runs a real business alone: three or four groups, sixty students, monthly fees collected in cash, a parent asking for a grade report, and an exam every other week. The tools available are either school management systems built for institutions, or a notebook.

Nasaq is sized for one person running the whole thing, and it assumes Arabic, offline operation, and a laptop that may be the only computer in the office.

## What it handles

| Area | What the tutor can do |
|---|---|
| **Students** | Register students with guardian and contact details, a profile page per student, statuses, search across the whole database with paged results |
| **Groups** | Create teaching groups, assign students to them, see a group at a glance |
| **Subscriptions** | Monthly fees per student, start and end dates, active / paused / finished states, automatic monthly dues |
| **Sessions** | Schedule sessions per group, record attendance for each one |
| **Homework** | Assign homework to a group, follow it per student |
| **Exams and grades** | Create a group exam, enter each student's mark against it |
| **Payments and expenses** | Record payments with the month they cover, record expenses, **void** a financial record instead of deleting it, with the reason kept in the audit log |
| **Reports** | Per-student report card (grades and attendance) as an Arabic PDF, CSV export that survives Arabic in Excel, monthly net figures |
| **Accounts and security** | Role-based accounts, admin approval of new accounts, password reset, one-time recovery keys, audit log, backup and restore |
| **Backups** | Automatic daily backup, an optional second backup folder (a USB stick or a synced Drive/OneDrive folder), safety copies before any database upgrade |

### How the money side is calculated

A student's monthly due comes from the subscription's fixed monthly fee, counted from the month the subscription starts up to the month being asked about, and stopping at the end date if there is one. Every payment carries the **month it covers**, defaulted to the payment date and editable for a payment made early or late. Voided records drop out of the totals but stay in the database for audit. "Net for the month" means money actually received minus expenses actually recorded, not expected dues.

The engine deliberately handles fixed monthly fees only. It does not generate a separate invoice per session, and it does not apply discounts, instalments or refunds automatically. Those are recorded by hand, so a balance here is a business record, not a legal accounting statement.

## Who can do what

| Page | Admin | Secretary | Teacher |
|---|:-:|:-:|:-:|
| Students, groups, subscriptions, sessions, attendance | ✔ | ✔ | ✔ |
| Exams and grades, homework | ✔ | ✔ | ✔ |
| Payments, expenses, financial reports | ✔ | ✔ | ✘ |
| Accounts, audit log, backup and restore | ✔ | ✘ | ✘ |

The restrictions are enforced in the data layer as well as the interface: a save or void of a financial record is refused for an unauthorised account even if someone bypasses the UI. New accounts start as "teacher" and need the admin to approve them. [docs/roles-and-permissions.md](docs/roles-and-permissions.md) marks which of these are visible in the published material.

## Engineering

- **~10,000 lines of Python across 33 modules.** Python 3.13/3.14, `CustomTkinter` for the interface, SQLite for storage, `ReportLab` with `arabic-reshaper` and `python-bidi` for Arabic PDFs, `cryptography` for licence signature checks, `python-dotenv` for optional mail settings.
- **Layered, testable data access.** UI code never writes SQL. The data layer returns `(ok, arabic_message)` so every failure the user sees is a sentence in Arabic, and the same functions are driven directly by the tests.
- **Schema versioning with safe upgrades.** The schema version lives in a `TutorSchemaMeta` table. When an older database is opened, the app takes a safety copy with SQLite's online backup API before adding the new columns and indexes, then upgrades in place.
- **Backups that survive the app being open.** Backups use SQLite's online backup API rather than copying the file, so they are correct while the program is running with WAL enabled. Restore refuses any file that is not a Nasaq database with an active admin account, and the app closes after a restore so it reopens on the restored data.
- **Security.** Passwords are stored as PBKDF2-SHA256 hashes with 600,000 iterations and are re-hashed on the next successful sign-in when the parameters change. Five failed attempts lock the account for five minutes. The first admin account is issued a one-time recovery key in `XXXX-XXXX-XXXX-XXXX-XXXX` form, stored only as a hash; using it issues a fresh one. There is deliberately no back door if both the key and the password are lost: the answer is an older backup.
- **Licensing.** A 14-day trial, then an Ed25519-signed licence key bound to the machine id (or `ANY`), timed or permanent; one licence covers one tutor and up to two of their machines. Only the public key ships inside the application, so the holder of a copy cannot mint a key from it. Timed licences and the trial are protected against clock rollback, and the user is warned 14 days before expiry. This is a deterrent against casual copying, not DRM against someone who patches the binary.
- **Arabic-first interface.** Every screen is right to left, uses the Tajawal font bundled inside the program rather than installed on the machine, and reflows its forms from three columns to two to one as the window narrows.
- **One brand source.** The product name and logo live in one module, so renaming the product changes every window, report and email without touching the rest of the code.
- **Packaging.** PyInstaller builds the executable, Inno Setup builds the Arabic installer, and the version number has a single source. Data, logs and the licence live under `%LOCALAPPDATA%`, so installing or uninstalling never touches the centre's database, and updating means installing the newer version over the old one.
- **65 automated tests** with pytest, covering the data layer, the tutor database, sign-in and lockout, roles and permissions, backup and restore, financial voiding, search, and a UI smoke suite that runs headless (xvfb on Linux, a real screen on Windows).

### An honest note on the security model

The database file itself is not encrypted. Nasaq protects accounts and permissions inside the application, but anyone holding a copy of the `.db` file can read it. The deployment guidance is to turn on BitLocker or device encryption and a Windows account password on every machine, and to keep the second backup folder somewhere safe. In-app database encryption would need SQLCipher, which this version does not use. [docs/security.md](docs/security.md) sets out the password storage and the data-at-rest position in full.

## Technical decisions

- **A Python desktop application with CustomTkinter.** The tutors it is for run Windows laptops, and a desktop application needs no hosting, no monthly bill and no connection.
- **SQLite in one file.** The whole business fits in a single file that can be copied as a backup and restored by copying it back.
- **Passwords as PBKDF2-SHA256 with 600,000 iterations**, re-hashed on the next successful sign-in when the parameters change.
- **Licence keys signed with Ed25519, with only the public key shipped** inside the application, so a customer cannot mint a key from their own copy.
- **Arabic PDFs through ReportLab with `arabic-reshaper` and `python-bidi`**, because the report card is the one artefact a parent actually sees.

## Release checklist

Shipping a version of Nasaq means: running the test suite, installing on a clean Windows machine, exercising sign-in, licence activation, recovery key, backup and restore, generating a report card PDF, and signing the installer with a code-signing certificate so Windows does not greet the buyer with a SmartScreen warning.

## Status

Version 1.0.4. Covers students, groups, subscriptions, sessions, attendance, exams, payments and report cards.

## Licence

Nasaq is proprietary software, licensed per tutor. The source code is not public; it is available on request for evaluation or licensing, along with the vendor tool that issues licence keys.

This repository exists to document the product: what it does, how it is built, and what it guarantees. A licence covers one tutor and activates on up to two of that tutor's machines. It is perpetual for the major version purchased, with updates inside that major version included. If a licence lapses, the software keeps working in read-only mode, so the tutor can still open it, read the data and export it. The full terms are in [docs/licensing.md](docs/licensing.md). For licensing, a demo, or the source, open an issue or contact the author.

---

**Author:** Fares Mongy · [github.com/faresmongy](https://github.com/faresmongy)
