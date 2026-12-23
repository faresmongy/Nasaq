# Licensing

Nasaq is proprietary software. This page describes how the licence check works, as far as the repository documents it, and the terms a licence is sold under.

## How the licence check works

From the README's engineering notes:

- **A trial first.** A new installation runs as a 14-day trial.
- **A signed licence key.** After the trial, the application requires a licence key signed with Ed25519 and bound to the machine id, or to `ANY` so the key is not tied to one machine. A key can be timed or permanent.
The terms allow activation on up to two of the tutor's machines, so a key may cover both.
- **Only the public key ships.** The private key stays with the author, so the holder of a copy of the application cannot mint a key from it.
- **Clock rollback protection.** Timed licences and the trial are protected against moving the system clock backwards.
- **A warning before expiry.** The user is warned 14 days before a timed licence expires.
- **The stated limit.** The README describes this as a deterrent against casual copying, not as DRM against someone who patches the binary. That is an honest description of what a signature check can and cannot do.

The licence check verifies a key. It does not encrypt the database, and it does not prevent someone with the database file from reading it (see [the security notes](security.md)).

## The terms

These are the terms a licence is sold under.

- **One licence, one tutor.** A licence covers a single tutor. It does not cover a centre, a team, or a group of tutors sharing the software.
- **Up to two machines.** The tutor may activate the licence on up to two machines of their own, so a desktop and a laptop both work.
- **Perpetual for the version purchased.** The licence does not expire for the major version it was bought for, and updates within that major version are included. A future major version may be a separate purchase.
- **A lapsed licence leaves the data readable.** If a licence expires or lapses, the software keeps working in read-only mode: the tutor can still open it, read everything, and export their data, but cannot add or edit records. The data is never locked away from them. This is the point buyers ask about, so it is stated plainly here.
- **No transfer.** A licence is not transferable to another person without the author's agreement.
- **A 14-day trial** before a licence is required.

These terms say nothing about support arrangements beyond updates, refunds, or invoicing. Ask the author for those; nothing in this repository should be read as granting them.

## What the repository does not publish

The key format, the signing process and the vendor tool that issues keys are not documented here, deliberately: publishing them would help someone forge a key. The README says the vendor tool exists and is available with the source on request.
