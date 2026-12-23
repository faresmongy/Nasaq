# What Nasaq does, screen by screen

The application is a single window with a sidebar on the right and one working screen at a time. The sidebar groups the screens into three areas: students and attendance, follow-up and assessment, and money. This page describes each screen and what it is for.

Screens are named in English with the Arabic label the application shows, because the interface itself is Arabic.

## The dashboard (الرئيسية)

The first screen after sign-in, and the one the tutor leaves open. It answers "where do I stand today" before anything is opened.

Seven figures are shown as cards:

| Card | What it counts |
|---|---|
| حصص اليوم | Sessions scheduled for today |
| طلاب لهم اشتراك نشط | Students with an active subscription |
| مجموعات نشطة | Groups currently active |
| واجبات مطلوبة | Homework still expected from students |
| مدفوعات اليوم | Money received today |
| اشتراكات مستحقة | Subscription money still due |
| صافي الشهر | Money received this month minus expenses recorded this month |

Below the figures, a table lists the upcoming sessions with their date, group, time and topic, and a quick actions panel links to the screens used most: student records, groups and subscriptions, the session schedule, attendance, homework and payments.

## Students (إدارة الطلاب)

The register of students. Each record holds the student number, full name, grade, class or section, the guardian's name and phone number, and a status.

From this screen the tutor can add a student, edit the selected one, clear the form, archive a student who has left and restore an archived record later, and open a student's own file. The list is searchable by name or student number, can show archived records, and pages through the results.

## Groups (المجموعات الدراسية)

The teaching groups. Each group has a name, a subject, a stage or grade, its weekly appointment, a price per session, notes and a state.

The group table adds the number of students in each group and can be exported. Groups are also where the term is set up: a group is created once, and students are attached to it through their subscriptions.

## Subscriptions (اشتراكات الطلاب)

The screen that ties a student to a group and sets what the student pays. It holds the student, the group, the start date, the monthly fee, an optional end date and the subscription state (active or paused), plus a note.

This is the money model in one screen: the monthly fee is fixed per subscription, the start date decides when the fees begin, and the end date, when there is one, stops them.

## Sessions (جدول الحصص)

The schedule. A session has a date, a group, a start time, a duration in minutes, a topic and a state.

A session can also be a one-to-one lesson: the group field accepts "no group, individual session", and then a single student is named instead. The session table lists date, group, start time, duration, topic and state.

## Attendance (حضور الحصص)

Attendance is recorded per session and per student, and the dashboard and the student report both depend on it. The screen is listed in the application's navigation; the published recording does not include it.

## Homework (الواجبات, متابعة تسليم الواجبات)

Homework is assigned to a group, and a second screen follows each student's submission. The follow-up screen holds the homework, the student, the submission state, the mark and a note from the teacher, and lists homework, group, student, state, mark and notes.

## Exams and grades (اختبارات المجموعات, درجات الطلاب)

Group exams are created per group and each student's mark is entered against them; a separate screen shows student grades. Both screens are listed in the navigation; the published recording does not include them.

## Payments (مدفوعات الطلاب)

The cash book. A payment holds the student, an optional link to one of that student's subscriptions, the payment date, the month the payment covers, the amount, the payment method (cash) and a note or receipt number.

The month covered is the important field: a parent can pay early or late, and the payment still counts against the month it is for. A payment is never deleted. It is voided, and the void is kept in a separate log with the reason.

## Expenses (المصروفات)

The other half of the cash book. An expense holds the date, a description, the amount in Egyptian pounds, a category and a note. Expenses follow the same rule as payments: a wrong record is voided, not deleted, and the void log keeps what happened.

## Reports (التقارير)

The month-end screen, split into an operational half and a financial half. The operational figures repeat the day's position: open homework, sessions today, active groups, students with an active subscription. The financial half shows payments for the month, expenses for the month, the net for the month and the subscriptions still due, with buttons to refresh and to export the payments and the arrears.

## Accounts (إنشاء حساب, تسجيل الدخول)

The application opens on a sign-in screen and a new-account screen. A new account is created with a full name, a username, an email address and a password. The signed-in account and its role are shown at the foot of the sidebar; in the recording the signed-in account is the centre's administrator.

## How this page was put together

This description is based on the 53-second recording in `docs/demo/`, the four screenshots in `docs/screenshots/`, and the engineering notes in the repository README. Nothing here is taken from the application's source, which is not published.

Three areas, attendance, group exams and student grades, are listed in the application's navigation and described in the README, but are not exercised in the published recording. They are described here only at that level of detail.

The README also documents role-based permissions, account approval, the audit log, backups and licence activation. Those are engineering and operational claims from the README rather than screens shown in the recording, and this page does not describe them as visible features.
