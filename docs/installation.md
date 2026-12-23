# Installation

Nasaq is a Windows desktop application. This guide covers installing it, the first run, where the data lives, and moving the installation to another machine.

## Prerequisites

- **Windows.** The application is built as a Windows desktop program. The repository does not state a minimum Windows version, so confirm the supported version with the author before installing.
- **No Python installation is needed.** The application is packaged with PyInstaller into an executable, and the installer is built with Inno Setup, so the machine that runs Nasaq does not need Python, pip or any of the libraries used to build it.
- **A local disk with room for the database and its backups.** The repository does not state a size requirement.
- **The installer file and, after the trial, a licence key.** The key is issued by the author; see [licensing](licensing.md).

## Install

1. Run the installer. It is an Arabic installer built with Inno Setup.
2. Choose the installation folder if you want something other than the default.
3. Finish the installer and start Nasaq from the shortcut it creates.

The installer places the program files only. The database, the logs and the licence are written under `%LOCALAPPDATA%` when the application runs, which is why installing, updating or uninstalling the program does not touch the centre's data.

The repository does not state whether the installer requires administrator rights, or how the installer is signed. The release checklist in the README says a shipped installer is signed with a code-signing certificate, so that Windows does not greet the buyer with a SmartScreen warning.

## First run

1. The application opens on the sign-in screen, with a separate screen for creating an account. If the installation has no accounts yet, create the administrator account there: full name, username, email address and password.
2. The first administrator account is issued a one-time recovery key in the form `XXXX-XXXX-XXXX-XXXX-XXXX`. Write it down and keep it somewhere other than the machine. It is shown once, it is stored only as a hash, and using it issues a fresh one.
3. The installation runs as a 14-day trial. Activate the licence key before the trial ends; the application warns 14 days before a timed licence expires.

Accounts created after the first one start as a teacher and need an administrator to approve them. See [accounts, roles and permissions](roles-and-permissions.md).

## Where the data lives

- The **database**, the **logs** and the **licence** are stored under `%LOCALAPPDATA%`, in the application's own folder. The repository does not give the exact folder name.
- The program files live in the installation folder you chose, and can be replaced by a newer version without touching the data.
- The **backups** are written by the application. The repository does not state the backup folder's name or whether it sits next to the database, so locate it on the machine before you rely on it, and configure the optional second backup folder to point at a USB stick or a synchronised folder.

## Updating

Install the newer version over the old one. The data lives outside the installation folder, so an update replaces the program and leaves the database in place. When a newer version opens an older database, it takes a safety copy before upgrading the schema in place.

## Moving to another machine

The repository does not describe a migration procedure. What it documents supports one route, and only one:

1. Install Nasaq on the new machine and complete the first run.
2. Use the application's restore to restore a backup taken on the old machine. The restore refuses a file that is not a Nasaq database with an active administrator account, and the application closes after a restore so it reopens on the restored data.

Copying the database file by hand into `%LOCALAPPDATA%` is not a documented procedure, so treat it as unsupported until the author says otherwise. A restore from a fresh backup is the path the application itself describes.

## Uninstalling

Uninstalling removes the program. It does not remove the database under `%LOCALAPPDATA%`, which is deliberate: an uninstall should not destroy a centre's records. Delete that folder only when you intend to remove the data as well, and take a backup first.

## What this guide cannot tell you

The exact `%LOCALAPPDATA%` folder name, the backup folder and file naming, the minimum Windows version, disk space, whether the installer needs administrator rights, and where the licence key is entered. None of these are in the repository; ask the author rather than guessing.
