# Licensing

Nasaq is proprietary software. This page describes how the licence check works, as far as the repository documents it, and what the repository does and does not say about what a buyer may do with the software.

## How the licence check works

From the README's engineering notes:

- **A trial first.** A new installation runs as a 14-day trial.
- **A signed licence key.** After the trial, the application requires a licence key signed with Ed25519 and bound to the machine id, or to `ANY` so the key is not tied to one machine. A key can be timed or permanent.
- **Only the public key ships.** The private key stays with the author, so the holder of a copy of the application cannot mint a key from it.
- **Clock rollback protection.** Timed licences and the trial are protected against moving the system clock backwards.
- **A warning before expiry.** The user is warned 14 days before a timed licence expires.
- **The stated limit.** The README describes this as a deterrent against casual copying, not as DRM against someone who patches the binary. That is an honest description of what a signature check can and cannot do.

The licence check verifies a key. It does not encrypt the database, and it does not prevent someone with the database file from reading it (see [the security notes](security.md)).

## What a buyer gets

The repository does not state the terms. The only statement of rights in the repository is the `LICENSE` file, which says that Nasaq is proprietary software licensed per tutoring business, that the repository documents the product without containing the source code, and that nothing in the repository grants a licence to the software itself. It gives an address for licensing, a demo, or the source.

Everything a buyer would normally be told before paying is therefore missing from the repository:

- how many machines one licence covers, and what happens when the machine is replaced;
- whether the licence is per centre, per tutor or per machine;
- the term of a timed licence and what the buyer may do when it expires, including whether the data stays readable;
- whether updates and support are included, and for how long;
- what happens to the data if the licence is not renewed;
- whether the licence can be transferred if the centre is sold;
- the refund and cancellation position.

**Licence terms to be supplied by the author.** Until he provides them, this page states only what the application does and what the `LICENSE` file says, and it makes no promise on his behalf.

## What the repository does not publish

The key format, the signing process and the vendor tool that issues keys are not documented here, deliberately: publishing them would help someone forge a key. The README says the vendor tool exists and is available with the source on request.
