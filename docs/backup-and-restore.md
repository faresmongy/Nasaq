# Backup and restore

A tutoring centre's database is the business record: who paid, who attended, what is owed. Backup and restore are therefore the most important operational behaviour in Nasaq, and this page sets out what the repository documents about them.

## What is documented

- **A daily automatic backup.** The application takes a backup once a day without being asked.
- **An optional second backup folder.** A second location can be configured, for example a USB stick or a folder synchronised by Drive or OneDrive, so a copy leaves the laptop.
- **A backup that is correct while the program is open.** Backups are taken through SQLite's online backup API rather than by copying the database file, so the copy is consistent even though the application is running with WAL enabled.
- **A safety copy before a schema upgrade.** When an older database is opened, the application takes a safety copy through the same API before it adds the new columns and indexes, then upgrades in place.
- **A guarded restore.** A restore refuses any file that is not a Nasaq database with an active administrator account, and the application closes after a restore so that it reopens on the restored data.
- **Data outside the installation.** The database, the logs and the licence live under `%LOCALAPPDATA%`, so installing, updating or uninstalling the program does not touch the data.

Those points are the author's description of the application in the README. The published recording and screenshots do not include the backup or restore screens.

## What happens when a backup fails

The repository does not document this, and this page will not invent it. Specifically, nothing in the repository states:

- whether a failed backup is reported to the user, and where (a message on the dashboard, a log entry, a notification);
- whether a failed backup is retried, and when;
- what the application does when the second backup folder is missing, unplugged or read-only, or when the disk holding the first backup is full;
- whether a failed backup blocks sign-in, blocks a save, or is recorded anywhere the tutor can see;
- where the backup files are written and how they are named, so a tutor cannot yet be told how to check that last night's backup exists;
- what the application does if a restore is attempted from a damaged file that is recognisably a Nasaq database but cannot be opened.

This matters because the documented recovery path depends on a backup existing. An automatic backup that fails silently is indistinguishable, from the tutor's side, from one that worked, and the first sign of trouble would be a restore that has nothing to restore.

Until the author supplies the failure behaviour, the safe reading is that backups should be checked by hand. The repository does not describe a screen for that either.

## What a tutor can rely on today

- The restore path is guarded: a file that is not a Nasaq database with an active administrator account is refused.
- The database is one file, so a copy of it is a complete copy of the centre's data.
- The database file is not encrypted (see [the security notes](security.md)), so a backup file should be treated with the same care as the database itself, and the second backup folder should not be a shared or public location.
