# Vamp CLI roadmap

We want Vamp CLI to be **the [Vite+](https://viteplus.dev/guide/) of the Blood ecosystem**. The CLI has its own releases and brings Blood toolchains, project creation, tests, builds and deployment together under `vamp`. [Vampiric Web](https://github.com/VampiricHQ/web) is the framework for web apps. A Blood library should be able to use the toolchain manager without installing Web or signing into Cloud.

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
