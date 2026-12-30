# Vamp CLI roadmap

Vamp is the command-line toolkit for the Vampiric ecosystem. The goal is one consistent workflow from selecting Blood to running a local app and deploying it. Web projects are one part of the toolkit. Keep local commands usable without a Cloud account.

## Available in 0.0.2

- Create, run, test and package Vampiric Web projects. Install extensions and try the Hemocortex example apps.
- Discover commands with `vamp help`, `vamp commands --json` and offline `vamp docs`.
- Inspect planned workflows with `vamp blood` and `vamp cloud`. Preview actions return `VAMP_COMING_SOON` and exit 1. They never change files, credentials or infrastructure.

## Planned · Blood toolchains

1. Discover installed compilers with `vamp blood list`. Have `vamp blood current` explain which compiler wins and why.
2. Install multiple verified versions side by side. Keep the last working installation available for rollback.
3. Use `vamp blood use 0.0.24` for the current shell and `vamp blood pin 0.0.24` for a project. Respect the existing workspace toolchain field. Report conflicts before changing anything.
4. Make builds reproducible in CI. Test two projects with different pins, offline reuse and removal of an unused version.

## Planned · Vampiric Cloud

Connect an account and project with `vamp cloud login` and `vamp cloud link`. Preview the build and target before `vamp deploy`. Follow the release with status and logs, promote a preview, attach a domain or roll back. Test each operation against a disposable project before enabling real changes.
