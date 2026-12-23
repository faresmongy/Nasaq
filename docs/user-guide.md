# User guide

This guide walks through the tasks a tutor does in Nasaq during a normal working day. It is written for someone opening the application for the first time.

The interface is in Arabic and laid out right to left. Each step below names the button or field in Arabic and gives its meaning in brackets, so you can follow the screen. All names and figures in the examples are made up.

## Before you start

Sign in on the opening screen. The sidebar on the right is the menu, and it groups the screens into three areas: students and attendance, follow-up and assessment, and money. One screen is open at a time.

Most screens work the same way: a form at the top adds or edits a record, and a table below lists what already exists.

The buttons under the form are usually:

- **إضافة سجل** (add a record): save what is in the form as a new record.
- **حفظ التعديل** (save the change): save changes to the row you selected in the table.
- **تفريغ الحقول** (clear the fields): empty the form before the next entry.

The row above the table holds the search box with **بحث** (search), **عرض الكل** (show all) to clear the search, **سجل جديد** (new record) to start a fresh record, and **السابق / التالي** (previous / next) to move between pages.

The students screen uses its own wording for the same actions, given in step 1: **إضافة طالب**, **تعديل المحدد** and **مسح الحقول**.

## 1. Add a student

1. In the sidebar, under الطلاب والحضور (students and attendance), open **إدارة الطلاب** (students).
2. Fill the form at the top:
   - **رقم الطالب** (student number)
   - **اسم الطالب** (the student's full name)
   - **الصف** (grade, optional)
   - **الفصل** (class or section, optional)
   - **اسم ولي الأمر** (the guardian's name, optional)
   - **هاتف ولي الأمر** (the guardian's phone number, optional)
3. Click **إضافة طالب** (add student). The student appears in the table below with a status.
4. To correct a record later, select its row in the table, change the fields, and click **تعديل المحدد** (save changes to the selected student).
5. Use the search box with **بحث** to find a student by name or number. **عرض السجلات المؤرشفة** (show archived records) lists students you archived with **أرشفة/استعادة** (archive / restore); the same button restores one. **ملف الطالب** (student file) opens the selected student's own record.

## 2. Create a group

1. Open **المجموعات الدراسية** (groups).
2. Fill the form:
   - **اسم المجموعة** (group name), for example "Example Group A"
   - **المادة** (subject)
   - **الصف أو المرحلة** (grade or stage)
   - **المواعيد الأسبوعية** (the weekly appointment), for example "Saturday and Tuesday, 6 pm"
   - **سعر الحصة للفرد** (price per session for one student)
   - **ملاحظات** (notes, optional)
   - **حالة المجموعة** (group state): active (نشطة)
3. Click **إضافة سجل** (add a record). The group appears in the table with its subject, stage, price per session, appointment, the number of students in it and its state.
4. The table can be searched, paged, and exported with **تصدير** (export).

The group is created once for the term. Students are added to it through their subscriptions, not from this screen.

## 3. Enrol a student in a group with a subscription

1. Open **اشتراكات الطلاب** (student subscriptions).
2. Fill the form:
   - **الطالب** (the student), chosen from the students you have added
   - **المجموعة** (the group) the student is joining
   - **تاريخ بداية الاشتراك** (the subscription start date). The screen fills in today's date; change it if the subscription starts on another day.
   - **قيمة الاشتراك الشهري** (the monthly fee)
   - **تاريخ انتهاء الاشتراك** (an end date, optional: leave it empty for an open subscription)
   - **حالة الاشتراك** (the subscription state): active (نشط)
   - **ملاحظات** (notes, optional)
3. Click **إضافة سجل** (add a record).

The student now counts in the group and owes the monthly fee from the start date. The table below lists each subscription with the student, the group, the start and end dates and the state.

## 4. Schedule a session

1. Open **جدول الحصص** (the session schedule).
2. Fill the form:
   - **التاريخ** (the date)
   - **المجموعة** (the group). For a one-to-one lesson, choose **بدون مجموعة (حصة فردية)** (no group, individual session) and then name the student in **الطالب (الحصة الفردية فقط)** (the student, for an individual session only)
   - **وقت البداية** (the start time)
   - **المدة بالدقائق** (the length in minutes)
   - **موضوع الحصة** (the topic of the session)
   - **حالة الحصة** (the session state): scheduled (مجدولة)
   - **ملاحظات** (notes, optional)
3. Click **إضافة سجل** (add a record).

The session appears in the table with its date, group, start time, length, topic and state, and it appears on the dashboard as an upcoming session.

## 5. Record a payment

1. Open **مدفوعات الطلاب** (student payments).
2. Fill the form:
   - **الطالب** (the student)
   - **الاشتراك** (the subscription): linking the payment to a subscription is optional
   - **تاريخ الدفع** (the payment date)
   - **الشهر المستحق** (the month the payment covers), in the form 2026-10
   - **المبلغ المدفوع** (the amount paid)
   - **طريقة الدفع** (the payment method): cash (نقدي)
   - **ملاحظات أو رقم إيصال** (a note or a receipt number, optional)
3. Click **إضافة سجل** (add a record).

The month covered is the field that matters when a parent pays early or late: a payment made in November for October still counts against October.

If a payment was entered wrongly, do not delete it. Select the row and use **إلغاء السجل المالي** (void the financial record) with the reason. The record drops out of the totals and the reason is kept in **سجل الإلغاءات** (the void log).

## 6. Record an expense

1. Open **المصروفات** (expenses).
2. Fill the form with the date, the description (**بيان المصروف**), the amount in Egyptian pounds, the category (**التصنيف**) and a note.
3. Click **إضافة سجل** (add a record). Expenses are voided the same way as payments, with the reason kept in the void log.

## 7. Read the month's report

1. Open **التقارير** (reports).
2. The top group of figures covers the day's work: open homework, sessions today, active groups, and students with an active subscription.
3. The financial group covers the month: payments received, expenses recorded, the net for the month, and the subscriptions still due.
4. Use **تحديث** (refresh) to read the figures again after recording something.
5. Use **تصدير المدفوعات** (export the payments) and **تصدير المتأخرات** (export the arrears) to take the month's figures out of the application as a file.

The export of the arrears is the follow-up list: which student still owes for which month.

## Not covered here

Two of the tasks in a normal day are not written out as steps in this guide, because the published material does not show their screens:

- **Recording attendance.** The sidebar has an attendance screen (حضور الحصص), described in the application as recording attendance for each student, and attendance feeds the dashboard and the student report. The screen's own controls are not shown in the recording or the screenshots, so this guide does not guess at them.
- **Taking and restoring a backup.** The repository README documents automatic daily backups, an optional second backup folder and a restore that refuses a file which is not a Nasaq database. Those are described in the README as behaviour of the application; the screens that operate them are not in the published material.

Homework, group exams and student grades are also outside this guide for the same reason. Homework follow-up is visible in `docs/screenshots/homework.png`; assigning the homework itself and the exam and grade screens are not.
