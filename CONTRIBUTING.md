# Contributing

Thank you for helping! The project is young, so small and clear changes are the easiest to accept.

## Reporting a problem

Open an issue and choose the matching form. Include the command you ran and the first error you saw.

Do not report security problems in a public issue. [SECURITY.md](SECURITY.md) explains how to report them.

## Changing something

1. Create a branch from `main`.
2. Keep each commit to one topic and describe what it changes.
3. Test the change and write in the pull request how you tested it.
4. Open a pull request against `main`.

## Recipes

- Use the original source of the project, over https, with its SHA-256 checksum. Compare the file with a second place that does not depend on the first, for example the checksum in Gentoo, Fedora or Alpine.
- Raise `release` when the package changes but its version does not. A published file never changes.
- Install only into the directory given as `$1`.
- Do not assume a processor type.
- Put software that is not free into its own, clearly marked package.

## Scripts

Write plain shell that is easy to read. Comment only what the code does not show by itself, in English.
