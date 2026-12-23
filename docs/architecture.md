# Architecture and data model

Nasaq is a single Windows desktop application with a local database. There is no server, no web front end and no cloud dependency: the laptop holds the program and the data, and the program works with the network unplugged.

This page describes the shape of the system, the data model behind the screens, and how a record travels from a form to storage. It is written from the application's visible behaviour and the engineering notes in the repository README. The source code is not published, so the internal module layout, the SQL statements and the licence key format are deliberately not documented here.

## Technology

| Layer | What it is |
|---|---|
| Interface | A Python desktop interface built with CustomTkinter, laid out right to left in Arabic, with the font bundled inside the program rather than installed on the machine |
| Application logic and data access | Python modules with a single data layer. Screens never write SQL; they call data-layer functions, which return a success flag and a message in Arabic for the user |
| Storage | SQLite, one database file per installation, running in WAL mode |
| Reports | Arabic PDF generation with ReportLab, arabic-reshaper and python-bidi |
| Licensing | Ed25519 signature checking against a public key shipped inside the application |
| Packaging | PyInstaller builds the executable, Inno Setup builds the Arabic installer, and the version number has a single source |
| Tests | pytest, driving the data layer directly and running a headless UI smoke suite |

The application's data, logs and licence live under `%LOCALAPPDATA%`, separately from the installed program, so installing, updating or uninstalling the application never touches a centre's database.

## Architecture

```mermaid
flowchart TB
    subgraph App["Nasaq desktop application (Windows)"]
        Screens["Screens<br/>CustomTkinter, Arabic, right to left"]
        Nav["Sidebar navigation<br/>one working screen at a time"]
        Data["Data layer<br/>validation, permissions and every SQL statement"]
        Reports["Report builder<br/>ReportLab, arabic-reshaper, python-bidi"]
        Licence["Licence check<br/>Ed25519 public key"]
    end

    DB[("SQLite database<br/>one file, WAL mode")]
    Backup["Backup service<br/>SQLite online backup API"]
    Second["Optional second backup folder<br/>USB stick or a synced folder"]
    PDF["Arabic PDF report card"]
    CSV["CSV export<br/>payments and arrears"]

    Nav --> Screens
    Screens --> Data
    Screens --> Reports
    Reports --> Data
    Data --> DB
    Data --> Backup
    Backup --> Second
    Reports --> PDF
    Data --> CSV
    Licence -. "unlocks the application" .-> Screens
```

The important line in that diagram is the one between the screens and the data layer. No screen holds a query. Every read and every write goes through the data layer, which is what makes the same code testable without opening a window and what makes a permission check apply to the data rather than only to a button.

## Data model

The entities below are the ones the screens imply. A student is attached to a group through a subscription, a group has sessions, a session has attendance, a student holds subscriptions, and a subscription is what a payment is usually recorded against. Homework and exams belong to a group and collect a per-student result.

```mermaid
erDiagram
    Student {
        int id PK
        string student_number
        string full_name
        string grade
        string section
        string guardian_name
        string guardian_phone
        string status
    }
    Group {
        int id PK
        string name
        string subject
        string stage
        string weekly_schedule
        decimal price_per_session
        string state
    }
    Subscription {
        int id PK
        int student_id FK
        int group_id FK
        decimal monthly_fee
        date start_date
        date end_date
        string state
    }
    Session {
        int id PK
        int group_id FK
        int student_id FK
        date session_date
        time start_time
        int duration_minutes
        string topic
        string state
    }
    Attendance {
        int id PK
        int session_id FK
        int student_id FK
        string state
        string note
    }
    Payment {
        int id PK
        int student_id FK
        int subscription_id FK
        date paid_on
        string month_covered
        decimal amount
        string method
        string receipt_reference
        boolean voided
    }
    Expense {
        int id PK
        date spent_on
        string description
        decimal amount
        string category
        boolean voided
    }
    Homework {
        int id PK
        int group_id FK
        string title
        date assigned_on
        date due_on
    }
    Submission {
        int id PK
        int homework_id FK
        int student_id FK
        string state
        decimal mark
        string teacher_note
    }
    Exam {
        int id PK
        int group_id FK
        string title
        date exam_date
        decimal max_mark
    }
    ExamResult {
        int id PK
        int exam_id FK
        int student_id FK
        decimal mark
    }
    Account {
        int id PK
        string username
        string role
        string state
    }
    VoidRecord {
        int id PK
        string record_type
        int record_id
        string reason
        int voided_by FK
        datetime voided_at
    }

    Student ||--o{ Subscription : holds
    Group ||--o{ Subscription : "is sold as"
    Group ||--o{ Session : schedules
    Student |o--o{ Session : "may attend"
    Session ||--o{ Attendance : records
    Student ||--o{ Attendance : attends
    Student ||--o{ Payment : makes
    Subscription |o--o{ Payment : "is paid by"
    Group ||--o{ Homework : receives
    Homework ||--o{ Submission : "is submitted"
    Student ||--o{ Submission : submits
    Group ||--o{ Exam : "is examined by"
    Exam ||--o{ ExamResult : produces
    Student ||--o{ ExamResult : earns
    Account ||--o{ VoidRecord : voids
```

