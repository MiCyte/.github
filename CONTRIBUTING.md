# Contributing to MiCyte

This page is for every repository of the MiCyte organisation. A repository that has a
contributing page of its own says more, and where the two differ, its own page is right.

## Which repository

| You want to | Go to |
|---|---|
| change the software, its tests or its documentation | [MiCyte/MiCyte](https://github.com/MiCyte/MiCyte). Read [`docs/CONTRIBUTING.md`](https://github.com/MiCyte/MiCyte/blob/main/docs/CONTRIBUTING.md) first: that repository is cut from a larger tree, which changes what a pull request means there |
| ask what a page of the standard means, or say that a page and its reference disagree | an issue on [MiCyte/MiCyte](https://github.com/MiCyte/MiCyte), with the form "A question about the standard" |
| work on the hardware drafts, or write firmware against them | [MiCyte/Hardware](https://github.com/MiCyte/Hardware) |
| correct an app's declaration | [MiCyte/Gadgets](https://github.com/MiCyte/Gadgets) |
| correct a record of the registry or the taxonomy | [MiCyte/Registrar](https://github.com/MiCyte/Registrar), [MiCyte/TXA](https://github.com/MiCyte/TXA), [MiCyte/Datasets](https://github.com/MiCyte/Datasets) |
| work on the phone app | [MiCyte/Mobile](https://github.com/MiCyte/Mobile) |

Writing an app of your own needs none of these. An app is a directory of four files that you
keep; the page that explains it is in the core's wiki.

## Before you write a patch

Open an issue and say what you mean to change. Several of these repositories are written by
a publisher from another tree, so a change made only here can be overwritten by the next
release. An issue first means your work lands where it stays.

## Sign your commits off

Every commit carries a Developer Certificate of Origin sign-off, and each pull request is
checked for it:

```sh
git commit -s
```

The sign-off says that you wrote the change or have the right to submit it under the
repository's licence. The text you are agreeing to is at
[developercertificate.org](https://developercertificate.org).

## Licences

The software, the declarations, the hardware drafts and the phone app are AGPL-3.0-or-later.
The public feeds in Datasets are CC BY-SA 4.0. A contribution is made under the licence of
the repository it is made to.

## Conduct and security

How people are expected to treat each other here is in the
[code of conduct](CODE_OF_CONDUCT.md). A fault that could harm somebody who runs MiCyte is
reported privately: see the [security page](SECURITY.md), and do not open an issue for it.
