# Vamp CLI roadmap

We want Vamp CLI to be **the [Vite+](https://viteplus.dev/guide/) of the Blood ecosystem**. The CLI has its own releases and brings Blood toolchains, project creation, tests, builds and deployment together under `vamp`. [Vampiric Web](https://github.com/VampiricHQ/web) is the framework for web apps. A Blood library should be able to use the toolchain manager without installing Web or signing into Cloud.

## Released in [0.0.19](https://github.com/VampiricHQ/cli/releases/tag/v0.0.19)

- [x] Make automatic per-page enhancement the wizard and `--yes` default. Apply it to static and full-stack modes when no frontend flag is selected. Preserve the explicit HTML, Preact and original Blood client profiles.
- [x] Generate a Hemocortex blog with an archive toggle and script-free articles. Support `--islands` with Hemocortex in both modes.
- [x] Discover conventional Blood components, check the owning view and focused test, and ship verified Blood Web hosts with the MIT license.
- [x] Pin Web builds to Blood 0.0.24, including staged dependencies, and check the updated Web sources against a freshly generated application.
- [x] Bundle the matching Web and Server libraries for the public installer. Installed mobile apps remain deferred on the [Web roadmap](https://github.com/VampiricHQ/web/blob/main/ROADMAP.md).

## Released in [0.0.18](https://github.com/VampiricHQ/cli/releases/tag/v0.0.18)

- [x] Generate opt-in Wasm islands with `--static --islands` or `--full-stack --islands`. The starter requires the pinned Blood Web DOM host. Plain HTML stays independent.
- [x] Check publication links, page budgets and mount paths. Verify explicitly declared page reuse and package a paired public tree and native server with the mixed application entry point.
- [x] Package negotiated gzip representations for native apps that opt in. Keep existing asset fingerprints and ordinary HTML form submissions.
- [x] Keep a compatible public search field during a local Chromium restart with the opt-in development adapter.

The [Web checklist](https://github.com/VampiricHQ/web/blob/main/ROADMAP.md#work-remaining) tracks browser persistence and installed mobile support separately. The Linux x64 installer includes the matching Web and Server sources.

## Available in 0.0.5

- Generate pages, actions and data in `app/pages`, `app/actions` and `app/data`. Serve HTML and JSON from the same actions file. Add scoped relationship queries and choose how dependent records are deleted.

- Create, run, test and package Vampiric Web projects. Install extensions and try the Hemocortex example apps.
- Run `vamp new NAME` for guided setup, `vamp db studio` for local editing and `vamp web update` to upgrade project libraries.
- Publish a static site from Hemocortex or a local JSON feed, preview it with `vamp preview`, or run a full-stack server or JSON API. Choose Blood WASM, Preact or plain HTML and CSS for browser projects.
- Discover commands with `vamp help`, `vamp commands --json` and offline `vamp docs`.
- Inspect planned workflows with `vamp blood` and `vamp cloud`. Preview actions return `VAMP_COMING_SOON` and exit 1. They never change files, credentials or infrastructure.

## Planned · Blood toolchains

1. Discover installed compilers with `vamp blood list`. Have `vamp blood current` explain which compiler wins and why.
2. Install multiple verified versions side by side. Keep the last working installation available for rollback.
3. Use `vamp blood use 0.0.24` for the current shell and `vamp blood pin 0.0.24` for a project. Respect the existing workspace toolchain field. Report conflicts before changing anything.
4. Make builds reproducible in CI. Test two projects with different pins, offline reuse and removal of an unused version.

## In development · Hemocortex Studio

Vamp CLI 0.0.5 includes [`vamp db studio`](README.md#open-hemocortex-studio). It runs a project database in the foreground or attaches to a compatible loopback server. The remaining commands below are proposals. Aim for feature parity with [Supabase local development](https://supabase.com/docs/guides/local-development) and the [hosted platform](https://supabase.com/docs/guides/platform). Use the same Studio interface locally and online, with the project, environment and active role always visible.

### Local development

1. Run a standalone Hemocortex server with `vamp db start`. Bind to loopback, keep a separate data file per project and print the `hc://` address to use with `--database`. Stop the server with `vamp db stop` and preserve data across restarts.
2. Open Studio with `vamp db studio`. Connect to the same server as the app without reopening its data file. Support offline use without a Cloud account. Show service health, ports and logs, and allow multiple projects to run side by side.
3. Start the project's configured services together. Include a local email inbox for testing sign-ups and password resets. Rebuild a disposable database from migrations and seeds after confirming the reset target.

### Studio · local and hosted

- **Edit records.** Search, filter, sort and page through rows. Insert, duplicate, edit inline or in a form, and delete records. Provide typed inputs, related-record pickers and explicit choices for nulls and defaults. Import CSV with a preview and export filtered results.
- **Review changes.** [Queue multiple edits](https://supabase.com/changelog/42460-queue-table-inserts-edits-and-deletes-on-the-table-editor), show before and after values, then discard or save the batch in one transaction. Flag stale rows and validation errors without losing drafts. Require a stable row identifier for updates and deletes. Enforce permissions on the server and confirm destructive changes.
- **Design schemas.** Visualize relationships and manage tables, columns, keys, constraints, indexes, views, functions and triggers. Preview generated SQL and capture changes in versioned migrations.
- **Run SQL.** Provide completion, saved queries, history, result export and query plans. Allow writes for authorized roles. Show security and performance recommendations and let developers test row-level policies as different users.

Test with a Hemocortex example app. Create a record in the app, edit it in Studio and verify the app sees the change after restart. Check that a conflicting edit or denied write leaves the entire batch unchanged. Repeat against a disposable Cloud project.

### From local development to production

- Link a Cloud project, pull its schema, diff local changes, generate migrations and preview pending changes before pushing. Track migration history and detect drift. Keep local test records out of production.
- Create isolated [preview branches](https://supabase.com/docs/guides/deployment/branching) for pull requests with separate credentials and seed data. Run migrations and tests in CI, promote reviewed changes through staging and production, then remove temporary environments.

### Services available locally and online

Track each [Supabase product area](https://supabase.com/docs) against local and hosted releases. Document unsupported operations and engine prerequisites, including SQL, transaction and access-control requirements.

- **Auth and access.** Manage users, invitations, sessions, email templates, passwords, magic links, social sign-in, SSO and MFA. Manage API keys, roles, grants and row-level policies.
- **Data APIs and realtime.** Generate REST and GraphQL APIs, interactive docs and typed clients from the schema. Support database change subscriptions, broadcast messages and presence.
- **Storage.** Manage buckets, files, access policies, signed URLs, resumable uploads and image transformations.
- **Functions and automation.** Develop, test and deploy server-side functions. Manage secrets, webhooks, scheduled jobs, queues, retries and execution logs.
- **Search and extensions.** Support full-text, vector and geospatial queries, embedding workflows and an extension catalog.

## Planned · Vampiric Cloud

Connect an account and project with `vamp cloud login` and `vamp cloud link`. Preview the build and target before `vamp deploy`. Follow the release with status and logs, promote a preview, attach a domain or roll back. Test each operation against a disposable project before enabling real changes.

### Managed Hemocortex

- Provision projects by region and compute size. Manage connection pooling, replicas, scaling, network restrictions, TLS and custom domains.
- Schedule backups, support point-in-time recovery and test restores in isolated projects. Manage upgrades, maintenance windows, pause and resume.
- Manage organizations, team permissions, audit logs, usage, quotas, spending limits and billing. Provide service logs, metrics, slow-query reports, alerts and log drains.
- Expose project management through the dashboard, CLI and management API for automated provisioning and configuration.
