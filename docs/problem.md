# The problem Nasaq solves

A private tutor who teaches two or three groups a week is running a small business alone. The business usually lives in four places at once: a paper register for attendance, a notebook or a spreadsheet for who paid for which month, a phone full of homework photos and parent messages, and the tutor's memory of who still owes for September.

Each of those works on its own. Together they cost money and time, and the cost shows up in predictable ways:

- A student stops paying and nobody notices until the month is closed and the totals are added up.
- A parent asks for a report card, and the tutor rebuilds it from the register, a marks notebook, and memory.
- A payment is written down twice, or corrected by crossing it out, and the original record is gone.
- The register is left at the centre, lost, or damaged, and there is no second copy.
- The tutor and a secretary keep two lists that disagree about the same student.

## What Nasaq replaces

Nasaq is one Windows desktop application, in Arabic and right to left, that holds the whole administration of a tutoring centre in a single local database:

| What used to live outside | Where it lives in Nasaq |
|---|---|
| The paper register | Students, groups, the session schedule and attendance |
| The fees notebook or spreadsheet | Subscriptions with a monthly fee, start date and state, and payments tagged with the month they cover |
| Homework photos and messages on the phone | Homework per group and each student's submission, mark and note |
| The marks notebook | Group exams and each student's mark |
| Receipts and a cash box tally | Payments and expenses, with voided records kept in a log instead of deleted |
| Month-end arithmetic on paper | The dashboard's daily figures and the reports screen |

The application runs offline on the office laptop, which matters where the connection is unreliable or the laptop is the only computer in the room. There is no server to run and no subscription to a hosting provider.

## What it deliberately does not do

Nasaq is sized for one person running the whole thing. It is not an institution-scale school management system, it has no online portal for parents, and it does not manage several branches or a full accounting ledger.

The money side handles fixed monthly fees. It does not generate an invoice per session, and it does not apply discounts, instalments or refunds automatically. Those are recorded by hand. A balance in Nasaq is a business record for the tutor, not a legal accounting statement.

## Who it is for

The reader Nasaq is written for is the owner or teacher who runs the groups, sets the fees and collects them, and answers the parents. In a slightly larger centre the same screens are shared with a secretary who takes payments and a teacher who marks homework, which is why the application has accounts with different permissions rather than one shared password.

If you have never seen the application, the shortest description is this: it is the tutor's register, fees book, grade book and cash book, in one Arabic window, on one laptop, with the day's numbers on the first screen.

## Where it came from

Nasaq was built by a tutor to run his own centre, and it is used there for day-to-day administration. It is proprietary software licensed per tutoring business, which is why this repository documents the product without publishing its source code.
