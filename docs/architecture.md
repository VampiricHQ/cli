# CLI command coverage

This inventory follows the [registry](../commands.blood) into [dispatch](../main.blood). Run `vamp commands --json` on the executable you plan to use. The development tree includes commands that the public archive may lack. The [roadmap log](../ROADMAP.md#verification-log--linux-x64-development-build) distinguishes executable checks from plans.

## Command families

| Paths after `vamp` | Responsibility and checks |
| --- | --- |
| `help`, `commands`, `version`, `docs`, `docs serve`, `explain` | The CLI owns discovery, offline topics and diagnostic guidance. The [executable test](../dev/framework/test/command_contract_tests.blood) resolves each registered help page in an empty directory with no compiler on PATH. Documentation over MCP uses JSON-RPC on stdio. |
| `run`, `bench`, `profile`, `map`, `show`, `pkg`, `guide`, `rewrite`, `toolchain`, `blood new`, `blood check`, `blood test`, `blood lint`, `blood build` | Native Blood commands inherit the terminal and use project compiler selection. Blood owns their options, output and exit codes. |
| `blood`, `blood list`, `blood current`, `blood install`, `blood default`, `blood use`, `blood pin`, `blood remove` | Blood provides installation and compiler selection. The CLI manages local pins, prints a shell export and retains removed versions for rollback. The [offline test](../dev/framework/test/blood_manager_smoke_tests.blood) exercises two compilers in an isolated home. |
| `doctor`, `targets`, `check`, `lint`, `test`, `ci`, `build` | The CLI selects the project and forwards its Blood version. Plain libraries can run checks and tests. Executables require an entry. Web handles application conventions and the CLI packages compiled outputs. Test a moved native release with neither tool on PATH. |
| `new`, `destroy`, `expand`, `add`, `plugin`, `settings` | CLI templates, receipts, extension installation and preferences belong here. Preview edits and preserve local changes on conflict. Reuse the lockfile when repairing starters. Web supplies the runtime, extensions supply their APIs and the compiled app supplies plugin results. See the [workflow tests](../generate/workflow_compatibility_tests.blood). |
| `install`, `update`, `web update`, `app update` | The CLI verifies bundles and manages the launcher, project runtime and template. Upgrade paths must still identify older projects. Test [relocation](../dev/framework/test/distribution_smoke_tests.blood) and [offline upgrade](../dev/framework/test/publication_upgrade_smoke_tests.blood) separately. |
| `about`, `context`, `routes`, `api schema`, `initializers`, `middleware`, `locales check`, `stats` | Inspect the project's declarations and compiler output. Web defines routing, middleware and API contracts. For long route lists repeat the same filters with increasing `--offset` and a limit of at most 100. |
| `server`, `dev`, `preview`, `assets build`, `assets clean`, `test system`, `seo audit`, `lighthouse` | The CLI supervises the app or static preview, publishes assets and drives browser checks. The Web runtime serves requests. Check compatibility before local builds and preserve the last successful output on failure. An explicit audit origin can run without an app. |
| `credentials check`, `credentials edit`, `tasks`, `runner`, `console`, `dbconsole` | The CLI checks the selected environment and invokes the app or local database client. The app defines task arguments and permissions. Use credential checks and explicit task calls for automation. Editors and consoles require terminals. |
| `jobs list`, `jobs retry`, `jobs tick`, `jobs work`, `mail preview` | The compiled worker owns schedules, retries and mail effects. Use `--once` for a bounded worker. [Worker tests](../dev/framework/test/jobs_smoke_tests.blood) exercise the two supported version pairs and the settings allowlist. Mail preview renders a fictional message without delivery. |
| `db create`, `db prepare`, `db migrate`, `db status`, `db seed`, `db fixtures load`, `db verify`, `db rollback`, `db schema dump`, `db schema load`, `db reset`, `cache clear` | The app and database driver own migrations, storage and transactions. The CLI selects the writer, plans compensation and coordinates files. [Reset](../dev/framework/test/db_reset_smoke_tests.blood) requires the exact disposable SQLite path. Loading a snapshot requires an absent target. |
| `db start`, `db health`, `db logs`, `db stop`, `db studio` | The CLI starts or attaches to the project listener. Hemocortex owns the journal, protocol, database and editor. [Service tests](../dev/framework/test/db_service_smoke_tests.blood) cover independent projects, stale writes and restart. [Development server tests](../dev/framework/test/dev_database_smoke_tests.blood) check listener ownership with `dev --with-db`. MCP uses its own stdio protocol. |
| `db schema check`, `db schema types`, `db schema pull`, `db schema push` | Hemocortex parses the file. The CLI can check or render types offline. Pull verifies the project and can check for drift without printing definitions. Only the destination can authorize and commit changes. [Standalone Studio](../dev/framework/test/schema_deployment_smoke_tests.blood) issues process-scoped grants. Cloud grants are project-scoped and revocable. Applying changes requires review of the exact bytes. |
| `deploy`, `cloud deploy`, `cloud`, `cloud login`, `cloud logout`, `cloud whoami`, `cloud link`, `cloud status`, `cloud logs`, `cloud domains add`, `cloud promote`, `cloud rollback` | Discovery and [offline planning](../deploy_plan_tests.blood) work locally. Remote actions return `VAMP_COMING_SOON` with exit 1. Cloud must supply account, project and release APIs before the CLI can exercise detached builds, health checks and rollback. A schema grant cannot submit an app release. |

## Generators

The CLI owns every generator below, including aliases. Preview files, compare the applied changes, compile a fresh application and check the generated tests. Keep project conventions and runtime behavior in Web. A generator for a client, integration or workflow does not establish a hosted service.

| Area | Paths after `vamp` |
| --- | --- |
| HTTP and rendering | `generate action`, `generate api`, `generate controller`, `generate helper`, `generate page`, `generate resource`, `generate route`, `generate scaffold`, `generate view` |
| Data and tests | `generate data`, `generate field`, `generate fixture`, `generate migration`, `generate model`, `generate test` |
| Access and content | `generate authentication`, `generate policy`, `generate rich_text`, `generate storage`, `generate variants` |
| Clients and events | `generate behavior`, `generate channel`, `generate client`, `generate mobile`, `generate stream` |
| Work and messages | `generate job`, `generate mailbox`, `generate mailer`, `generate schedule`, `generate task`, `generate workflow` |
| Composition | `generate engine`, `generate plugin` |

## Automation and compatibility

Use explicit inputs such as `new NAME --yes`, a named profile or a reviewed dry run. With `--json`, read a single versioned response from stdout. Check the exit status before following any suggested commands. Success exits 0, operational failure 1, invalid input 2 and a conflict 3. Long-running commands return the final response on exit. Omit `--json` with MCP. Credentials, job arguments and session links do not belong in captured diagnostics.

The source CLI targets Blood 0.0.24 and Web and Server 0.0.19. Jobs alone also accept the matching 0.0.18 pair. For other Blood packages, inspect the project or workspace pin independently of Web. Test a conflicting shell version, mismatched libraries and a missing compiler before changing files. Record the actual test host and unverified targets in the roadmap.
