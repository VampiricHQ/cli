# Vamp CLI roadmap

**One CLI for all your Blood, Vampiric, and Hemocortex journeys.**

We want `vamp` to be the [Vite+](https://viteplus.dev/guide/) of the Blood ecosystem. Start with a plain Blood library, a Hemocortex database or a Vampiric Web app. The CLI ships independently. See the [CLI guide](README.md) for what's available in the published release and the source build.

## The workflow we're building

**Vamp CLI owns the workflow. Each product owns its behavior.** Put commands, generators and extension setup in this repository. Call the same product interfaces that other clients use so the rules stay consistent.

1. **Choose Blood.** Install versions side by side, set a global default or pin a project. A library should need neither Web nor a Cloud account.
2. **Build with Vampiric Web.** Create an app, generate features, add extensions, run tests and package a release with `vamp`. [Web](https://github.com/VampiricHQ/web) defines the app conventions and runs the application.
3. **Work with Hemocortex.** Start a local database, open `vamp db studio` and review schema changes. The CLI launches the tools. [Hemocortex](https://github.com/VampiricHQ/hemocortex) owns the engine, transactions and shared Studio editor.
4. **Deploy to Vampiric Cloud.** The goal is to sign in, preview the target, submit a build and follow its status from `vamp`. Cloud authorizes the request, runs the deployment, records its status and handles recovery and rollback. A local dry run checks the build plan only. It cannot verify a remote project or deployment.

### Architecture checks for existing and new features

Review every command family, including completed roadmap items. Fix gaps in the owning component, add regression tests and record the tested versions and results. Keep these checks open until the existing workflows have been verified.

- [ ] **Independent operation.** Run a packaged Web app without `vamp` installed and use Hemocortex independently. On a disposable Cloud project, disconnect the CLI after submission and verify the release completes with matching API and dashboard status.
- [x] **Version compatibility.** Check Blood, Web, Hemocortex and extension versions together where applicable. Respect project pins and lockfiles over global defaults, including in child processes. Explain conflicts before changing files.
- [x] **Automation for agents and CI.** Exercise the available command families without a terminal. Verify explicit inputs, JSON on request, separate diagnostics and predictable exits. Test refusal of missing input and terminal-only workflows. The [inventory](docs/architecture.md) lists the interactive and protocol exceptions.
- [ ] **Local and Cloud parity.** Run shared operations against equivalent fixtures and compare results, errors and persisted changes. Test denied access and project isolation in Cloud. Document intentional differences.

## Released in [0.0.19](https://github.com/VampiricHQ/cli/releases/tag/v0.0.19)

- [x] Make automatic per-page enhancement the wizard and `--yes` default. Apply it to static and full-stack modes when no frontend flag is selected. Preserve the explicit HTML, Preact and original Blood client profiles.
- [x] Generate a Hemocortex blog with an archive toggle and script-free articles. Support `--islands` with Hemocortex in both modes.
- [x] Discover conventional Blood components, check the owning view and focused test, and ship verified Blood Web hosts with the MIT license.
- [x] Pin Web builds to Blood 0.0.24, including staged dependencies, and check the updated Web sources against a freshly generated application.
- [x] Publish the matching Web and CLI distribution and update the public installer. Installed mobile apps remain deferred on the [Web roadmap](https://github.com/VampiricHQ/web/blob/main/ROADMAP.md).

## Verification log · Linux x64 development build

See the [command inventory](docs/architecture.md) for ownership, compatibility and automation across each command and generator.

These checks used isolated project directories with Blood 0.0.24. The published archive and the development build both report 0.0.19. Blood management, managed database services, SQLite reset, schema commands, route pagination and deployment planning are developments after the release. Use `vamp commands --json` to check the installed command set.

| Checkpoint | Result and evidence |
| --- | --- |
| Command discovery and automation | The [executable test](dev/framework/test/command_contract_tests.blood) checked help for all 124 paths, including 33 generator spellings, in an empty directory with an empty tool search path. Help drops private arguments. JSON project creation works before or after the command. All 49 earlier targeted checks passed. |
| Route pagination | Added `vamp routes --offset N` after a 108-route app exposed the 100-result cap. The [108-route regression](inspect_tests.blood) passed, including filtered pages and an oversized offset. Two real CLI calls returned all four routes in a generated app, without overlap. |
| Blood and plain packages | Passed the [two-version test](dev/framework/test/blood_manager_smoke_tests.blood) with 0.0.24 and 0.0.28. Both libraries passed checks, lint, tests and frozen CI under the opposite shell selection. Executables built and ran. Changing the managed default preserved the project pin. Retirement and restoration both passed. |
| Interrupted and concurrent installation | The [live install test](dev/framework/test/blood_install_smoke_tests.blood) interrupted a 0.0.28 download in a temporary home, then completed two competing installs and reused the result offline. The 0.0.24 default still built and tested the library after each phase. The pin and shell profile stayed unchanged. |
| Web compatibility | Matched Web and Server 0.0.19 passed. Mismatched pins failed before compilation or asset edits. The [jobs tests](jobs_tests.blood) also cover the paired 0.0.18 worker interface, mixed versions and missing libraries. The executable passed 89 headless invocations across jobs, credentials, database commands and related workflows. |
| Generators and extensions | Created a JSON API project, applied a data generator with the same result as its preview, inspected the generated type and destroyed it. Incompatible libraries blocked generation, destruction, expansion, plugin execution and extension setup. The [workflow regressions](generate/workflow_compatibility_tests.blood) check that prompts and writes are skipped. |
| Extensions and plugins | Four plugin checks and ten PostgreSQL extension checks passed. Plugin execution now builds with the reviewed lockfile. Reinstalling an extension to repair missing starters checks its existing lock instead of resolving a new version. |
| Workflow regressions | All 184 native generator, add, DaisyUI, setup, expansion and plugin tests passed with no skips. The separate executable smoke suite passed 7/7 with real project creation and HTTP requests. |
| Jobs | The [standalone worker test](dev/framework/test/jobs_smoke_tests.blood) passed for paired 0.0.18 and 0.0.19 manifests. It checks the explicit settings list, unlisted names, private failure output and mixed versions. |
| Local Hemocortex | The [service test](dev/framework/test/db_service_smoke_tests.blood) passed with two simultaneous projects, automatic Studio attachment, a rejected stale batch, private logs and persisted edits after restart. Nightwire applied four migrations, then zero on reopening. |
| App and database together | The [development server test](dev/framework/test/dev_database_smoke_tests.blood) passed against real Studio. A busy Web port, missing database and incompatible provider stopped before compilation. A Web process received the loopback address. Startup failure and normal shutdown stopped only the new listener and preserved an existing one. All 35 server, service, demo and command checks passed with no skips. Frozen check and lint passed. |
| SQLite reset | Three unit tests and the [executable reset test](dev/framework/test/db_reset_smoke_tests.blood) passed. The test applied migrations and seeds to a fresh database, replaced an existing one and checked the retained copy byte for byte. Cancellation, wrong confirmation, aliases, locks, journals and failed migration or seed left the original intact. |
| Static sites and browsers | Generated the automatic and HTML starters. The automatic blog exported three pages and six files with a script only on the archive. The HTML blog exported three pages and four files. Ten browser, SEO, Studio and offline upgrade cases passed. |
| Distribution and independent runtime | Extracted and relocated the archive, created an app, moved its native release and served the app without Blood or Vamp on PATH. Installation, repeated installation, rollback and damaged-bundle refusal passed in a temporary home. These checks predate later source changes. |
| Public guide | Updated the CLI reference and starter commands. Both site test engines passed 47/47 on the 0.0.18 site and the isolated 0.0.19 guide update. The new copy passed frozen check and lint and exported 66 pages and 17,856 files with the extracted CLI. This verifies the build only. |
| Web runtime refresh | Verified the [factory fingerprint](factory.blood) first on Web `b8e19a4`, then on the final `09eb73f`. The [factory tests](factory_tests.blood) and command contract passed 3/3. A fresh `--json new` publication built three pages and six files with the original lock digest. The local deployment plan identified the static output and reported no remote activity. |
| Toolchain targets | All three native Wasm smoke tests passed. The probe linked and passed binary inspection, rejected a missing linker and executed on Linux x64. Generated behavior and published assets ran in Wasmtime 51. Invalid bindings, ABI or linker inputs left working output intact. |
| Bundled sources | All four Blood verification tools passed. The generated app templates, browser module and reviewed extension setup scripts matched their sources. The bundled tap script, DOM host and MIT license matched Blood Web revision `6c5bf35` byte for byte. |
| Local Cloud integration | A disposable Hemocortex-backed Cloud editor passed schema review, changed-file refusal, apply, replay, current-state detection and schema conflict checks. A different project and a revoked key were denied. Each request used a fresh CLI process and no key appeared in output. This checked schema changes only. |
| Standalone Studio parity | The [same schema fixture](dev/framework/test/schema_deployment_smoke_tests.blood) passed with a local development Studio. Review, apply, replay, current state and failures matched the local Cloud service. Studio refused the sign-in key, another project and a grant from before restart. The CLI schema tests and Hemocortex parser tests passed alongside this exercise, 4/4. |
| Shared validation | Removed the duplicate schema rules from the CLI. The [Hemocortex schema reader](dev/framework/hc_schema/README.md) now checks local files, type generation and uploads. Rebuilt the CLI and repeated both host tests successfully. The upload preserves the original bytes for approval. |
| Schema pull and drift | All 14 command and schema checks passed with the new Studio development build. The [standalone test](dev/framework/test/schema_deployment_smoke_tests.blood) pulled a baseline, applied a change and reported drift without printing definitions. A new grant matched the saved schema after restart. An expired grant and another project were refused. Frozen check and lint passed. |
| Cloud schema round trip | The Hemocortex team verified a disposable Cloud instance on Web 0.0.19. A two-table Studio export matched the fresh Cloud download byte for byte after review and apply. Drift returned exit 1 without definitions. Cross-project access, revoked readers, pushes by readers and pulls by deployment keys were all refused. |
| Demo applications | The [archive test](generate/examples_live_tests.blood) passed first on the development build and again on the extracted 0.0.19 candidate with the final pins from `5f516e8`. Nightwire, Coven and Fangmates matched their previews, passed frozen boot checks, applied four migrations and then zero on repeat, exposed the expected routes and kept local edits. |
| Release candidate | Matched the Linux x64 archive SHA-256 to `088f4c8d646f1cbfd4e5e01b6a1104b71c2f22e42e2a49e6e2c0974a465f24c1` and checked the extracted version. The source packager now allows twenty minutes for a cold build after the previous ten-minute limit expired. Its wrapper passed check, lint and the native test. |
| Published installer | The release team confirmed a clean public installation and upgrade from 0.0.18. The published archive and checksum file matched the reviewed files byte for byte. Moved the extraction to a new path, created a new default publication and built three pages and six files. The public executable lists 114 paths including previews. The development executable lists 124. |
| Development archive | The [relocation test](dev/framework/test/distribution_smoke_tests.blood) passed 1/1 under the revised limit. It verified the archive, rejected an altered copy and checked both license notices. The relocated launcher found offline help, created an app, checked, tested and packaged it, then rejected incompatible Web libraries. The final development package passed verification and its extracted command registry matched all 124 paths. |
| Development checks | The first native run had 553 passes and two opt-in skips. The separate Hemocortex adapter installation passed. A later snapshot exposed a stale command assertion and an interrupted nested compiler build. Both corrected tests passed. The [two-app test](generate/acceptance_tests.blood) verified the compiler-guided rename, forward migration, generated tests and preservation of local edits, with matching results across both fresh apps. |
| Final integration · 2026-12-31 | **588/588 passed** with zero failures, skips or refusals. The isolated workspace matched CLI `4763da9`. The frozen native run covered `vamp/`, `publication/`, `distribution/` and `hc_schema/` together, including the fresh publication factory check, live Hemocortex adapter install, all three pinned demos and the two-app rename. |

### Release checks

Use the [source build](README.md#build-from-source) and [distribution checks](dev/tools/package_cli/README.md) with matching Web, Server and Studio sources. Keep the release candidate separate from further development.

- [x] Verify the frozen build, lint, native CLI tests, bundled template and host bytes, release archive and extracted launcher.
- [x] Generate both automatic and explicit HTML starters. Check SEO results, page budgets, browser transfers, operation without scripts and preservation of data across an offline upgrade.
- [x] Rehearse installation and rollback from a disposable home.
- [x] After publication, compare the installer download with the reviewed archive, then repeat the relocation and new-app checks.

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

## In development · Blood toolchains

The [source commands](README.md#manage-blood-toolchains) use the installed Blood launcher. A library needs neither a Web entry point nor Cloud credentials.

- [x] List local installations and explain the compiler selected by the shell, project or launcher. Report a refused pin before starting a build.
- [x] Install an exact release through Blood, verify the reported compiler version and reuse it offline. Leave the default in place.
- [x] Set the default for Blood’s managed launcher with `vamp blood default VERSION`. Verify the new selection without changing startup files or project pins.
- [x] Run `doctor`, `check`, `lint`, `test` and `ci` in a plain Blood library. Build executable packages with a declared entry. Forward each selected pin to the compiler and test subprocesses.
- [x] Print a shell export with `vamp blood use VERSION`. Write a project pin with `vamp blood pin VERSION`. Detect member conflicts before changing a workspace.
- [x] Retire an unused compiler with `vamp blood remove VERSION`. Preserve a rollback copy and protect the current project, shell, launcher and default.
- [x] Provision both compilers from an empty temporary home on Linux x64. Reject an unavailable version, disable downloads, run the two-version smoke test and verify restoration.
- [x] Interrupt an upgrade and run concurrent installations in a disposable home. Verify that the previous compiler still builds the library and runs its tests.
- [ ] Repeat the [two-version smoke test](dev/framework/test/blood_manager_smoke_tests.blood) on every supported CI host.

## In development · Hemocortex Studio

[`vamp db studio`](README.md#open-hemocortex-studio) runs a project database in the foreground or attaches to a compatible loopback server. Aim for feature parity with [Supabase local development](https://supabase.com/docs/guides/local-development) and the [hosted platform](https://supabase.com/docs/guides/platform). Use the same Studio interface locally and online, with the project, environment and active role always visible.

### Local development

- [x] Start the project's database with `vamp db start`. Use the bundled Studio server on loopback. Return the `hc://` address for `--database`, keep each project's data separate and preserve it across `vamp db stop` and restart.
- [x] Check the listener identity with `vamp db health` and attach Studio without reopening the journal. Keep backend mode independent. Exercise [two projects and a restart](dev/framework/test/db_service_smoke_tests.blood).
- [x] Show bounded startup and shutdown history with `vamp db logs`. Keep private Studio links and application data out of the log.
- [x] Start the development app and its prepared Hemocortex database together with `vamp dev --with-db`. If a Web port is occupied, report the service. Stop only the database listener started by this invocation.
- [ ] Include an offline email inbox and test sign-up and reset messages without sending them externally.
  Web 0.0.19 records outbound messages in memory for one worker. An offline inbox needs a local delivery interface and app hooks for sign-up and password reset. The current mail preview uses fictional messages.
- [x] Rebuild the disposable SQLite test database from migrations and seeds. Preview the target and require its exact path to confirm. Keep the previous database. Hemocortex requires its own coordinated reset for the database, head and journal.

### Studio · local and hosted

- **Edit records.** Search, filter, sort and page through rows. Insert, duplicate, edit inline or in a form, and delete records. Provide typed inputs, related-record pickers and explicit choices for nulls and defaults. Import CSV with a preview and export filtered results.
- **Review changes.** [Queue multiple edits](https://supabase.com/changelog/42460-queue-table-inserts-edits-and-deletes-on-the-table-editor), show before and after values, then discard or save the batch in one transaction. Flag stale rows and validation errors without losing drafts. Require a stable row identifier for updates and deletes. Enforce permissions on the server and confirm destructive changes.
- **Design schemas.** Visualize relationships and manage tables, columns, keys, constraints, indexes, views, functions and triggers. Preview generated SQL and capture changes in versioned migrations.
- **Run SQL.** Provide completion, saved queries, history, result export and query plans. Allow writes for authorized roles. Show security and performance recommendations and let developers test row-level policies as different users.

Test with a Hemocortex example app. Create a record in the app, edit it in Studio and verify the app sees the change after restart. Check that a conflicting edit or denied write leaves the entire batch unchanged. Repeat against a disposable Cloud project.

### From local development to production

- [x] Check a backend schema locally and preview additions against a disposable Cloud backend with `vamp db schema push`. Require an explicit review code to apply. Verify idempotent retries, changed-file refusal, project isolation and revoked access.
- [x] Export backend schema v1 with `vamp db schema pull`. Compare ordered table and column definitions with `--check PATH`. Exclude rows and keep definitions out of drift diagnostics.
- [ ] Extend comparison to keys and indexes when the shared schema format supports them. Test changes to both independently.
- Link a Cloud project, pull its schema, diff local changes, generate migrations and preview pending changes before pushing. Track migration history and detect drift. Keep local test records out of production.
- Create isolated [preview branches](https://supabase.com/docs/guides/deployment/branching) for pull requests with separate credentials and seed data. Run migrations and tests in CI, promote reviewed changes through staging and production, then remove temporary environments.

### Services available locally and online

Track each [Supabase product area](https://supabase.com/docs) against local and hosted releases. Document unsupported operations and engine prerequisites, including SQL, transaction and access-control requirements.

- **Auth and access.** Manage users, invitations, sessions, email templates, passwords, magic links, social sign-in, SSO and MFA. Manage API keys, roles, grants and row-level policies.
- **Data APIs and realtime.** Generate REST and GraphQL APIs, interactive docs and typed clients from the schema. Support database change subscriptions, broadcast messages and presence.
- **Storage.** Manage buckets, files, access policies, signed URLs, resumable uploads and image transformations.
- **Functions and automation.** Develop, test and deploy server-side functions. Manage secrets, webhooks, scheduled jobs, queues, retries and execution logs.
- **Search and extensions.** Support full-text, vector and geospatial queries, embedding workflows and an extension catalog.

## In development · Vampiric Cloud

- [x] [Preview a local build](README.md#preview-a-deployment) with `vamp deploy --dry-run --project garden`. Report the requested environment, build inputs, lock digest, command and output for static, native and mixed apps. Keep the remote project explicitly unverified.
- [ ] Connect an account with `vamp cloud login` and `vamp cloud whoami`. Test cancellation, expiry, revoked access and logout with a disposable account. Check that diagnostics and JSON never contain credentials.
- [ ] Link a disposable project with `vamp cloud link`. Compare the project and role returned by the service with the plan. Refuse a different target, denied role or stale lock before uploading anything.
- [ ] Build and deploy an isolated preview. Follow status and logs, exercise a failed health check and verify the last healthy deployment stays reachable. Retrying a deployment must not duplicate migrations or services.
- [ ] Promote the reviewed artifact to staging, then production. Test domain ownership, certificate readiness and rollback separately. Destroy the disposable preview and verify removal of its credentials and data.

Keep hosted actions disabled until the corresponding service and disposable-project tests are available.

### Managed Hemocortex

- Provision projects by region and compute size. Manage connection pooling, replicas, scaling, network restrictions, TLS and custom domains.
- Schedule backups, support point-in-time recovery and test restores in isolated projects. Manage upgrades, maintenance windows, pause and resume.
- Manage organizations, team permissions, audit logs, usage, quotas, spending limits and billing. Provide service logs, metrics, slow-query reports, alerts and log drains.
- Expose project management through the dashboard, CLI and management API for automated provisioning and configuration.
