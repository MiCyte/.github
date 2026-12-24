# Reporting a security problem

Write to **info@micyte.com**. Please do not open an issue or a pull request for it: both are
public the moment they are made.

## What to send

- which repository and which version (for the software, `python -c "import micyte; print(micyte.__version__)"`);
- what you did, and what happened that should not have;
- whether you have told anyone else.

A short script or a sequence of commands that shows the problem is worth more than a
description of it.

## What happens next

A person reads that address and will answer you. If the report holds, we will agree with
you when it is made public, fix it in the next release, and name you in that release's
notes unless you would rather not be named.

## What is in scope

- the `micyte` package, as released at [MiCyte/MiCyte](https://github.com/MiCyte/MiCyte/releases);
- the reference implementations and test vectors of the standards (MSS, MPI, the hardware drafts);
- the phone app in [MiCyte/Mobile](https://github.com/MiCyte/Mobile);
- [micyte.com](https://micyte.com) and the instances it hosts.

Only the latest release of the software is fixed. There are no maintained older lines yet.

## What MiCyte does not promise yet

The local host (`python -m micyte.ui serve`) signs nobody in. It binds to the loopback
address unless you tell it otherwise, and it is meant for one machine. A report that it can
be reached by whoever can reach its port describes what its page already says.