### Why the model looks like this

**The subscription is the join between student and group.** The application never asks the tutor to "add a student to a group" as a bare action. The subscription screen takes a student, a group, a start date and a monthly fee, which is also the moment the student starts owing money. One table records the membership and the price, and the two can never disagree.

**A session belongs to a group, or to one student.** The schedule accepts "no group, individual session", and then a single student is named. That is why `SESSION` has both a group reference and a student reference, with exactly one of them in use.

**Attendance is per session and per student.** One row for each student in a session, not a count on the session. That is what lets the dashboard and a student's report read attendance by student without a second pass.

**Payments carry the month they cover.** A payment is not "an amount on a date". It is an amount against a month, defaulted to the payment date and editable when a parent pays early or late. The subscription link on a payment is optional, because a payment can be recorded before or without a subscription reference, but when it is set the payment can be read against the fee it settles.

**Nothing financial is deleted.** Payments and expenses carry a voided flag, and a void writes a record with the reason, the account that voided it and the time. Totals ignore voided rows; the history does not.

**Accounts are part of the model, not the interface.** Roles (administrator, secretary, teacher) decide which screens open and which saves are accepted, and the data layer enforces the same rule.

## Data flow

Take the most common write in the application, recording a payment:

1. The tutor opens the student payments screen and fills the form: student, optional subscription, date, month covered, amount, method, note.
2. The screen checks that the required fields are filled and that the amount reads as a number. A missing field stops there, before anything is written.
3. The screen calls one data-layer function with those values. It does not build a query.
4. The data layer applies the permission check for the signed-in role, writes the row inside a transaction, and returns a result of "ok" or "not ok" with a message in Arabic.
5. The screen shows the message if there is one, and refreshes the table from the same data layer.
6. The dashboard's payments figure and the reports screen are not updated separately. They read the same rows the next time they are opened, which is why the daily figures and the monthly report always agree.

The other screens follow the same shape. Attendance writes one row per student per session. A void writes a flag and a void record instead of removing a row. Reports and the dashboard are read-only: they aggregate the tables above and write nothing.

Failures are reported the same way everywhere: a sentence in Arabic on the screen, and no partial record in the database. There is no path where a screen shows a change that was not written.

## Storage and recovery

- **One file.** The database is a single SQLite file in the application's folder under `%LOCALAPPDATA%`. Copying the installation folder is not the same as copying the data, which is why backups are handled by the application.
- **Backups while the program is open.** Backups use SQLite's online backup API rather than copying the file, so a backup taken while the application is running is consistent even with WAL enabled.
- **A second copy.** An optional second backup folder can point at a USB stick or a synced Drive or OneDrive folder, so the copy leaves the laptop.
- **Restore refuses the wrong file.** A restore checks that the chosen file is a Nasaq database with an active administrator account, and the application closes after a restore so it reopens on the restored data.
- **Schema upgrades take a safety copy first.** The schema version is stored in the database. Opening an older database takes a backup through the same API before the upgrade runs, then upgrades in place.
- **The database file is not encrypted.** Accounts and permissions are enforced inside the application, but anyone holding a copy of the file can read it. The documented deployment guidance is BitLocker or device encryption and a Windows account password on every machine that holds the database.

## What this page does not cover

The published material stops at the boundary of the product's behaviour: no module names, no schema definitions, no queries, and no licence key format. Nasaq is licensed commercially, and the source is available on request for evaluation.
