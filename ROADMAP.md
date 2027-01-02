# Vamp CLI roadmap

**Take a Blood project from an empty directory or a fresh clone to a release someone else can run, debug and upgrade.**

Completed and implemented features live in **[FEATURES.md](FEATURES.md)**. This roadmap lists only remaining open items, future proposals and the external blockers gating them. Run `vamp --version` to check an installation and `vamp commands --json` for the exact command catalog of your build.

[CLI guide](README.md) · [Implemented features](FEATURES.md) · [Command inventory](docs/architecture.md) · [Hemocortex Studio](#in-development--hemocortex-studio) · [Vampiric Cloud](#in-development--vampiric-cloud)

## The workflow we're building

Completed milestones 1–8 and 10 and all their verified features are recorded in [FEATURES.md](FEATURES.md). Milestone 9's private managed workflow, offline verification, local rehearsal and Canvas publication are complete; source-built artifact admission and public hosted acceptance remain open below.

## Support the VampiricHQ ecosystem

**Vamp CLI owns the workflow. Each product owns its behavior.** Completed ecosystem milestones (5–8 and 10) are in [FEATURES.md](FEATURES.md); remaining Cloud deployment items are in section 9 below.

### 9. Plan and operate Vampiric Cloud deployments

- [ ] **Deploy from source.** Build a fresh commit from an approved repository and pin the resulting artifact to a managed release. Exercise the workflow separately for Blood Web and Vampiric Web with each project's own toolchain and lockfile.
- [ ] **Complete hosted acceptance.** Promote a source-built release through an approved hosted project with externally reachable HTTPS. Confirm DNS ownership, certificate readiness, traffic during failure, rollback and final cleanup. See the [service checks](#in-development--vampiric-cloud).

The Cloud hosting pilot is published in its own workspace. Before changing the CLI's deployed contract, run these checks against a pinned Cloud server build. Verify service selections, proposed price and cost allocations, and linked Storage access independently of the existing managed API. Revoking a Storage link must preserve the stored assets. Keep the production DNS and HTTPS gate open until a hosted rehearsal confirms it.

**Milestone 9 handoff · 2027-01-01** — The pinned private deployment workflow and source approval are verified. The next steps are:

1. Recheck the GitHub installation, repository and approved branch when Cloud accepts and executes a build. Cancel work when access is revoked or the approval is superseded.
2. Queue approved source in Cloud and run it in an isolated build worker. Persist job identity, status and bounded events so Vamp can disconnect and resume tracking the same build. Test retries, timeouts and stale completions.
3. Verify the resulting artifacts independently, bind them to the source commit and admit them to the managed release queue. Exercise deploy, failure recovery, promotion and rollback for both Blood Web and Vampiric Web.
4. Repeat on an authorized public test deployment. Verify custom-domain ownership, trusted HTTPS, recovery while the previous release is serving, and cleanup of the disposable environment.

One CLI follow-up is tracked under Hemocortex Studio: [schema comparison](#from-local-development-to-production) still needs separate key and index checks once the shared schema format supports them.

## In development · Hemocortex Studio

Completed Hemocortex Studio features are listed in [FEATURES.md](FEATURES.md#in-development--hemocortex-studio). Future Studio proposals and the remaining schema comparison item follow.

### Studio · local and hosted

- **Edit records.** Search, filter, sort and page through rows. Insert, duplicate, edit inline or in a form, and delete records. Provide typed inputs, related-record pickers and explicit choices for nulls and defaults. Import CSV with a preview and export filtered results.
- **Review changes.** [Queue multiple edits](https://supabase.com/changelog/42460-queue-table-inserts-edits-and-deletes-on-the-table-editor), show before and after values, then discard or save the batch in one transaction. Flag stale rows and validation errors without losing drafts. Require a stable row identifier for updates and deletes. Enforce permissions on the server and confirm destructive changes.
- **Design schemas.** Visualize relationships and manage tables, columns, keys, constraints, indexes, views, functions and triggers. Preview generated SQL and capture changes in versioned migrations.
- **Run SQL.** Provide completion, saved queries, history, result export and query plans. Allow writes for authorized roles. Show security and performance recommendations and let developers test row-level policies as different users.

Test with a Hemocortex example app. Create a record in the app, edit it in Studio and verify the app sees the change after restart. Check that a conflicting edit or denied write leaves the entire batch unchanged. Repeat against a disposable Cloud project.

### From local development to production

- [ ] Extend comparison to keys and indexes when the shared schema format supports them. Test changes to both independently.
- Create isolated [preview branches](https://supabase.com/docs/guides/deployment/branching) for pull requests with separate credentials and seed data. Run migrations and tests in CI, promote reviewed changes through staging and production, then remove temporary environments.

### Proposed services and parity checks

Use the [Supabase product areas](https://supabase.com/docs) as a checklist for future integrations. Track local and hosted availability separately. Expose each operation through Vamp only when its owner supports it. Document engine prerequisites and unsupported operations.

- **Auth and access.** Manage users, invitations, sessions, email templates, passwords, magic links, social sign-in, SSO and MFA. Manage API keys, roles, grants and row-level policies.
- **Data APIs and realtime.** Generate REST and GraphQL APIs, interactive docs and typed clients from the schema. Support database change subscriptions, broadcast messages and presence.
- **Storage.** Manage buckets, files, access policies, signed URLs, resumable uploads and image transformations.
- **Functions and automation.** Develop, test and deploy server-side functions. Manage secrets, webhooks, scheduled jobs, queues, retries and execution logs.
- **Search and extensions.** Support full-text, vector and geospatial queries, embedding workflows and an extension catalog.

## In development · Vampiric Cloud

Public DNS, externally reachable production hosting and source-built artifact admission remain open. Completed Cloud, Canvas and hosted app command items are in [FEATURES.md](FEATURES.md); remaining Managed Hemocortex proposals follow below.

- [ ] Build from an approved repository and repeat the workflow against an authorized public deployment, including live domain ownership, TLS and rollback.

### Managed Hemocortex

- Provision projects by region and compute size. Manage connection pooling, replicas, scaling, network restrictions, TLS and custom domains.
- Schedule backups, support point-in-time recovery and test restores in isolated projects. Manage upgrades, maintenance windows, pause and resume.
- Manage organizations, team permissions, audit logs, usage, quotas, spending limits and billing. Provide service logs, metrics, slow-query reports, alerts and log drains.
- Expose project management through the dashboard, CLI and management API for automated provisioning and configuration.

