# Accounts, roles and permissions

Nasaq is not a single-user program with one password. It has accounts, and each account carries a role that decides which screens it opens and which saves it is allowed to make.

## What the published material shows

- The application opens on a sign-in screen, with a separate screen for creating a new account. A new account is created with a full name, a username, an email address and a password.
- The signed-in account and its role are shown at the foot of the sidebar. In the demo recording the signed-in account is labelled **مدير النظام** (system administrator), so the recording shows an administrator session.
- Nothing in the recording or the screenshots shows a secretary or teacher account signing in, and no screen in them changes with a role.

## What the README states

The README describes three roles and the following division. It is the author's description of the application, and this page repeats it as a statement rather than as something the published material demonstrates.

| Page | Administrator | Secretary | Teacher |
|---|:-:|:-:|:-:|
| Students, groups, subscriptions, sessions, attendance | yes | yes | yes |
| Exams and grades, homework | yes | yes | yes |
| Payments, expenses, financial reports | yes | yes | no |
| Accounts, audit log, backup and restore | yes | no | no |

The README adds three points about how the roles are enforced:

- The restriction is applied in the data layer as well as in the interface, so a save or a void of a financial record is refused for an unauthorised account even if the interface is bypassed.
- A new account starts as a teacher and needs an administrator to approve it before it can be used.
- Password reset and one-time recovery keys are part of the account system, and the README describes an audit log that keeps the reason for a voided financial record.

## What is documented and what is demonstrated

| Claim | Status |
|---|---|
| Accounts exist, each with a role label | Demonstrated (sign-in and sign-up screens, role shown in the sidebar) |
| Administrator can do everything | Demonstrated only in the sense that the recording is an administrator session; the full permission set is not exercised |
| Secretary can take payments but cannot manage accounts or backups | Documented in the README, not demonstrated |
| Teacher cannot touch payments or financial reports | Documented in the README, not demonstrated |
| New accounts need administrator approval | Documented in the README, not demonstrated |
| Permission checks are enforced in the data layer, not only in the interface | Documented in the README, not demonstrated |

## Not documented anywhere

The repository does not describe the account-approval screen, the password-reset flow, what an administrator sees when an approval is waiting, or whether a signed-in account can be disabled while it is in use. Those are part of the application but not part of the published material, so this page does not describe them.
