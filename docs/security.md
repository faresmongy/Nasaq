# Security: accounts, passwords and data at rest

This page states what Nasaq does to protect accounts, how passwords are stored, and what the application does not protect. It exists because the honest limits are as important as the protections.

## Passwords

From the README's engineering notes:

- Passwords are stored as **PBKDF2-SHA256** hashes with **600,000 iterations**, not as plain text and not with a reversible encoding.
- When the hashing parameters change, an old hash is upgraded on the next successful sign-in, so a password does not have to be reset to benefit from the new parameters.
- **Five failed attempts lock the account for five minutes.**
- The first administrator account is issued a **one-time recovery key** in the form `XXXX-XXXX-XXXX-XXXX-XXXX`, stored only as a hash, and using it issues a fresh key.
- There is no back door: if both the password and the recovery key are lost, the documented answer is to restore an older backup.

The repository does not state the salt length or the storage format of the hash, the password policy, whether the lockout counts per account or per machine, or how a session is kept after sign-in. Those are properties of the source, which is not published.

## What the roles protect

Accounts carry a role, and the README states that the permission check is applied in the data layer as well as in the interface, so a save or a void of a financial record is refused for an unauthorised account even if the interface is bypassed. See [accounts, roles and permissions](roles-and-permissions.md).

## Data at rest: the database is not encrypted

**The database file is not encrypted.** It is a standard SQLite file. Anyone who obtains a copy of it can open it and read every student, guardian phone number, payment and mark in it, without a Nasaq password.

What the application does protect is access through the application: accounts, roles, the audit log and the licence check all live inside the program, and none of them travels with the file.

The README's deployment guidance, repeated here because it is the actual control:

- Turn on BitLocker or device encryption on every machine that holds the database.
- Keep a Windows account password on those machines.
- Keep the second backup folder somewhere safe, and remember that a backup file has the same property as the database: it is readable without a password.

In-application database encryption would need SQLCipher, which this version does not use. Nothing in this repository should be read as claiming that the data is encrypted, and any line that could be read that way has been corrected.

## Backups

A backup is a copy of the same unencrypted database, so it inherits the same exposure. The documented backup behaviour, and what is not documented about a failed backup, are in [backup and restore](backup-and-restore.md).
