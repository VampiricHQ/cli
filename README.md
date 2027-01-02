<img src="https://raw.githubusercontent.com/VampiricHQ/cli/main/vampiric-cli-animated.svg" width="88" alt="">

# Vamp CLI

[Website](https://vampiric.dev/cli/) · [Install Vamp CLI](https://vampiric.dev/cli/#install) · [Command reference](https://vampiric.dev/docs/cli/)

**Vamp CLI is the standalone command-line toolkit for the Blood and Vampiric ecosystems.** This repository owns the `vamp` executable, its commands, generators and releases. [Vampiric Web](https://github.com/VampiricHQ/web) is the web framework. Building a Web app is one of the things you can do with Vamp.

Our ambition is to make Vamp CLI **the [Vite+](https://viteplus.dev/guide/) of the Blood ecosystem**. We want one command to take you from choosing a Blood version to creating, testing, building and deploying a project. Blood version management should work in any Blood project, even one that doesn’t use Web.

**Vamp CLI 0.0.24** creates and runs Web apps, installs extensions, opens Hemocortex Studio, runs tests and builds release packages.

Vamp CLI 0.0.24 also [manages Blood versions](#manage-blood-toolchains), [starts local database services](#open-hemocortex-studio), [reviews backend schemas](#check-a-hemocortex-backend-schema) and [previews deployments](#preview-a-deployment). Check `vamp commands --json` for the options in your build.

**Development builds** also [connect existing apps to Hemocortex](#set-up-an-existing-app), [set up Blood projects](#set-up-a-blood-project), [generate complete features](docs/features.md), [test account email](docs/offline-mail.md) and [rehearse Cloud releases](#connect-a-local-cloud-editor).

For distribution and maintenance, development builds can [publish a library](docs/pkg-publish.md), [ship a project tool](docs/tools.md), [rehearse a Web release](docs/release-rehearsal.md) and [review an app upgrade](docs/upgrade.md).

**[Hemocortex Studio](#open-hemocortex-studio)** — Run `vamp db studio` to open a local Hemocortex database in your browser. Edit records and connect your app to the same server.

**[Static sites](STATIC.md)** — Build a static blog from Hemocortex or a
local JSON feed. The unmodified starter can use the built-in renderer on the
first build. Custom Blood exporters compile locally. Run `vamp preview` to
inspect the generated site.

[Download for Linux x64](https://github.com/VampiricHQ/cli/releases/latest) · [Features](FEATURES.md) · [Roadmap](ROADMAP.md) · [Web documentation](https://vampiric.dev/docs/)

## Run Blood commands

From a Blood package or workspace, use `vamp check`, `vamp lint`, `vamp test` and `vamp build`. These commands keep Vamp diagnostics and options. For example, `vamp test -k login` filters tests. In a Web app, `vamp dev` starts the development server.

Run Blood directly through Vamp with `map`, `show`, `guide`, `rewrite` and `toolchain`. For overlapping commands use `vamp blood new`, `vamp blood check`, `vamp blood lint`, `vamp blood test` or `vamp blood build`. These use the project pin, Blood output (including native JSON) and its exit code. Use `-h` for Blood options.

The 0.0.24 archive forwards `run`, `bench`, `profile` and `pkg` directly to Blood. Development builds add Vamp workflows at these paths. Use `vamp blood run`, `vamp blood bench`, `vamp blood profile` or `vamp blood pkg` for the original compiler interface. Package commands without a Vamp workflow, such as `vamp pkg fetch`, still go straight to Blood.

```sh
vamp blood new hello
cd hello
vamp test
vamp run -- --help
vamp blood test --engine native
vamp map
```

## Install for your user

On Linux x86-64, install the latest release without sudo.

```sh
curl -fsSL https://vampiric.dev/cli/install.sh | bash
```

The [script](https://github.com/VampiricHQ/vampiric.dev/blob/main/site/install.sh) checks the archive against the release checksum, runs the bundled installer and prints the installed version. If it adds `~/.local/bin` to your Bash, Zsh or Fish configuration, open a new terminal. To skip shell changes, replace `| bash` with `| VAMP_NO_MODIFY_PATH=1 bash`.

### Manual installation

Download [Vamp CLI 0.0.24 for Linux x64](https://github.com/VampiricHQ/cli/releases/download/v0.0.24/vamp-0.0.24-linux-x64.tar)
and [SHA256SUMS](https://github.com/VampiricHQ/cli/releases/download/v0.0.24/SHA256SUMS)
into the same directory. The bundle includes `bin/vamp` and `bin/hc_studio`.
From that directory, run the following commands.

```sh
sha256sum -c SHA256SUMS &&
  mkdir vamp-0.0.24 &&
  tar -xf vamp-0.0.24-linux-x64.tar -C vamp-0.0.24 &&
  ./vamp-0.0.24/bin/vamp install
```

This verifies the manifest and installs Vamp, Hemocortex Studio and the matching
Web and Server libraries under `~/.local/bin/.vamp-releases/`. It creates the
`~/.local/bin/vamp` launcher and prints the backup location when replacing
an existing launcher. You can remove the extracted folder afterward.

If `~/.local/bin` isn't already on PATH, add `export PATH="$HOME/.local/bin:$PATH"`
to your shell profile and open a new terminal. The manual installation leaves
shell profiles alone. In any project or an empty directory, run

```sh
vamp version
vamp db studio
```

**Upgrading from 0.0.3 or 0.0.4?** Run `vamp update --cli-only` to update the launcher
and its bundled libraries. Preview project changes with `vamp web update --dry-run`.

**Breaking change in 0.0.5.** Vampiric Web is in alpha. Move `app/views` to
`app/pages`, `app/controllers` to `app/actions` and `app/models` to `app/data`.
Update paths in your routes, tests and CSS. The updater leaves those files
in place. For apps with an older route registry, [port the controller
registrations](generate/README.md#add-json-output-to-a-controller) before generating new actions.

Choose `vamp generate page` for what a visitor sees, `vamp generate action`
for what happens on a request and `vamp generate data` for how records are
read and saved. The MVC spellings `view`, `controller` and `model` produce the
same files. Use `vamp generate scaffold Post title:str` to generate all three.

In the development build, a [feature recipe](docs/features.md) can include
a policy, job and mailer with the scaffold. Preview the whole change with
`vamp generate feature notify Comment body:str --dry-run`. One receipt
lets you undo the batch while its migrations are pending.

**Upgrading from 0.0.1 or 0.0.2?** Use the installer above once. The older
updater cannot read the new Studio manifest. Put `~/.local/bin` ahead of
any previous extracted bundle on PATH. Check `command -v vamp` and
`vamp version`. For later releases use `vamp update --cli-only`.
To roll back, move the saved launcher back to `~/.local/bin/vamp`. Keep its
previous release directory in place.

Install Blood 0.0.24 for [Vamp CLI 0.0.24](https://github.com/VampiricHQ/cli/blob/v0.0.24/compatibility.blood)
or Blood 0.0.30 for the [development build](#build-from-source).
Then run the [project wizard](#create-an-independent-app) in a terminal.
Vamp selects the installed compiler for Web builds, checks and tests.
It leaves your shell default unchanged and disables automatic installation.

```sh
vamp new journal
```

In **0.0.24**, press Enter four times or run `vamp new journal --yes`
to create a static Hemocortex blog with Studio, daisyUI and
[automatic enhancement](#create-an-independent-app). The first build
needs access to the pinned Hemocortex packages.
The blog loads one small script on the archive and none on home or article
pages. No Wasm tools are needed until you add a Blood island.

## Set up a Blood project

From any directory inside a package or workspace, inspect the checkout first.

```sh
vamp setup --dry-run --json
vamp setup
vamp setup --offline
```

The plan reads the manifests, lockfile and tool locations without running
the compiler, fetching packages or executing project code. Look under
`data.project_setup` for the workspace root, member, entry, exact pin and
missing tools. A library can depend on Vampiric Web without declaring an app
entry. The download list is an upper bound. Only Blood can confirm which
packages its cache already holds.

If `blood` is missing, install the [Blood launcher](https://github.com/anomalyco/blood)
on PATH and run `blood --version`. Review the pin and lock before restoring
an unfamiliar project. For a missing pin use `vamp blood pin VERSION`. To
create a missing lock, review the dependencies and run `blood pkg lock`.
Setup verifies the lock against private copies of the manifests. It rechecks
the original inputs before reporting success. Compare `manifest_sha256`
and `lock_sha256` between runs to detect changes to workspace membership,
manifests or the lockfile. If a manifest changes during restore, review the
new plan and retry. Setup never prepares a database or seeds data.

For offline CI, set `BLOOD_PKG_CACHE` to the absolute path of a populated
cache outside the checkout, or use Blood's default cache. Keep the same
setting for setup, checks, tests and builds. With `--offline` or
`BLOOD_OFFLINE=1`, setup refuses downloads. If Blood identifies a missing
package, `VAMP_SETUP_OFFLINE` points to its line in `package.lock` without
printing the dependency name or repository URL. A successful repeat reports
`restored: true` and an empty `actions` list. Check the top-level `next`
list for the suggested command. A ready checkout suggests `vamp check`.
Missing tools lead to `vamp doctor` after restore.

For a new package, choose a library, executable or two-member workspace.
The Web wizard remains the default without `--blood`.

```sh
vamp new mathlib --blood lib
vamp new greet --blood bin
vamp new orchard --blood workspace
cd orchard/app
vamp setup --offline
vamp run
```

To run a trusted script, use `vamp run tools/report.blood -- today`.
Arguments after `--` belong to the program. For automation, put `--json`
before the separator. Inspect `data.child_status` and the separate output
streams in `data.run`. Use `vamp runner` for registered app operations.

## Follow a change through a workspace

From the `orchard` workspace above, inspect the dependency paths and
check the executable without changing the lockfile.

```sh
vamp pkg info orchard
vamp pkg why orchard_lib --json
vamp workspace --member orchard_lib --json
vamp check --member orchard
vamp test --workspace
vamp build --workspace
```

In a Git checkout, preview `vamp workspace --changed HEAD` and use
`vamp test --workspace --changed --base HEAD` to test changed members
and their consumers. Use `--member NAME` on a tool to select only that
package. See [workspace selection](docs/workspace.md) and
[offline dependency review](docs/pkg-review.md).

For a local Blood executable, preview [native build reuse](docs/workspace.md#preview-and-reuse-native-outputs)
with `vamp build --workspace --reuse --dry-run --json`. Omit `--dry-run` to
check the selected sources, then restore or build the listed binaries.

Run `vamp pkg find html` to look up an exact name in the pinned Blood
guide. [Review a dependency change](docs/pkg-change.md) with `vamp pkg add html`,
`vamp pkg update html` or `vamp pkg remove html`. Check the revisions,
permissions and file changes before repeating the command with
`--apply DIGEST`. To [install a tagged library](docs/pkg-change.md#install-a-tagged-library),
use `--github OWNER/REPO --tag vX.Y.Z`. Vamp pins the resolved commit.

Before tagging a library, [rehearse the release](docs/pkg-rehearse.md) with
`vamp pkg rehearse`. Review committed files and public signature changes,
print Markdown with `--docs`, or pass `--consumer example/consumer_tests.blood`
to test the commit from a fresh Blood package. To [publish a reviewed Git
tag](docs/pkg-publish.md), run the following preview and check the version,
revision and destination before applying the approval digest.

```sh
vamp pkg publish --remote origin --consumer example/consumer_tests.blood
```

For a standalone executable, [package and pin a tool](docs/tools.md) with
`vamp tool package` and `vamp tool install`. Commit `vamp.tools.json` to
restore the same tool in CI. Use `vamp tool update` and `vamp tool rollback`
to change the project pin.

For a repeatable operation, declare [workspace tasks](docs/workspace-tasks.md)
in each package’s `vamp.tasks.json`. Run `vamp tasks` to list them and
`vamp tasks run verify --dry-run --json` to review the order. Omit
`--dry-run` to execute the selected Blood scripts and their prerequisites.

Use [performance baselines](docs/performance.md) to compare the same
benchmark or entry before and after a change. Start with `vamp bench --save before`
or `vamp profile --save before`, then use `--compare before`. For formatting,
`vamp fmt --check` reports when the project compiler lacks a formatter.

## Manage Blood toolchains

Start with a working Blood launcher on `PATH`. The source build uses Blood's
own installer and compiler store. You can run these commands from a library
without a Web entry point, runtime packages or Cloud account.

```sh
vamp blood list
vamp blood install 0.0.30
vamp blood current --json
vamp blood use 0.0.30
export BLOOD_TOOLCHAIN=0.0.30
```

`use` checks the version and prints the export line. Run that line in the
calling shell. To restore normal selection, run `unset BLOOD_TOOLCHAIN`.
To select an installed compiler for the managed launcher, run
`vamp blood default 0.0.30`. Blood updates `~/.blood/bin/blood`. A different
binary earlier on `PATH` still wins. Neither command edits shell startup files.
`current` explains Blood's selection from the environment, project pin or
launcher on `PATH`. An explicit override can hide a project pin. A newer
launcher may refuse an old pin until you explicitly select it.

From a package or workspace, run `vamp blood pin 0.0.30`. The command
updates the root `workspace.blood` or a standalone `package.blood` and
preserves unrelated fields. Resolve conflicting member pins, ambiguous
declarations or a different shell override first. Review changes to
dependencies separately when switching Blood versions. Generated Vampiric
Web projects from the development build require 0.0.30. The
[three catalog examples](#generate-one-of-the-three-database-examples)
keep their own compiler pins.

### Check a plain Blood project

Try the [developer tools walkthrough](docs/developer-tools.md) to replay a
failed CI test in the terminal or JB Blood, search dependency APIs offline,
save a compiler reproducer and generate shell completions.

Run these commands in a Blood library or executable package. A workspace
member uses the workspace pin. Compiler commands prefer that project
selection over the shell or launcher default. In an unpinned package they
use the shell selection or Blood on `PATH`.

```sh
vamp doctor --json
vamp check --lint --json
vamp test --list --json
vamp ci --json
```

CI checks frozen dependencies and requires at least one passing test.
For a library it finishes after tests. For an executable package, it also
builds the declared entry into `tmp/bin/NAME`. Use `vamp build` to compile
just the executable. Web routes, browser probes and release packaging need
a Web application.

For offline CI, provision the exact compilers and package cache first.
Run `vamp blood install VERSION --offline`, check `vamp blood current --json`
and run `blood check --frozen` in each checkout. `BLOOD_OFFLINE=1` also
disables downloads by the manager. To retire an unused installation,
run `vamp blood remove VERSION`. This protects the default, the launcher,
the shell selection and the current project. Check other projects before
removing a shared compiler. The output includes the backup path. To undo
the removal, move that directory back to `~/.blood/toolchains/vVERSION`
while the destination is absent.

## Preview a deployment

To review Cloud's five managed services, scoped links and the proposed DigitalOcean, Stripe and platform cost allocation offline before connecting a project, run [`vamp cloud review`](docs/cloud-operations.md#review-services-and-quote-offline) with `--project SLUG --service PLAN` (for example `--service storage` on its own or `--service starter --service backend --service storage`). It refuses client writes to Embedded DB and private bearer links on static bundles, separates release rollback from data recovery, and needs no Cloud or provider credentials.

For plain Blood services and Blood Web exports, [select a workspace package
and verify the result locally](docs/cloud-operations.md) with `vamp cloud verify`.
You can also follow a specific local Cloud editor check with `--release ID`.
For a rendered Canvas site, [check the export offline](docs/cloud-operations.md#review-a-canvas-export)
with `vamp cloud canvas --assets dist`.
To [review and publish a site revision in the local editor](docs/cloud-operations.md#publish-a-canvas-revision-locally),
use `vamp cloud canvas review` and `vamp cloud canvas publish` with the
site's publisher key. Voxel Sites owns the Canvas editor and CMS and selects
the approved public CMS content. The command names also work with compatible
older editors. A Cloud hosting login grants no site publishing rights.

Development builds can check an app's private `config/deployment.json`
before packaging. Serialize the current Web route plan with
`std.json.encode(plan.deployment(providers)?)` when routes or providers change.
The static exporter checks the file-host profile. Native releases check the
native and container profiles. Mixed builds check the native profile. A
`VAMP_DEPLOYMENT` diagnostic lists the incompatible paths and capabilities.
Existing projects without a contract keep their current workflow. The
contract cannot verify an actual storage mount, worker or hosted runtime.

In a generated app with a reviewed lockfile, run either spelling.

```sh
vamp deploy --dry-run --project garden
vamp cloud deploy --dry-run --project garden --environment staging --json
```

The plan identifies the local build command, inputs, output and requested
destination. The environment defaults to `preview`. Use `--target linux-x64`
or `--target linux-arm64` for a native server. A plan runs no build, sends
no data and cannot verify Cloud project access. See `vamp cloud` for the
command list. [Operate a managed project](docs/cloud-operations.md#operate-a-managed-project)
with a compatible private Cloud installation. The pilot accepts two pinned
builds. It does not upload arbitrary app source, change DNS or publish a public endpoint.

## Connect a local Cloud editor

Use matching **development** builds on a trusted machine with fictional
data. In a signed-in local editor, open **Account → Connect Vamp CLI**.
Create a single-use code and supply it privately through `VAMP_CLOUD_CODE`.
Keep it out of command arguments, the app and shell history. Replace the
port below with the editor's port. The local editor uses HTTP on 127.0.0.1.
The separate managed listener requires HTTPS at the configured Cloud authority.

```sh
vamp cloud login --origin http://127.0.0.1:4181
unset VAMP_CLOUD_CODE
vamp cloud whoami --json
vamp cloud link --project 3
vamp cloud status
vamp cloud logs --json
```

Link from the intended app, using the numeric ID of a hosting project you
own. The CLI keeps the origin, owner ID, project ID, package name and lock
digest in `tmp/vamp/cloud-link.json`. If a value changes, check the new
destination and lock first. Use `vamp cloud link --project 3 --replace` to
accept the change. The managed link also pins its environment.

The short forms `vamp login`, `vamp whoami`, `vamp logout`, `vamp logs` and
`vamp rollback` use the same Cloud session, options and approvals.
Use `vamp logs --limit 3` for recent events. After submitting a
check, [follow its exact ID](docs/cloud-operations.md#follow-a-local-cloud-check)
with `vamp cloud status --release 7 --wait --timeout 120 --json`. Replace 7
with the ID returned by the editor.

For a prepared local fixture, review `vamp deploy --rehearse --edition 1`.
Check the project and artifact digests and repeat with `--apply CODE` to
queue verification. Cloud owns the queue and records the result after the
CLI exits. A failed check preserves the previous selection. Use
`vamp cloud deploy --rehearse --retry ID` for a failure or
`vamp cloud rollback --rehearse --release ID` for an earlier verified
release. Both require a new review. Only the editor's fixed fixtures are
available. No app source is uploaded or public traffic changed.

Codes last five minutes. The CLI keeps a one-hour session in a user-only
`cloud.json` under `$XDG_CONFIG_HOME/vamp` or `~/.config/vamp`. Run
`vamp cloud logout` to revoke and remove it. **Revoke all CLI access** in
Account cancels unused codes and active CLI sessions. Schema keys have
separate permissions.

### Run a single local Cloud backend

Use matching **development builds** of Vamp and the private Cloud runtime on a trusted machine. Supply the executable yourself with `--runtime`. These commands need no app, Cloud login, sign-in code or project key. They run the selected executable with an empty environment. Nothing is provisioned on a remote host.

Choose an unused directory under an existing parent outside source control, a positive project ID and a fictional owner address ending in `.test` (120 bytes maximum). The runtime creates the directory, stores the project's journal and writes the private owner sign-in key to `owner.key` once. Keep the directory and key private. Vamp never prints the key.

```sh
vamp cloud backend init --runtime /opt/backend/editor --directory ../field-notes --project 7 --name 'Field Notes' --owner owner@example.test
vamp cloud backend status --runtime /opt/backend/editor --directory ../field-notes --project 7 --json
vamp cloud backend serve --runtime /opt/backend/editor --directory ../field-notes --project 7
```

**Start with a schema or a client.** The example above starts empty. To initialize a new directory from exported definitions and register a first app, use this form of `init` once.

```sh
vamp cloud backend init --runtime /opt/backend/editor --directory ../notes-app --project 7 --name 'Field Notes' --owner owner@example.test --schema hemocortex.json --access hemocortex-access.json --client-name Web --app-origin http://localhost:3000 --json
```

Use `--schema` alone to import only table definitions. Adding `--access` requires a matching schema. Keep both files private. Vamp resolves their paths from the current directory and the runtime validates the files. Importing definitions does not copy rows, users or files.

The first app is optional, even with a schema. Pair `--client-name` with the app’s exact loopback `--app-origin`. You can also register the first app with no exports. Check `data.backend_runtime.tables` and `data.backend_runtime.clients` in the JSON result. The first registration receives client ID 1. After starting the server, [connect your app](#set-up-an-existing-app) with the server origin, project 7, `--client 1` and the same app origin.

Use the same directory and ID each time. Run `status` while the server is stopped. The API binds to loopback on an available port. Pass `--port 4181` to choose one. To include the editor, run `serve` from the Cloud checkout’s `studio/` directory for its assets and add `--editor`. Relative paths resolve from the directory where you run Vamp. Press Ctrl+C to stop, or send SIGTERM and wait for the process to exit.

Server-sent events are off by default. To enable them on a matching development runtime, add `--realtime sse` when starting the server.

```sh
vamp cloud backend serve --runtime /opt/backend/editor --directory ../field-notes --project 7 --realtime sse
```

Use `--realtime off` to disable streaming explicitly. Omit the flag for older runtimes. Vamp forwards it only when supplied.

With `--json`, `init` and `status` return the public identity, environment ID and usage under `data.backend_runtime`. For `serve --json`, read the `ready` event on stderr for the bound API URL, port, project, environment and editor mode. That event has the same fields in both streaming modes. The final result on stdout reports `data.backend_server.state` as `stopped` after a clean shutdown.

### Run a local backend in the background

Use matching **development builds** of Vamp and the trusted Cloud runtime. Start with an [initialized directory](#run-a-single-local-cloud-backend). Close any foreground `serve` process with Ctrl+C first. The runtime keeps the service running after `start` returns.

```sh
vamp cloud backend start --runtime /opt/backend/editor --directory ../field-notes --project 7 --ttl 300 --json
vamp cloud backend inspect --runtime /opt/backend/editor --directory ../field-notes --project 7 --json
vamp cloud backend stop --runtime /opt/backend/editor --directory ../field-notes --project 7 --json
```

This example allows five minutes for testing. Pass `--ttl` with 1 to 604800 seconds for automatic shutdown. Omit it for no time limit. `start` also accepts `--port`, `--editor` and `--realtime sse|off` like `serve`. Use the same working directory for editor assets and the same absolute data directory throughout.

With `--json`, read `data.backend_service.state` and use `data.backend_service.url` for the running API. The report includes the project, environment, bound port, editor and realtime settings. For a timed service, `ttl_seconds` is the requested lifetime and `expires_at` is the Unix timestamp for shutdown. Both are zero for unlimited and stopped services. A stopped service reports an empty URL, port 0 and both options disabled.

Use `inspect` to check an existing background service. `stop` drains the service and succeeds when already stopped. Use `status` after shutdown to check stored usage. Each background command waits up to 40 seconds for a runtime response. Check the project and directory with `inspect` before retrying a timed-out command.

While the service is running, [connect a registered app](#connect-to-a-background-backend) from the app directory. Vamp can discover the current port even when you omit `--port` at startup.

### Test a local backend over HTTPS

Use matching **development builds** of Vamp and the trusted runtime. In this example, project 7 already has a web client registered for `http://localhost:3000`. Start in the app folder with the backend stopped. Choose an unused identity directory under a private parent outside Git.

```sh
vamp cloud backend tls --runtime /opt/backend/editor --directory ../local-tls
vamp cloud backend start --runtime /opt/backend/editor --directory ../field-notes --project 7 --tls-cert ../local-tls/cert.pem --tls-key ../local-tls/key.pem --ttl 300
vamp db connect --runtime /opt/backend/editor --directory ../field-notes --project 7 --client 1 --app-origin http://localhost:3000 --ca ../local-tls/ca.pem
vamp cloud backend stop --runtime /opt/backend/editor --directory ../field-notes --project 7
```

The runtime creates a one-day identity for `127.0.0.1`. Keep `key.pem` private on the server. Give clients only the public `ca.pem`. To renew, create an identity in a new directory, restart with the new pair and update the client's trust settings. The `tls` command takes no project ID. Its JSON report includes `data.backend_tls.host` and `data.backend_tls.valid_for_seconds`.

Both `start` and foreground `serve` accept the certificate and key together. Without them the listener uses HTTP. For `serve`, use the reported HTTPS origin with `db connect --origin` and the same `--ca` file. Use the numeric address in the report. The registered browser origin can still be `http://localhost:3000`.

For `db connect`, the `--ca` setting applies to that command only. Configure the app server to trust the public CA separately. Generated settings contain the HTTPS API URL and registration, with no certificate or key paths. For backend management, [sign in once with the public CA](#manage-backends-in-the-local-cloud-editor).

### Back up and restore a local backend

Use matching **development builds** of Vamp, the trusted Cloud runtime and the Hemocortex `hc_maintain` executable. Supply both executable paths explicitly. Stop the backend and wait for it to exit. Keep checkpoint data private and outside source control. Each destination must be an unused directory name under an existing parent. Keep the checkpoint and backend directories outside each other.

```sh
vamp cloud backend backup --runtime /opt/backend/editor --maintenance /opt/backend/hc_maintain --directory ../field-notes --project 7 --checkpoint ../field-backup
```

**Save the returned checkpoint ID independently** of the checkpoint directory, for example in a separate backup record. You need this exact ID to restore. An ID read only from the checkpoint itself cannot verify that you have the intended backup.

**Verify offline before restoring.** Substitute the saved 64-character lowercase hexadecimal ID for `SAVED_ID`. Supply the original project ID and owner address. This read-only check uses the four files in the checkpoint. Omit `--directory`. Verification needs neither the original journal nor a restore destination.

```sh
vamp cloud backend verify --runtime /opt/backend/editor --maintenance /opt/backend/hc_maintain --project 7 --checkpoint ../field-backup --checkpoint-id SAVED_ID --owner owner@example.test --json
```

On success, `data.backend_verification` contains `project`, `environment`, `checkpoint` and `status` set to `verified`. Check the source environment against your backup record. To restore, use the same saved ID and a new data directory so the original stays intact.

```sh
vamp cloud backend restore --runtime /opt/backend/editor --maintenance /opt/backend/hc_maintain --directory ../restored --project 7 --checkpoint ../field-backup --checkpoint-id SAVED_ID --owner owner@example.test
vamp cloud backend status --runtime /opt/backend/editor --directory ../restored --project 7 --json
```

Check the restored environment and usage before starting it. Keep its new `owner.key` private. Prior sessions, client registrations and project grants do not carry over. Register your app again and issue any required grants in the restored backend.

For automation, `backup` and `restore` return `data.backend_recovery` with `--json`. Save `checkpoint` from the backup result. The `source` field identifies the original environment. Compare it with `backend.environment` on restore to confirm the new identity.

### Manage backends in the local Cloud editor

Use matching **development builds** of Vamp and the Cloud editor on a trusted machine. Run `vamp cloud backend` for the available operations or `vamp cloud backend --help` for examples. You can create a Hemocortex backend and register a JavaScript, Next.js or Rails app without a Vamp project. This workflow runs against the local editor. It does not provision hosted infrastructure.

1. In Cloud, open **Account → Connect Vamp CLI → Create backend sign-in code**.
2. Supply the single-use code privately through `VAMP_CLOUD_CODE`. Keep it out of arguments, history, logs and app settings.
3. Use the editor's exact origin on `127.0.0.1`. For [local HTTPS](#test-a-local-backend-over-https), provide the public CA certificate at login. Omit the port for HTTPS on 443.

```sh
export CA=../local-tls/ca.pem
vamp cloud backend login --origin https://127.0.0.1:4181 --ca "$CA"
unset VAMP_CLOUD_CODE
vamp cloud backend list
vamp cloud backend show --project 2 --json
```

Supply one public PEM certificate in a regular file up to 64 KiB. Vamp verifies the editor against that certificate and saves its contents in the backend session. Later management commands use the same trust even if you move or replace the file. Only `login` accepts `--ca` for management. After a certificate change, sign out and use a new code and the new public CA. Suggested `db connect` commands use `"$CA"` for the separate app connection.

For an HTTP editor, sign in with `vamp cloud backend login --origin http://127.0.0.1:4181` and omit `--ca`. Hosting login and its session remain separate.

The CLI stores this session in a private `cloud-backend.json` under `$XDG_CONFIG_HOME/vamp` or `~/.config/vamp`. Hosting commands use a separate session. The list shows up to 50 backends you own. When there are more, follow the returned `vamp cloud backend list --after ID` command. Use `show` for the API URL, table, row, user and file counts, storage in bytes and registered clients.

**Create a backend.** Preview the name and optional first client. Omit both client options to create the project without an app.

```sh
vamp cloud backend create --name 'Field Notes' --client-name Web --app-origin http://localhost:3000
```

Review the destination and registration. Repeat the same command with `--apply CODE`, replacing `CODE` with the approval returned by this review. Follow the printed `vamp db connect` command in the app directory. For example, if the new project is 4 and its client is 1, preview [Next.js setup](#set-up-an-existing-app) with

```sh
vamp db connect --origin https://127.0.0.1:4181 --project 4 --client 1 --app-origin http://localhost:3000 --ca "$CA" --setup nextjs --dry-run
```

**Manage another registration.** Each command below starts a separate review. Check the IDs in `show` before using the returned approval. Revoking a client ends its sessions and cancels pending sign-ins.

```sh
vamp cloud backend register --project 4 --client-name Rails --app-origin http://localhost:3001
vamp cloud backend show --project 4
vamp cloud backend revoke --project 4 --client 2
```

Use a unique active backend name of 1–80 bytes and a client name of 1–64 bytes. Each backend supports up to 16 clients. New CLI registrations require an unused client name and origin. Use HTTP or HTTPS on `localhost` or `127.0.0.1`. When signed in to the editor over HTTPS you can also register an exact HTTPS browser origin such as `https://notes.example.test`. Include any non-default port and omit the path and trailing slash.

Existing Studio registrations can share an origin. Use `show` to check each client ID before revoking one. HTTP management sessions suggest `vamp db connect` commands only for loopback registrations.

**Automate a review.** With `--json`, read the signed-in account under `data.cloud`. Backend results use `data.backend`. A list returns `projects` and a numeric `next` cursor, with 0 on the last page. A mutation returns `state: "review"` and `approval` before applying. A confirmed request returns `applied` or `replayed`. The top-level `next` array contains suggested commands. If a review becomes stale, check the current project and repeat the preview.

Run `vamp cloud backend logout` to revoke and remove the backend session. An expired or revoked session is cleared successfully. If the editor is offline or its certificate has changed, Vamp still removes the local session and exits 1 with `VAMP_CLOUD_LOGOUT` when it cannot confirm revocation. Revoke CLI access in the editor's Account page when you can reach it again. Your hosting session stays signed in.

### Manage staging and production environments

Use matching **development builds** and [sign in to the shared Cloud editor over HTTPS](#manage-backends-in-the-local-cloud-editor). Cloud chooses the storage and starts the service. This development workflow uses loopback, including for the environment named `production`.

**For the editor operator.** From the shared editor project, use a prepared database, the editor's TLS files and a separate private directory for the worker. Set `STORE` to its absolute path without dot segments. On first use the directory must be empty and have mode `0700`. Keep it paired with this editor database.

```sh
VAMP_BACKEND_STORE="$STORE" vamp server --editor --database "$DATABASE" \
  --tls-cert "$TLS/cert.pem" --tls-key "$TLS/key.pem"
```

Only the HTTPS editor launched by `vamp server` receives this setting. It stays out of the command arguments, JSON reports, development watcher, build tools, background services and deployment settings. Omit it to run the editor without the managed worker.

Choose a backend you own and one of `staging` or `production`. Check its status and review provisioning before applying any change.

```sh
vamp cloud backend environment --project 7 --environment staging
vamp cloud backend provision --project 7 --environment staging
```

Check the project name, ID and environment in the review. Repeat the same command with the returned code in place of `CODE`. Cloud queues the work and the CLI exits. Check status again to see when the API is ready.

```sh
vamp cloud backend provision --project 7 --environment staging --apply CODE
vamp cloud backend environment --project 7 --environment staging --json
```

To stop the environment, review `vamp cloud backend suspend --project 7 --environment staging` and apply that review with `--apply CODE`. Once suspended, use `vamp cloud backend resume --project 7 --environment staging` to review startup. Each change needs its own approval. Read the current API URL after startup.

With `--json`, inspect `data.backend_environment`. A review shows the current status and revision, with the code in `approval`. A `queued` result means work is pending. A `replayed` result acknowledges an earlier request. The read-only `environment` command returns `state: "current"`. Its `status` is `absent`, `pending`, `ready`, `suspended` or `failed`. Only `ready` has a nonempty HTTPS API URL. The `desired` field records the requested running or stopped state.

### Request a managed checkpoint

Use matching **development builds** on a trusted loopback machine. Check `vamp help cloud backend checkpoint` for `--status`. This command asks Cloud to save and verify a suspended backend in the operator’s private store. It does not download a backup or restore an environment.

**For the editor operator.** To enable requests, set `MAINTENANCE` to the absolute path of a trusted, compatible `hc_maintain` executable outside the backend store. Launch the [HTTPS manager](#manage-staging-and-production-environments) with both settings.

```sh
VAMP_BACKEND_STORE="$STORE" VAMP_BACKEND_MAINTENANCE="$MAINTENANCE" \
  vamp server --editor --database "$DATABASE" \
  --tls-cert "$TLS/cert.pem" --tls-key "$TLS/key.pem"
```

Vamp forwards the executable through the environment only for this launch. Omit `VAMP_BACKEND_MAINTENANCE` to keep status available without accepting new requests.

**For the project owner.** Use your HTTPS management session. If you entered an environment, run `vamp cloud backend leave` first. Review and apply `suspend`, then wait until `vamp cloud backend environment` reports `suspended`. Check for an existing checkpoint before requesting one.

```sh
vamp cloud backend checkpoint --project 7 --environment staging --status
vamp cloud backend checkpoint --project 7 --environment staging
```

Verify the name, project number, slot and suspended revision. Replace `CODE` with the approval from that review in the same session.

```sh
vamp cloud backend checkpoint --project 7 --environment staging --apply CODE
vamp cloud backend checkpoint --project 7 --environment staging --status --json
```

Read `data.backend_checkpoint`. A `review` returns the approval. A `queued` response means the manager accepted the request. Repeating an accepted approval returns `replayed` while it is current. Use `--status` after an interruption to read the latest result.

| Status | What to do |
| --- | --- |
| `absent` | A status check found no checkpoint. A review also uses this status until applied. |
| `pending` | Keep the environment suspended and check again. |
| `verified` | Save `checkpoint` independently with the project, environment, revision and `serial`. Only this status supplies a checkpoint ID. |
| `failed` | Ask the operator to check the tool and store before reviewing a retry. |

Cloud can refuse a second request while an attempt is pending or after it verified the same revision. Check `--status` before retrying. The stored copy stays on the same host. Keep a separate off-host recovery plan.

### Manage app clients inside an environment

With matching **development builds**, use an owner's [HTTPS management session](#manage-backends-in-the-local-cloud-editor). Check that the environment is `ready` and replace the project ID and slot below. The editor authorizes a separate session for this environment. Vamp reuses the saved public CA and checks that the dedicated session sees exactly your project. You do not need the operator's key or another sign-in code.

```sh
vamp cloud backend enter --project 7 --environment staging
vamp cloud backend show --project 7
vamp cloud backend register --project 7 --client-name Web --app-origin http://localhost:3000
```

Check the environment, project and app origin in the review. Repeat the registration with its approval code. The suggested `vamp db connect` command includes the entered environment, project and registered client number.

```sh
vamp cloud backend register --project 7 --client-name Web --app-origin http://localhost:3000 --apply CODE
vamp cloud backend show --project 7
```

The selection persists across terminals that use this Vamp configuration. Inside an environment, `list`, `show`, `register` and `revoke` apply only to that backend. Run `leave` before switching projects, entering another environment or changing its service state. A denied environment request keeps this selection until you explicitly leave.

With `--json`, `data.backend_context` identifies the selected project, environment and dedicated origin. Its state is `entered` or `left`. Client commands keep their usual results in `data.backend`. Leaving revokes the dedicated session and restores the saved management session. Use `vamp cloud backend logout` to sign out of both. If revocation cannot be confirmed, Vamp completes local cleanup, reports `VAMP_CLOUD_LOGOUT` and exits 1. Revoke any remaining CLI access from Account when the service is reachable.

#### Use an entered environment for database commands

With a development client that lists `--managed` in `vamp help db connect`, keep the environment selected. Each command checks the named slot and project against your active session. Vamp verifies that the environment still accepts that session, uses its saved CA and looks up the app origin for the client ID. Use the client number from `show`. These examples use client 1.

For a new backend, deploy your schema and access files before generating types. Run from the folder with `hemocortex.json` and `hemocortex-access.json` or pass the appropriate `--file PATH` each time. Use a separate destination grant for each operation. Check the project, environment and URL in each review. Supply the returned code and, for access, the exact confirmation phrase to apply.

```sh
vamp db schema push --managed staging --project 7
vamp db schema push --managed staging --project 7 --apply CODE
vamp db access push --managed staging --project 7
vamp db access push --managed staging --project 7 --apply CODE --confirm "PHRASE"
```

`db schema pull`, `db schema migrate` and `db access pull` accept the same `--managed staging --project 7` destination. Schema push and pull use `VAMP_SCHEMA_KEY` with the corresponding write or read grant. Migration also needs `VAMP_SCHEMA_READ_KEY`. Access push and pull use `VAMP_ACCESS_KEY` with the corresponding grant.

In the app root, preview setup for `nextjs`, `javascript` or `rails`. Install the matching SDK and configure HTTPS trust for the app process separately. Review the proposed files before running the second command. The query needs a public `posts` table and uses guest access even when the CLI is signed in as the owner.

```sh
vamp db connect --managed staging --project 7 --client 1 --setup nextjs --dry-run
vamp db connect --managed staging --project 7 --client 1 --setup nextjs
vamp db client verify --managed staging --project 7 --client 1 --sdk nextjs
vamp db query --managed staging --project 7 --client 1 --table posts --count
```

**Switch an existing app** by leaving staging and entering the ready destination. Check `show` and register the app again there if needed. Client IDs can repeat across environments. Setup refuses to overwrite differing settings or definitions. Print the destination settings with `vamp db connect --managed production --project 7 --client 1` using its client number.

Update `HEMOCORTEX_URL`, `HEMOCORTEX_CLIENT_ID` and `HEMOCORTEX_APP_ORIGIN` together in the app configuration. In a shell with all three exported, run `vamp db client verify --managed production --project 7 --client 1 --check-env --sdk nextjs`. Configure the app’s CA, restart and sign in again.

`--check-env` works with `--managed` and explicit `--origin` targets. It checks only the process environment, without reading dotenv files. Missing or differing settings return `VAMP_ENV_DRIFT` with the variable name before the app API request or output write. A successful comparison sets `data.verification.environment_checked` to `true`. The SDK option checks the generated definitions too. Use `--check PATH` to select a custom type file.

Use `--managed` on each command you want to target this way. Existing `--from-env` and explicit destinations remain independent. Mixing destination flags, supplying `--ca` or overriding the registered app origin returns `VAMP_MANAGED_FLAGS`. A different project or slot returns `VAMP_CLOUD_CONTEXT`. A revoked CLI session returns `VAMP_CLOUD_DENIED`. An unavailable registration returns `VAMP_MANAGED_CLIENT`. Successful JSON replies include `data.backend_context`. Run `vamp cloud backend leave` to end the selection.

## Build from source

To reproduce the published CLI, use the [v0.0.24 build instructions](https://github.com/VampiricHQ/cli/blob/v0.0.24/README.md#build-from-source) from that tag with [Web fd18283](https://github.com/VampiricHQ/web/tree/fd1828385a659fbab7a5ae2e9e20b72ad20a6363).

The development build pairs Blood 0.0.30 with [Web 5b77288](https://github.com/VampiricHQ/web/tree/5b77288ab668d528b7d88feb64711e6b1223bfdc)
and [vamp_image 0.0.8](https://github.com/VampiricHQ/vamp_image/tree/675bbef1e124b600665cf23a7ec1fb128d704e22).
Use Bash from the CLI checkout. The commands below export both commits into
a temporary directory. Set `WEB_ROOT` and `IMAGE_ROOT` if your clones are
elsewhere. Fetch the pinned commits first if either clone is behind.

```sh
work=$(mktemp -d)
export PATH="$HOME/.blood/toolchains/v0.0.30:$PATH"
export BLOOD_TOOLCHAIN=0.0.30
web=${WEB_ROOT:-../vampiric-web}
image=${IMAGE_ROOT:-../vampiric-extensions/vamp_image}
cp -R dev/framework dev/tools LICENSE "$work/"
git -C "$web" archive 5b77288ab668d528b7d88feb64711e6b1223bfdc \
  framework/{web,server,test,client,live,journal,journal_rules,probes,browser} | tar -xC "$work"
git -C "$work" apply "$PWD/dev/web-version.patch"
mv "$work/framework/web/request_test.blood" "$work/framework/web/request_support.blood"
mkdir -p "$work/framework/"{vamp,vamp_image,tmp/bin}
git -C "$image" archive 675bbef1e124b600665cf23a7ec1fb128d704e22 \
  ':(top,glob)*.blood' ':!workspace.blood' | tar -xC "$work/framework/vamp_image"
cp -R *.blood docs generate templates README.md "$work/framework/vamp/"
cd "$work/framework"
blood pkg fetch
blood build --dev --opt 0 --frozen vamp.main -o tmp/bin/vamp
export VAMP_CLI="$PWD/tmp/bin/vamp"
"$VAMP_CLI" --version
"$VAMP_CLI" help version
"$VAMP_CLI" commands --json
```

The temporary Web copy uses the CLI's development version and keeps shared
request helpers available to targeted tests. `vamp_image` 0.0.8 builds natively
on Blood 0.0.30 without a compatibility patch (the `0.0.7` patch was only needed
before this pin; `v0.0.25` keeps its tagged instructions).
The [two-compiler workflow](.github/workflows/blood-toolchains.yml) checks
the same pins, the image tests and the unchanged workspace lock. For the
older Web 0.0.19 adapter, use [the Blood 0.0.24 instructions](https://github.com/VampiricHQ/cli/blob/f614cd1dd33087f7433d50191a8de8a313db0172/README.md#build-from-source)
with that CLI revision.

After editing the CLI, refresh the temporary copy. Run the tests below in
the same workspace. The integration tests use `VAMP_CLI` to select your build.

To install the source build permanently, first build Studio in a
matching [Hemocortex](https://github.com/VampiricHQ/hemocortex/tree/208215adce4bcfd723ba7fc504f4b29d1c88c4d9) checkout.
Keep the `work` variable from the commands above. Return to the prepared
workspace to package and install the complete distribution.

```sh
# From the Hemocortex checkout
blood build --frozen --release hc_studio.main -o "$work/framework/tmp/bin/hc_studio"
cd "$work/framework"
blood run --frozen --slot pack-build vamp_pack.main -- --out tmp/releases
mkdir -p tmp/extracted
tar -xf tmp/releases/vamp-0.0.27-linux-x64.tar -C tmp/extracted
VAMP_TEST_STUDIO_BUNDLE="$PWD/tmp/extracted" blood test --frozen --engine native \
  -k "an extracted bundle installs Vamp" test/studio_smoke_tests.blood
tmp/extracted/bin/vamp install
```

To verify the installed development build, run `vamp help preview`. From a
static project folder, run `vamp build` and then `vamp preview`. Open
<http://127.0.0.1:8000/> and press Ctrl+C in the terminal when finished.

The installed launcher works from any directory, including after you remove
the build workspace.

The executable is named `vamp`. This checkout builds it under `tmp/bin/`. Run it without arguments for help. Use `vamp COMMAND --help` for one command.

In an interactive terminal, a lilac bat with a pink drop flaps while longer steps run. For example, `vamp add permissions` shows when it resolves the extension and checks the staged app. Fast steps finish without a flash. Set `NO_COLOR=1` to disable color and motion. JSON, CI, dumb terminals and redirected output stay plain.

For tooling, add `--json` before or after the command. Read one versioned document on stdout, including on usage errors. `next` contains suggested commands for review. An exit status of 0 means success, 1 means runtime failure, 2 means incorrect usage and 3 means a conflict. Human-readable errors go to stderr.

```sh
blood test vamp/
blood test --engine native test/cli_smoke_tests.blood
VAMP_TEST_SEO_CLI="$PWD/tmp/bin/vamp" blood test --engine native test/seo_smoke_tests.blood
VAMP_TEST_LIGHTHOUSE_CLI="$PWD/tmp/bin/vamp" blood test --engine native test/lighthouse_smoke_tests.blood
VAMP_TEST_BLOOD_STORE="$HOME/.blood/toolchains" blood test --frozen --engine native test/blood_manager_smoke_tests.blood
VAMP_TEST_BLOOD_INSTALL=1 VAMP_TEST_BLOOD_STORE="$HOME/.blood/toolchains" blood test --frozen --engine native test/blood_install_smoke_tests.blood
VAMP_TEST_HC_STUDIO="$PWD/tmp/bin/hc_studio" blood test --frozen --engine native test/db_service_smoke_tests.blood test/dev_database_smoke_tests.blood
blood test --frozen --engine native vamp/db_backup_tests.blood test/db_backup_smoke_tests.blood
VAMP_TEST_HC_MAINTAIN=/path/to/hc_maintain VAMP_TEST_HC_FIXTURES=/path/to/hemocortex/test/fixtures \
  blood test --frozen --engine native test/db_backup_integration_tests.blood
VAMP_TEST_HC_MAINTAIN=/path/to/hc_maintain VAMP_TEST_HC_HISTORY_EXAMPLE=/path/to/hc_example \
  blood test --frozen --engine native vamp/db_recovery_graph_tests.blood test/db_recovery_graph_integration_tests.blood
blood test --frozen --engine native test/command_contract_tests.blood test/jobs_smoke_tests.blood test/db_reset_smoke_tests.blood
VAMP_TEST_SCHEMA_STUDIO=/path/to/development/hc_studio blood test --frozen --engine native hc_schema/ vamp/backend_schema_tests.blood test/schema_deployment_smoke_tests.blood
```

The compiler smoke test copies Blood 0.0.30 and 0.0.28 into a disposable
home and runs offline. The separate install test downloads 0.0.28 into a disposable home to exercise interruption and concurrent installs. The database smoke test uses the matching Studio
binary. Keep `VAMP_CLI` set to the build under test.

For the distribution and upgrade tests, use the pinned compiler with a
populated Git package cache. [Prepare the previous-release fixture](docs/upgrade.md#reproduce-the-previous-release-test)
and set `VAMP_TEST_UPGRADE_FIXTURE` to its absolute path. The publication
test pushes to a disposable local Git repository. The release and upgrade
tests start temporary loopback servers.

```sh
export VAMP_TEST_BLOOD_STORE="$HOME/.blood/toolchains"
export VAMP_TEST_BLOOD_MIRRORS="$HOME/.cache/blood/v1/pkgs/git"
blood test --frozen --engine native test/pkg_rehearse_smoke_tests.blood \
  test/pkg_publish_smoke_tests.blood test/pkg_tag_smoke_tests.blood \
  test/standalone_tool_smoke_tests.blood
blood test --frozen --engine native test/release_rehearsal_smoke_tests.blood \
  test/upgrade_smoke_tests.blood
```

## Work inside an application

From `framework/journal/`, run the binary built above. These commands also work from an app subdirectory. Test paths start at the app root.

```sh
../tmp/bin/vamp doctor
../tmp/bin/vamp check --json
../tmp/bin/vamp lint
../tmp/bin/vamp test --list
../tmp/bin/vamp test -k draft
../tmp/bin/vamp build
```

`vamp test PATH` selects a file or directory. `vamp test --failed` intersects the last saved Blood test failures with this app. An empty selection exits 1. The compiler's suggested replay appears in `next` when available. The build publishes `tmp/bin/APP` inside the app only after compilation succeeds.

In development builds, a Blood test that runs out of time reports `VAMP_TEST_TIMEOUT` with its name and the time limit when available. A timeout counts as a failed case in `vamp ci`. Use `vamp test --failed` from the same project to run the case again. Supply the same `--test-env` option for opt-in tests.

### Reproduce a property test

Use a fixed seed to repeat a run. For example, run
`vamp test --seed 0 -k 'page size' --json`. A failing Blood property
test reports the seed and, when available, a replay token in
`errors[0].replay`. The token keeps the reduced input that reproduced
the failure. Pass the entire token as one quoted argument.

```sh
vamp test --replay 'bt1_34_seeded.page size matches row count_0_1'
```

This example comes from the [replay test](dev/framework/test/replay_smoke_tests.blood).
Use the token from your own test. Run it again after a fix. Replay selects
one case and cannot be combined with a path, filter, seed or watch mode.
For a name that cannot be safely quoted in a suggestion, repeat the seed
and test filter instead.

To [preview lint fixes](docs/lint-preview.md) without editing your sources,
run `vamp lint --fix --dry-run --json`. In a plain Blood workspace,
[`vamp test --watch`](docs/test-watch.md) also follows sibling sources,
the lockfile and compiler selection.

### Audit SEO and accessibility

```sh
vamp seo audit
vamp seo audit /posts/42 /projects/spring --json
vamp seo audit --feed content/posts.json
vamp seo audit --origin https://journal.example / /posts/ --json
vamp seo audit --origin https://journal.example --from-dist
```

Use `--origin` to check the actual HTML responses from a running site.
With no paths the command checks `/`. Pass explicit paths from anywhere
or run beside a built `dist/` with `--from-dist` to request each exported
HTML path on the origin. For example, `dist/posts/index.html` selects
`/posts/`. Vamp sends only the URL paths. It does not upload your files,
rebuild your app or crawl links on the remote site. Include up to 250 paths
per live run. Use a bare HTTP or HTTPS origin without credentials, path,
query or fragment.

The live SEO audit makes one anonymous GET per path and checks the server
HTML before scripts run. It expects HTTP 200 and uncompressed UTF-8
`text/html` within 15 seconds and 8 MiB. Redirects, missing pages and
unreadable responses appear as unchecked. Review the final URL directly.

Without `--origin` the audit runs trusted local application code. Static projects render a
fresh export without replacing `dist/`. Use the same `--feed` or `--database`
as your static build. Server projects use the app router with a temporary
copy of local development storage, or a migrated in-memory database when
no file exists. The audit checks public HTML GET routes and follows local
links to parameterized routes. Pass extra paths to cover unlinked examples.
Unresolved patterns and unsuccessful requests appear as unchecked.
Editor, asset, event stream, JSON and write routes are excluded.

Apps with a custom HTTP layer can supply `config/seo_audit.blood`. Define
`seo_audit_response(path: str) -> http.Response needs { sql.Db, std.sys.Clock }`
to handle a public GET using the app's router with editing disabled. Keep
the usual `dispatch_metadata` and `migrations` functions in the app namespace.
The Web workspace's Journal example uses this hook.

Results include recommendations for missing and repeated titles, descriptions,
canonical links, language, viewport, headings, landmarks, image alternatives
and control names. It also flags root-relative links marked
`aria-current="page"` that point to another path. Check these against your
navigation and URL aliases. Use `data.audit.pages` for per-page JSON results. Findings
and unchecked routes exit 1, as do execution failures reported in `errors`.
Check keyboard navigation, contrast and browser-script changes separately.

New HTML apps pin `vamp_seo`. Set your public HTTPS origin in
`app/pages/vamp_seo.blood` to enable canonical URLs. Generated readers use
the fields of an already visible record. A page or action can provide its
own metadata, for example

```blood
let head = seo_head("/posts/${post.id}", "${post.title} · Field Notes", post.body, true)
let page = vamp_web.page_layout(post.title, "Field Notes", body,
    vamp_web.stylesheet_url(), .En, .None, .Some(head))?
```

With a custom layout, insert the typed fragment once in place of the title
and description. Keep the `seo_head` signature to switch renderers. Existing
apps can install the adapter with `vamp add seo`. The audit also works with
any other renderer. See [the Web guide](https://github.com/VampiricHQ/web/blob/main/framework/web/SEO.md)
for card images, indexing and custom providers.

### Measure page loads on desktop and mobile

Use `vamp lighthouse` for browser timings and `vamp seo audit` for HTML,
accessibility and metadata checks. The timing runner is written in Blood.
It reads Chromium navigation, network and paint events through ChromeDriver.
Install matching `chromium` and `chromedriver` binaries on PATH. No Node
packages or Lighthouse installation are required.

```sh
vamp lighthouse
vamp lighthouse / /posts/ --device mobile --runs 3
vamp lighthouse --device desktop --feed content/posts.json
vamp lighthouse --origin https://journal.example / /about/ --json
vamp lighthouse --origin https://journal.example --from-dist
vamp lighthouse / --max-fcp-ms 1800 --max-lcp-ms 2500 --json
```

In an app, omit paths to measure all exported HTML pages or public GET
routes and their linked records. Select specific pages by passing their
paths. Use up to 250 paths per invocation. Static projects build a private
preview, leaving `dist/` and its receipt untouched. Server projects start
the app on loopback with an isolated development database and no editor.
The app and its scripts run, so use a trusted checkout. To measure a
running site, pass `--origin` with explicit paths or use `--from-dist`
to select the same HTML paths as the live SEO audit. With just an origin the
command measures `/`. Use a bare HTTP or HTTPS origin with no credentials,
query or fragment. Only public pages returning HTML are supported.

The default runs each page once on desktop (1280 × 800) and emulated
mobile (390 × 844, 2× pixel density and touch). Select one with
`--device desktop` or `--device mobile`. Each load uses a fresh headless
profile. Choose `--runs 3` or `--runs 5` for a median per metric.

- **TTFB** measures time until the first response header byte.
- **First paint** marks the first visual change. **FCP** marks the first
  contentful paint. **LCP** is the last largest contentful paint candidate
  observed through 750 ms after load.
- **DOMContentLoaded** and **Load** are elapsed times from navigation.
  Requests and transferred bytes cover the main frame's HTTP traffic.

These are local lab measurements. CPU and network speeds are those of
the host. The mobile profile emulates a viewport and touch input. The
command does not calculate a Google Lighthouse score or field percentiles.
Use the same hardware and origin when comparing runs.

JSON results are in `data.lighthouse.pages`. Timings are in milliseconds.
A dash or JSON null denotes an unavailable measurement, including when
one repeat lacked that metric. Budget limits are optional and apply to
each page and device. The command exits 1 for failed pages, an unavailable
budgeted metric or an exceeded budget. Other pages still get measured.

### Pass a test provider setting

Some test suites use an external program such as a browser. Export the variable your suite expects, then give `vamp test` its name.

```sh
export VAMP_TEST_BROWSER_BIN=/path/to/browser
vamp test --test-env VAMP_TEST_BROWSER_BIN test/browser_tests.blood
```

With `--test-env VAMP_TEST_BROWSER_BIN`, compilation and all selected browser tests share a 30-minute timeout. Other test runs retain the 10-minute timeout.

Choose one nonempty variable. Its name must start with `VAMP_TEST_` and continue with one or more uppercase ASCII letters, digits or underscores. Pass the name alone. Assignments such as `NAME=value` are rejected. Every selected test can read the variable, so use a nonsecret setting.

The CLI passes the variable only to the selected Blood test process and disables cached verdicts for that run. Selection probes stay isolated. A watcher repeats the same opt-in until it stops. Ordinary runs, `--list`, `vamp test system` and `vamp ci` keep their existing environment. To rerun failures with the same provider, pass `--test-env VAMP_TEST_BROWSER_BIN` again with `--failed`.

### Edit, test and debug

Run `vamp docs toolkit`, `vamp docs testing` or `vamp docs debugging` for the
offline guide. The CLI uses the app's Blood workspace and test providers for
every run. No separate test package, Node installation or watcher is required.

Vamp CLI 0.0.24 includes [50 extensions](https://vampiric.dev/ecosystem/). Use `vamp docs NAME` to inspect the purpose, dependency pin and required access for one package. For an older app, review `vamp web update --dry-run` before updating its paired runtime.

Use [page transitions](https://vampiric.dev/ecosystem/transitions/) in a static or server-rendered HTML app.

```sh
vamp docs transitions
vamp add transitions --dry-run --json
vamp add transitions
```

The command pins [vamp_transitions v0.0.1](https://github.com/VampiricHQ/vamp_transitions/tree/v0.0.1)
and creates `app/pages/vamp_transitions.blood`. Add `${page_transitions()}`
once after the charset declaration in the shared `<head>`. The installer leaves
the layout alone. Keep ordinary links and test Back and reduced motion.
For matching artwork, use the same `data-art-name` and detail path in
`data-project-art` on the listing and detail pages.

| Workflow | New names for `vamp add` |
| --- | --- |
| Publishing | `transitions`, `docs`, `theme`, `content`, `cms`, `feeds`, `search` |
| Teams | `signin`, `audit`, `presence`, `notifications`, `mail_ingress` |
| Commerce and events | `billing`, `cart`, `recurrence`, `maps`, `reports` |
| APIs and data | `openapi`, `graphql`, `webhooks`, `media`, `retrieval` |
| Operations | `flags`, `analytics`, `redis`, `otel`, `job_dashboard` |

The Transitions, Docs, Theme and Job Dashboard starters need HTML. Linked sign-in uses the native Botan 3 library. Weekly schedules use system time zone data. When a package needs workspace grants, review the preview and commit `workspace.blood` with the manifest, lock and starter. The new starters leave routes, migrations and provider connections to the app.

```sh
vamp dev
# In another terminal, from the same project
vamp test test/posts_tests.blood --watch
vamp test --watch --changed
vamp test --watch --route 'GET /posts/42'
vamp test --list -k draft
vamp test -k draft --fail-fast
vamp test --failed
vamp check --lint
vamp ci
```

Pick one watcher. It runs immediately, then repeats the same selection after
a quiet poll. Edits during a test run trigger another run. A failed test or
compiler error keeps the watcher alive. It watches the same inputs as
`vamp dev`, including application and test sources, templates and asset
inputs. Restart after changing framework code, a lockfile or another workspace
member. The watcher ignores build output, local databases and hidden files.

Press Ctrl-C between runs to return the last result. Interrupting a running
tool cancels that run and returns a failure. Progress goes to stderr. With
`--json`, stdout contains one final document. Use `--list` and `--failed`
as one-shot commands. To select one test, copy its complete name from the
list and pass it to `-k` with `--exact`. A failure in a named app test points
to its declaration when the CLI can match the source. Use
`vamp context --route 'GET /posts/42'` to follow a request back to its reader.

`vamp check --lint` checks types, ownership, engine mounts and behavior
bindings before running the linter. It stops on failure and never applies
fixes. Plain `vamp check` retains its existing scope. `vamp ci` also runs
the binding checks, full tests and build against frozen dependencies.
See [the toolkit comparison](https://github.com/VampiricHQ/web/blob/main/extensions/TOOLKIT.md) for the design.

## Add an extension

Development builds support [authoring, testing and publishing an extension](docs/extensions.md).
Use `vamp extension search` to browse reviewed packages offline and
`vamp extension info NAME` to check one before installing.

Run these from a generated app using Blood 0.0.30.

```sh
vamp docs extensions
vamp add permissions --dry-run --json
vamp add permissions
vamp docs permissions
vamp check --lint
```

Both `permissions` and `vamp_permissions` resolve to the same reviewed tag. Preview works offline. Installation asks Blood to resolve the dependency and type-checks a temporary copy before applying the manifest, lock and starter together. An existing starter without the corresponding package blocks setup. Once installed, rerunning preserves your edits. Conflicting pins or grants require review. The installer accepts only names in its local catalog. A site listing alone grants no access to an app.

The [catalog](https://github.com/VampiricHQ/web/blob/main/extensions/README.md) explains the setup for each package. `auth` and `sqlite` require explicit native dependencies. `daisyui` adjusts the generated CSS recipe and leaves compilation to your Tailwind workflow. No initializer loads external services automatically. See [the staff example](https://github.com/VampiricHQ/web/blob/main/examples/staff/README.md) for sign-in, MFA and a permission-scoped admin area.

For OpenID Connect, install Botan 3 and run `vamp add oidc`. The starter in `app/services/vamp_oidc.blood` supports [issuer discovery and automatic JWKS rotation](https://github.com/VampiricHQ/vamp_oidc/tree/v0.0.2) alongside a pinned RSA key option. Configure trusted origins on the server and reuse one client per configuration. Evaluate with `http.Client.Stub` and fictional data.

### Add a documentation site

In a generated HTML app, run

```sh
vamp docs docs
vamp add docs --dry-run --json
vamp add docs
vamp check
```

This pins [vamp_docs v0.0.1](https://github.com/VampiricHQ/vamp_docs/tree/v0.0.1) and installs an editable two-page guide in `app/pages/vamp_docs.blood` without extra grants or a setup prompt. The installer leaves your routes and current pages alone. For a fresh static app, use `extension_docs_pages()` in `site_pages()` and `extension_docs(page.path, stylesheet)?` in `render_site_page`. Follow the [Field Notes example](https://vampiric.dev/ecosystem/docs/#guide) for the complete functions and tests. The alias `vamp add vamp_docs` preserves your edits on repeat installs.

### Run local setup

With Vamp CLI 0.0.14 or later, run `vamp add image --dry-run` in an HTML app to preview the changes. Run `vamp add image` to install the extension. After the staged check and install, Vamp shows what its reviewed copy of `setup.blood` will do. Press **Enter** or type `y` to create `app/images/`, `tmp/bin/` and `storage/`. Type `n` to skip. ImageMagick is a separate prerequisite. Packages without local work finish without a prompt.

- `vamp add image --setup` runs setup explicitly, including on an existing install. If setup fails, Vamp keeps the installation and exits with an error. Fix the reported conflict and retry the same command.
- `vamp add image --no-setup` skips setup even when automatic setup is on. An unchanged installation never prompts.
- `vamp settings` shows your preference. Use `vamp settings auto-run-setup true` to run reviewed setup across projects without asking. Use `vamp settings auto-run-setup false` to restore the default. The CLI stores this in `$XDG_CONFIG_HOME/vamp/settings.json` or `~/.config/vamp/settings.json`.

JSON, CI and redirected input or output never prompt. Setup runs in these modes only with `--setup` or automatic setup enabled. A dry run always stays offline and skips execution. For extensions with local work, JSON includes `data.setup.summary` and `data.setup.status` (`preview`, `skipped`, `completed` or `failed`).

### Maintain Image in a development checkout

Run `vamp extension upgrade image --dry-run --json` to preview the reviewed Image 0.0.6 to 0.0.7 transition with cached inputs. Use `vamp extension upgrade image --offline` to apply the plan. A new Image install also writes `.vamp/extensions/image.json`. Keep the receipt, manifest, lock and starters together. Review any changed setup separately with `vamp add image --setup --offline`.

Preview `vamp extension remove image --dry-run --json` before applying `vamp extension remove image --offline`. The command checks an isolated workspace, retains edited starters in `.vamp/retained/image/` and leaves database migrations and storage alone. A pin conflict, untracked installation or occupied retention path needs review. The [Image workflow](https://github.com/VampiricHQ/web/blob/main/extensions/README.md#upgrade-or-remove-image) lists its limits.

### Maintain extension setup

Follow the [extension setup contract](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup). Each reviewed extension repository supplies a root `setup.blood`. An empty `SUMMARY` means no local work. For an active script the CLI supplies a small `main` that calls `run()` with filesystem access from the app root. Review all paths and file edits. A package download, an app-local script or a website listing cannot supply executable code to this step.

Place reviewed source checkouts in `../vampiric-extensions/vamp_NAME/` and run these commands from the CLI root with Blood 0.0.30.

```sh
blood run dev/tools/setups/main.blood -- ../vampiric-extensions
blood run dev/tools/setups/main.blood -- ../vampiric-extensions --check
```

Review the generated `bundled_setups.blood` against the extension source and the pinned dependency. Include it in the CLI change. Test the prompt, retry, automatic setup and skip paths in a fresh app. Update the [ecosystem listing](https://github.com/VampiricHQ/vampiric.dev/tree/main/site/ecosystem) when local work changes.

### Try Hemocortex

The wizard selects Hemocortex by default for a blog, full-stack application
or JSON service. The pinned adapter needs access to its Git packages.
New Hemocortex projects use `storage/databases/development.hcx` or `tmp/test.hcx`.
An older app with the adapter keeps its previous default. To try a separate
file, use the same target for prepare, status, seed, jobs, tasks and serving.

```sh
vamp new garden --full-stack --hemocortex --no-wasm --local "$WEB"
cd garden
vamp generate scaffold Post title:str body:str published:bool
vamp db prepare --database tmp/trial.hcx
vamp db status --database tmp/trial.hcx
vamp db seed --database tmp/trial.hcx
vamp server --database tmp/trial.hcx --workers 2 --port 0
```

Edit `config/database.blood` to review the selected provider. Add sample
rows to `database/starting_data.blood` before running `db seed`. An embedded process
owns its `.hcx` file until shutdown. Stop the app before running another
command on that file. For standalone mode, start a compatible server on
trusted loopback with a separate data file. Use its exact address, for
example `--database hc://127.0.0.1:4949`, on each command. The app reuses
one connection per worker. Only CLI migration commands apply schema
changes. Generated Hemocortex HTTP, job and task sessions accept individual
`SELECT`, `INSERT`, `UPDATE` and `DELETE` statements. Scripts and exclusive
transactions are reserved for the CLI. This application rule cannot restrict
other clients of the unauthenticated development server.

The generator accepts `.hcx`, a canonical loopback URL and SQLite paths
ending in `.sqlite3`, `.sqlite` or `.db`. Use new files for each provider.
Schema dumps, rollback, cache clearing and `dbconsole` still require SQLite.
Check the generated migration SQL against the
[Hemocortex subset](https://github.com/VampiricHQ/hemocortex/blob/main/spec/sql.md)
before relying on additional generators.

To run the native two-worker acceptance test, build `demo_db.main` at the
adapter revision below with `blood build demo_db.main --frozen -o demo_db`.
From `framework/`, run the following with your own executable path.

```sh
VAMP_TEST_HEMOCORTEX_SERVER=/path/to/demo_db blood test --engine native test/provider_smoke_tests.blood
```

#### Open Hemocortex Studio

[Hemocortex Studio](https://github.com/VampiricHQ/hemocortex/tree/main/studio) is the open-source database GUI for Hemocortex. The bundled `hc_studio` executable includes its browser assets, local JSON API and Hemocortex listener. After [installing Vamp](#install-for-your-user), run one command in a project or an empty directory.

```sh
vamp db studio
```

Studio opens a browser and prints a private session link and the `hc://`
address for your app. No Cloud account is needed. In generated examples it
reads the development target from `config/example_database.json`. Elsewhere
it opens or creates `storage/databases/development.hcx`. This leaves SQLite and the app's
default provider unchanged. Relative paths start at the nearest directory
with `package.blood`, or at the current directory outside a Blood project.

To keep a project running between Studio sessions, use the source build
and its matching `hc_studio`. Run these commands from the same project.

```sh
vamp db start --json
vamp db health
vamp db logs
vamp db studio
# After closing Studio and stopping connected apps
vamp db stop
```

`start` returns the loopback address in `data.address` and the persistent
file in `data.database_path`. It launches the bundled Studio server in the
background without opening a browser. The server also listens on a private
loopback HTTP port. Pass the printed `hc://` address to your app with
`--database`. Plain `vamp db studio` attaches to that listener. Explicit
database selections and backend mode keep their own targets. Starting
again returns the running listener. Stopping it keeps the journal, and
the next start can choose a different port. Keep `tmp/vamp-db/` in place
while the service is running. Each project has its own listener and file.
`vamp db logs` shows up to 32 recent lifecycle events with Unix timestamps.
It omits session links, query results and raw server output.

When a project is stopped, `vamp db reset-development` previews rebuilding its
local Hemocortex `.hcx` development journal by replaying the app's migrations
and seeds into a fresh staged journal. It never runs while the project's managed
service is running (`VAMP_DB_RUNNING`) or while another process holds the engine's
journal lock (`VAMP_DB_BUSY`). To apply, pass `--confirm` with the exact absolute
path printed by the preview. The previous `.hcx` and `.hcx.head` pair is retained
together under a backup path reported in `data.files`; re-run `vamp db start` to
launch the rebuilt journal. Other project databases and their listeners are not
touched. The older `vamp db reset` command remains SQLite test-only.

In attached raw Studio screens, the top header shows the selected project name,
environment and current session role on every screen. Local browser requests
require the session bearer key on JSON routes and stay restricted to exact
loopback host and same-origin checks.

In a Web app configured for Hemocortex, prepare the development database
first. Run `vamp dev --with-db` to start the app and its database together.
Preview a worker and scheduler with `vamp dev --with-db --profile full --dry-run`.
See [development profiles](docs/dev-profiles.md) for SQLite, queues and restart behavior.
The development server reuses an existing project listener. It stops a
listener it started when the app exits or startup fails. Choose
`--port 0` for an available Web port. To supply your own address, use
`--database` on its own. This mode requires the development profile and
does not run migrations or seed data.

With Vamp CLI 0.0.19 and its bundled `hc_studio`, run
`vamp db studio --backend` to manage tables, permissions, API clients and
app users in a separate local database. The data API uses
`tmp/backend.hcx` by default, including in generated examples. This keeps
the backend schema separate from your application's development database.
Use `--database` to choose a dedicated file or loopback server. This is
required if your example already uses `tmp/backend.hcx` for development.
Use `--mcp` separately for database tools.

In backend mode, enter the **Studio key** printed in the launching
terminal. Keep the key private. Restarting changes the key and ends
browser sessions. Use the request explorer with a registered client to
preview a public row query and inspect its JSON response.

The CLI looks beside its own executable and then on `PATH`. For a
[development build](#build-from-source), set
`VAMP_HC_STUDIO` to an absolute executable path to override both.

| To work with | Run |
| --- | --- |
| A [disposable app backend](#start-a-disposable-backend) with the development CLI and Studio | `vamp db studio --sandbox --app-origin http://localhost:3000` |
| A local data API on a separate file | `vamp db studio --backend --database tmp/reader.hcx` |
| An existing Hemocortex file after stopping the embedded app | `vamp db studio --database tmp/trial.hcx` |
| A compatible running server without reopening its file | `vamp db studio --database hc://127.0.0.1:4949` |
| A specific browser port without opening a browser | `vamp db studio --port 54321 --no-open` |
| An MCP client using standard input and output | `vamp db studio --mcp --database hc://127.0.0.1:4949` |

Keep the command running. In another terminal, pass the printed `hc://`
address to `vamp db prepare --database ADDRESS`, `vamp db seed --database ADDRESS`
and `vamp server --database ADDRESS` in your Hemocortex-enabled app. This
lets the app and Studio work on the same data. Only one process can own a
file. Press **Ctrl+C** to stop Studio and the server it started. Attached
servers keep running. Keep the database and its `.head` companion together
in a private directory outside version control.

Use a trusted machine. The database port is unauthenticated. Never forward
either port. The browser link grants access to the database for this session.
With `--json`, the link goes to stderr and the final report goes to stdout.
Keep the link out of logs and shared terminals.

To use the [static blog starter](STATIC.md#build-from-hemocortex),
start in a fresh directory with Blood 0.0.30 and access to the pinned
Hemocortex Git packages.

```sh
vamp new myblog --static --hemocortex --no-wasm
cd myblog
vamp build --release
vamp db studio
```

The generator prepares `storage/databases/development.hcx` with a published story and
a private draft. Edit **posts**, upload an image in **Assets** and select
it in **cover_id**. Describe it in **cover_alt**. Add extra pictures in
**post_images** by setting **post_id**, **asset_id**, **position** and **alt**
on each link. The gallery appears below the text in position order, with
ties broken by link ID. Only published articles and their referenced images
reach the export. Rebuild in a second terminal with
`vamp build --release --database hc://127.0.0.1:4949` using the address
printed by Studio. Or stop Studio and run `vamp build --release` again.
Deploy only `dist/`. In a fresh clone recreate the sample database with
`vamp db prepare` and `vamp db seed`.

For a trusted local MCP client, set the command to `vamp` and the arguments
to `["db", "studio", "--mcp", "--database", "hc://127.0.0.1:4949"]`.
Replace the address with your own or use an absolute path to a closed
`.hcx` file. MCP uses standard input and output directly. Omit `--json`,
`--port` and `--no-open`.

To exercise two projects, attachment and restart, run this from the temporary
CLI build workspace's `framework/` directory.

```sh
VAMP_TEST_HC_STUDIO="$(dirname "$VAMP_CLI")/hc_studio" blood test --engine native test/studio_smoke_tests.blood
```

Also set `VAMP_TEST_NIGHTWIRE` to a local [Nightwire](https://github.com/VampiricHQ/nightwire)
executable to exercise the two-worker app. The test opens a fresh board, edits
a story through the Studio API and checks the app before and after restarting
both processes. All data lives in disposable directories.

#### Generate one of the three database examples

Vamp CLI 0.0.19 installs the Web 0.0.19 examples with fingerprinted
stylesheets and optional gzip delivery.
The development CLI also supports these [three catalog revisions](docs/release-verification.md#install-the-catalog-examples)
for installation, database preparation and status, routes and local servers.
It verifies their original framework files and lock. Keep the installation
receipt and use the examples' pinned compiler for other development tasks.

The CLI uses Blood 0.0.30. These three examples pin Blood 0.0.24.
Previewing the files works offline without selecting the older compiler.
If you trust the reviewed example and have Blood 0.0.24 installed, select
it explicitly for the tutorial shell. Vamp won't install it or switch
versions on your behalf. Use `unset BLOOD_TOOLCHAIN` when you finish.

Installation requires GitHub access, `curl` and `tar`. Vamp checks the pinned
source archive's digest before extracting it. The first argument is the
destination. The application keeps its original package name and framework code.

```sh
vamp new paper --example nightwire --database hemocortex --dry-run --json
vamp blood use 0.0.24
export BLOOD_TOOLCHAIN=0.0.24
vamp new paper --example nightwire --database hemocortex
vamp new circle --example coven --database hemocortex
vamp new dates --example fangmates --database hemocortex
cd paper
vamp db prepare
vamp server --port 3000 --workers 2
```

The example uses `storage/databases/development.hcx` with a separate `tmp/test.hcx`.
Each installation has a source receipt in `.vamp/example.json`. Repeating
the same install with unchanged files is safe. If files have changed, choose
a fresh destination and review your edits.

To run the same application against a standalone server, stop the app first.
Start the server in the generated directory and keep the terminal open.

```sh
blood build demo_db.main --release --frozen -o tmp/demo_db
tmp/demo_db tmp/server.hcx 4949
```

Set `development` in `config/example_database.json` to `hc://127.0.0.1:4949`.
Keep the testing target separate. From a second terminal in the same directory,
run `export BLOOD_TOOLCHAIN=0.0.24`, then run `vamp db prepare` and
`vamp server --port 3000 --workers 2` again.
This starts with a new database. Keep each unauthenticated endpoint on
trusted loopback. The independent app guides cover other comparison providers.

To run the installation and conflict tests from `framework/` with Blood 0.0.30, set
`VAMP_TEST_EXAMPLES_CLI` to the absolute path of your development binary
and run `blood test --engine native vamp/generate/examples_live_tests.blood`.
This test explicitly selects the installed 0.0.24 compiler for its examples.

#### Install a starter into an existing app

The experimental [Hemocortex adapter](https://github.com/VampiricHQ/vamp_hemocortex/tree/80f44d0c6e953e8eaf6f032cc5328f6141d9adb7)
uses Blood’s `sql.Db` interface. Install it from an app root with Vamp CLI 0.0.19.

```sh
vamp docs hemocortex
vamp add hemocortex --dry-run --json
vamp add hemocortex
vamp check --lint
```

Review the exact Git revision in `package.blood` and `package.lock`. The two
grants in `workspace.blood` give the embedded engine Clock and Fs access and
the client Clock and Net access. The editable starter in
`app/services/vamp_hemocortex.blood` reads the latest migration version or
returns zero for an empty database. Calling it with a new `.hcx` path
creates a file. Installation leaves SQLite, existing data, and migrations
unchanged.

Use a trusted setting such as `tmp/trial.hcx` for the embedded engine or
`hc://127.0.0.1:22122` for a running server. Keep the unauthenticated
server on trusted loopback. When wiring `vamp_hemocortex.Open(path)` into
your own boot code, share one embedded owner across workers. For standalone
mode, open one session per database worker.

To verify installation with a locally built CLI, run this from `framework/`
with access to the pinned Git packages.

```sh
blood build vamp.main -o tmp/bin/vamp
VAMP_TEST_HEMOCORTEX_CLI=tmp/bin/vamp blood test --engine native vamp/add_hemocortex_tests.blood
```

### Choose a focused test

```sh
vamp test --changed --list --json
vamp test --changed
vamp test --changed --base main
vamp test --route 'GET /posts/42'
vamp check --changed
```

The first two commands use the same selection. The default baseline is
HEAD. The CLI includes staged, unstaged and untracked app paths. It asks
the current app for resource ownership and passes the registered suite
and changed source to Blood. New tests select themselves. The route
selector runs its resource's entire request suite.

Read `data.impact.paths`, `suites` and `fallback` to see what changed and
why. Shared files, missing files, unknown consumers and unavailable Git
history widen the run. Review the baseline spelling if an explicit
`--base` fails. Type checking always covers the full app. Run `vamp ci`
before relying on a focused green result.

### Verify the application

The development build adds [change review](docs/ci-review.md). Use
`vamp ci --review --base HEAD --asset-budget 200000 --json` to see migration
and API changes, accessibility findings and asset sizes alongside the full
frozen checks. Add `--system` for browser results.

```sh
vamp test --parallel 2
vamp ci --parallel 2 --json
```

CI verifies the compiler and lock, then runs the full app check, lint, tests
and build with frozen dependencies. It stops at the first failed stage.
Read `data.ci` for versions, stages, selected cases and counts. Review
`errors` and `next` to locate and replay failures. Missing locks, zero
matches and runs with no passing cases cannot satisfy CI. The build writes
only after every earlier stage succeeds.

Choose one through eight test workers. CI defaults to two. The CLI supplies
Blood's worker limit, strips ambient database settings and disables
cached test verdicts for CI and explicit parallel runs. Blood handles case
isolation and private temp directories. Generated request tests open fresh
in-memory SQLite databases. Keep application-specific tests on temporary
providers too. The runner cannot prevent handwritten code from opening a
hard-coded file.

For Web commands, use a Blood 0.0.30 app with one quoted `name` and an `entry` of `NAME.main`, each on its own line in `package.blood`. Keep the quoted `toolchain` pin there for standalone apps or in the enclosing `workspace.blood` with an explicit one-line `members` list. The CLI asks Blood to resolve dependencies. Captured tool output is limited to 4 MiB. The default deadline is two minutes. Cold builds, checks, lint and test runs have ten minutes, and browser-provider tests have thirty.

### Run an isolated browser check

Install matching `chromium` and `chromedriver` executables on the Linux host.
Run either command from a generated app.

```sh
vamp test system --json
vamp ci --system --json
```

The first command builds a temporary executable with frozen dependencies.
The second runs the normal CI checks and exercises the resulting executable.
Both prepare a private database, launch the app on loopback, open Chromium,
restart the server and require it to become ready again. The default
scenario navigates the health routes. An explicit request fails if the
browser or driver is missing. Ordinary `vamp test` and `vamp ci` remain
independent of Chromium.

To exercise the full [Post workflow](https://github.com/VampiricHQ/web/blob/main/framework/test/browser/README.md#generated-app-system-checks),
use an HTML app with the local editor, these generators and a
`visible_posts` reader scoped to `sql"published = 1"`.

```sh
vamp generate scaffold Post title:str body:str published:bool
vamp generate stream Post
```

The generated `stream Post` registration selects the full scenario.
To use `/articles`, append `--plural articles` to both generators and set
the `visible_articles` reader policy. The suite checks
`.vamp/generators/stream-post.json` against `config/routes.blood` and uses
that plural for forms, reader links, events and measurements. Missing or
inconsistent stream ownership reports `VAMP_SYSTEM_STREAM`.
The suite leaves the reader policy under application control. A closed
policy or incompatible form fails the scenario. After opening the reader
scope, keep privacy tests meaningful by using `published: false` on hidden
rows and omitting the checkbox from draft requests. Check `data.system.scenario`
for `post`, `data.system.pages` for cold and warm observations and
`errors[].evidence` for the last completed phases of a failed journey.

## Focus on a failure

`vamp test`, `check`, `lint` and `build` show the first distinct failure by default. Use `--verbose` for up to 20 issues and compiler stage details, or `--limit N` for 1 through 100. In JSON, `data.failed` counts failures, `distinct` counts unique ones and `truncated` counts additional unique issues when the list is shortened. Start with the focused replay in `next`.

A stale field reports `VAMP_STALE_FIELD` with the field name and compiler code. For original source excerpts and full compiler messages, run `blood check PATH` locally from the app root with the reported file path. Review that output before sharing it. Even verbose CLI reports omit raw compiler messages and request bodies.

Use `vamp explain type_mismatch` or the code shown in a diagnostic to read an offline explanation. For known errors, `vamp check --json` includes a repair prompt in `errors[].agent_prompt`. It contains a validated relative location when available, specific advice and a verification command. Review it before passing it to an agent.

On a generated HTML app's development 500 or 503 page, follow **Prepare agent handoff** to review the registered route, handler, model, view and suggested checks. Use **Copy prompt** to paste into your coding agent or **Share prompt** to choose a destination on supported devices. APIs, health checks and release responses omit the handoff.

## Check a build target

Run these commands inside an app. `vamp targets` lists the [known targets](targets.blood) and checks for local tools without compiling or installing anything. An `unchecked` row needs the second command.

```sh
vamp targets --json
vamp doctor --target linux-x64 --json
vamp doctor --target linux-arm64
```

The target check builds a small Blood program in a disposable package, using separate build slots for the host and requested target. It uses `llvm-readobj` to verify the artifact format and architecture. Only a compatible host executable runs. `executed` means the probe returned its expected exit status. `built` means the artifact passed inspection and its runtime remains untested. A complete app still needs platform-specific tests.

An unavailable target exits 1 with a reason and one suggested command. Unknown spellings exit 2. The unqualified `vamp doctor` retains its normal app checks. From `framework/`, run `blood test vamp/targets_tests.blood` and `blood test --engine native test/target_smoke_tests.blood`. The native smoke test skips when `llvm-readobj` is absent.

### Check the browser toolchain

Run `vamp doctor --browser --json` in an app. Use `vamp targets --json`
for discovery without compilation. The browser check builds an isolated
`wasm32-unknown` probe with the local tools and inspects its format and
architecture. It never launches a browser, downloads tools or publishes
an asset. Use `--browser` and `--target NAME` in separate invocations.

| Field | Meaning |
| --- | --- |
| `data.targets[0].state` | Build result or the reason the probe could not run |
| `data.browser.linker` | Whether the configured `BLOOD_WASM_LD` or default `wasm-ld` was found |
| `data.browser.validator` | Whether `wasm-validate` was found on PATH |
| `data.browser.probe_module` | `inspected`, `invalid` or `not_built` for the disposable module |
| `data.browser.local_browser` | `unknown` because this command does no browser testing |
| `data.browser.tap_host`, `data.browser.island_host` | `bundled` when the embedded script and MIT license match their pins, otherwise `invalid` |
| `data.browser.reference` | The dated [Chromium observation](https://github.com/VampiricHQ/web/blob/main/framework/probes/wasm/README.md#chromium-host-probe) on one Linux host |
| `data.browser.opt_in_host` | The dated [dedicated WebKitGTK test](https://github.com/VampiricHQ/web/blob/main/tools/webkit/README.md) with a native Blood extension on Linux x86-64 |

Exit 0 means the compiler probe passed and the validator was found.
The historical `reference.startup` and `enhancement_enabled` fields apply
only to the direct-module experiment. Use `tap_host` and `island_host` to
check the bundled scripts. Keep ordinary forms and refresh links available
without scripting. To test generated pages in Chromium, see the
[packaging checks](dev/tools/package_cli/README.md). From `framework/`, use
`VAMP_TEST_WASM=1 blood test --engine native vamp/wasm_tests.blood test/target_smoke_tests.blood`
with [the Wasm tools](https://github.com/VampiricHQ/web/blob/main/framework/probes/wasm/README.md) active.

## Run a local app

Use `vamp server --port 0 --database PATH` with a migrated database. The app binds loopback and reports its assigned port. The default port is 3000. Add `--editor` only for the local editing demo.

Try the worker pool and [public post stream](https://github.com/VampiricHQ/web/blob/main/framework/journal/README.md) in the journal app.

```sh
vamp db prepare
vamp server --editor --workers 2 --max-in-flight 8 --drain-ms 5000 --realtime sse
```

Journal defaults to one worker, four slots, a five-second drain and `--realtime off`. Choose 1–256 slots, 1–60000 milliseconds and at most one worker per slot. The host scheduler may allow fewer workers. Read the effective settings and bound port from the readiness line. With multiple workers, eligible reads of file-backed SQLite posts and pages can use [independent readers](https://github.com/VampiricHQ/web/blob/main/bench/http/README.md#sqlite-read-isolation-on-2026-12-27) alongside the writer.

Generated HTML and API servers support the same worker and drain settings. Each HTTP worker hands a complete request to a task with its own SQLite connection. The scheduler reserves capacity for both tasks. An unavailable queue returns 503. A timed-out write may have committed, so check stored state before retrying. API-only apps serve with realtime off. The CLI forwards only requested flags and rejects a child that fails to confirm its settings.

If you omit `--max-in-flight`, `vamp server` and `vamp dev` accept the app’s reported capacity from one slot per worker up to 256 slots. If you set it, the app must report that exact value.

In a generated HTML app with a Post scaffold, inspect `visible_posts_scope` in `app/data/post.blood`. Empty reader results remain private. The generator never opens a model's reader policy.

```sh
vamp generate stream Post --dry-run --json
vamp generate stream Post
vamp db prepare
vamp assets build
vamp test test/posts_stream_tests.blood
vamp server --editor --workers 2 --realtime sse
```

Each registered resource gets a local stream. The native `post_stream()` client connects to `/posts/events`, fetches `/posts` and refetches on a `posts_changed` hint. Use `post_stream(.Some(7))` for one detail. The editor signals only after a successful visible change. Browsers use the ordinary Refresh link. Restart with `--realtime off` to disable streams. This SQLite adapter has no cross-process delivery.

`vamp dev` accepts the same arguments. It watches Blood, CSS and HTML files, keeps the previous build serving on compiler errors and restarts after a successful build. Stop with Ctrl-C. With `--json`, readiness and progress go to stderr and one final result goes to stdout.

For an optional local Chromium session, set `VAMP_DEV_SESSION` to your
ChromeDriver session URL on `http://127.0.0.1` and use a fixed HTTP port.
Vamp CLI 0.0.19 bundles the pinned Wasm host. Set `VAMP_BLOOD_WEB`
only to verify an external copy, or when using the 0.0.18 CLI with Wasm
components. Run `vamp dev --port 3000` and navigate that session to
`http://127.0.0.1:3000/`. Only this exact page is eligible. The server
still restarts. After readiness the CLI can swap the stylesheet or
replace one immediate GET filter rendered with key `public_filter_v1`.
Reserve that key for a public, initially empty `query` field. Only the
focused field is eligible. Values over 128 bytes and non-printable or non-ASCII
values cause a refresh prompt. Shared, server or incompatible changes
leave the page untouched until you refresh. No reload endpoint is added
to the running application.

### Forward nonsecret app settings

To pass selected settings to a trusted local app, list their exported names
in `VAMP_APP_SETTINGS` for that invocation. For example, a server and
worker can share a directory and label.

```sh
export VAMP_APP_DIRECTORY="$PWD/tmp/reports" VAMP_APP_LABEL="Daily reports"
VAMP_APP_SETTINGS=VAMP_APP_DIRECTORY,VAMP_APP_LABEL vamp server --editor
VAMP_APP_SETTINGS=VAMP_APP_DIRECTORY,VAMP_APP_LABEL vamp jobs work --once
```

This applies to `vamp server` with or without `--editor` and to both
`vamp jobs work` modes. With `vamp dev --profile jobs` or `--profile full`,
only the worker receives these settings. The development server, scheduler,
compiler, discovery, tests and other job commands retain their usual environment. Project files cannot
request these settings. Leave `VAMP_APP_SETTINGS` unset to forward none.

The development CLI supports the same jobs protocol when both Web and
Server are 0.0.18. This exception applies only to `vamp jobs`. Keep both
libraries on the same version and use the matching CLI for other commands.

Each name must start with `VAMP_APP_` followed by uppercase ASCII letters,
digits or underscores. Use commas without spaces. An empty list, a duplicate,
a missing or empty value, or listing `VAMP_APP_SETTINGS` itself stops the
launch. Only the selected bindings reach the app. Keep credentials out of
this list.

### Local HTTPS

HTTP is the default. An app that implements TLS can opt in by accepting both
path flags, passing them to `vamp_server.serve_tls_workers` and declaring
`// vamp:server tls` on a line by itself in `config/boot.blood`. Add that
marker only after the app can refuse invalid credentials before readiness.
Generated apps without this support reject the flags.

```sh
vamp server --port 3443 --tls-cert ../cert.pem --tls-key ../key.pem
vamp dev --port 3443 --tls-cert ../cert.pem --tls-key ../key.pem
```

Run either command and open `https://127.0.0.1:3443/` with a trusted local
certificate for that address. Use regular files for the leaf-first PEM chain
and matching unencrypted PEM key. Keep keys outside source control. The CLI
resolves relative paths from the app root and forwards paths only. Restart
after replacing a certificate or key. A dev rebuild rechecks the marker and
files before replacing the running app.

### Generate a private channel for a local native fixture

Start in a new full-stack app. Skip the first command if authentication is
already installed. Use the channel's name directly, including the final s.

```sh
vamp generate authentication
vamp generate channel Posts --dry-run --json
vamp generate channel Posts
vamp test test/posts_channel_tests.blood
```

The generator adds one keyed registration in `config/routes.blood`, an
owner policy in `app/channels/posts.blood` and native helpers in
`app/clients/posts_channel.blood`. Access starts denied. The local test
must pass the experimental flag explicitly. Grant only an authenticated
owner the required subscribe, deliver and command operations. Rerun the
focused test after editing the policy. Use `vamp destroy channel Posts --dry-run`
to preview removal of an untouched channel.

Share a `vamp_web.ChannelClient` across topics. Allocate increasing IDs,
discard stale callbacks, and GET the authorized HTTP resource after each
reconnection before showing any data. Use the [loopback example](https://github.com/VampiricHQ/web/blob/main/framework/journal/app/channels/README.md)
for backoff, message formats and a two-topic exercise. The generator opens
no socket and installs no public route. Browsers keep the HTML refresh link.

## Manage a local database

From Night Journal, run `vamp db status --json` for the ordered migration list. A missing database has pending migrations and stays absent. Run `vamp db prepare` to create the database and apply pending versions. Use `db create` for an empty database, `db migrate` for pending migrations and `db seed` for a fictional draft in a prepared database. Repeating these commands preserves existing data.

Night Journal defaults to `storage/databases/development.sqlite3`. Use `--environment test` for `tmp/test.sqlite3`. The [static blog starter](STATIC.md#build-from-hemocortex) uses `storage/databases/development.hcx` and `tmp/test.hcx`. Each environment reserves its default file. `--database PATH` accepts a custom file relative to the app root or an absolute path. Use separate custom files for each environment. Writes announce the target on stderr before launching the app. If another prepare holds the database lock, retry when it finishes.

### Manage offline Hemocortex backups

The development CLI needs an `hc_maintain` executable that reports
`policy=1` with `--version`. Close the database before planning, applying
or capturing a backup. Create separate
private directories (mode `0700`) for the policy state and archive store.
Start with an empty state directory. Keep the trusted state and a private
file containing 32 random bytes (mode `0600`) safe independently of the
archives. Recovery needs all three.

Save this policy as `daily.json`. The names refer to paths supplied through
the environment. Use uppercase letters and replace each hyphen with an
underscore in the environment variable names.

```json
{"version":1,"destination":"offsite","keyRef":"backup-key","dailyUTC":"02:00","retainDaily":2,"drill":"weekly","retainDays":7}
```

This example keeps the latest two verified backups plus every copy
younger than seven 24-hour periods. If a week passes without a successful
capture, the newest two copies stay protected. Set `retainDaily` to a
count from 1 to 366. The optional `retainDays` takes a whole number from
1 to 365. Omit it for count-only retention. A value of zero or `null`
is invalid. Use an operator that accepts the field and confirm
`data.backup.policy.retainDays` in the plan before applying it.

```sh
export VAMP_HC_MAINTAIN=/opt/hemocortex/hc_maintain
export HC_BACKUP_DEST_OFFSITE=/mnt/backups/archive
export HC_BACKUP_KEY_BACKUP_KEY=/private/keys/backup-key
vamp db backup plan daily.json live.hcx state --json
```

Review the scope, downtime, estimated space, next UTC run and expiring IDs
in `data.backup`. Replace `APPROVAL` with the exact `data.backup.approval`
from this review. For a page store, append its numeric identity to both
`plan` and `apply`. A stale approval requires a fresh review.

With a current development operator, `plan`, `apply`, `status` and
`cancel` include `data.backup.retention` in capture order. Match each
`id` to its receipt. After the first capture in this example,
`newer_copies` is 0 and `additional_copies` is 2. The copy must also
reach `age_floor_at`, seven days after capture. Count-only policies
show a null age floor.

`projected_expiry` is the first scheduled UTC time when both limits
would allow expiry if each future capture succeeds on time. Both times
use Unix seconds. A null projection means no forecast is available.
This happens after cancellation, once a slot has passed, while cleanup
is pending or when clock or capacity limits prevent a forecast.

For active schedules, `data.backup.expires` lists IDs that could expire
at the next scheduled capture. Cancellation clears that list. Hemocortex
checks age again at capture and expires old copies only after verifying
a fresh replacement. Changing either retention setting requires a new
plan and approval.

```sh
vamp db backup apply daily.json live.hcx state APPROVAL
vamp db backup run state
vamp db backup status state --json
```

To check expiry in Studio, run the following on the operator host.

```sh
vamp db backup expiry state
```

In **Backup policy → Review Daily expiry**, paste one line at a time.
Each line covers up to 128 retained copies, oldest first. All lines come
from a single status read. The command checks the IDs against the receipts
and shares only the IDs, counts and UTC forecast fields. Keep the full
status, keys and approval private. With `--json`, read the entire array
from `data.backup`. It is empty before the first successful capture.

Schedule `vamp db backup tick state` with the same working directory and
environment during the daily one-hour capture window. Each invocation
checks once. Monitor missed runs with `status`. To test recovery, choose an
ID from `data.backup.receipts` and replace `ID` below. Restore requires a
new directory. Verify the copy before switching the app to it.

```sh
vamp db backup drill state ID
vamp db backup restore state ID recovered
```

Use `vamp db backup cancel state` to stop future captures and keep the
existing receipts. Keep older key files available for retained backups.

If expiry was interrupted, inspect `vamp db backup status state --json`.
Review the entries in `data.backup.retiring` and the last receipt in
`data.backup.receipts`. To approve finishing that expiry, replace `ID`
with the **last retained receipt's** exact 32-character lowercase hex
`id`. An ID under `retiring` cannot approve cleanup.

```sh
vamp db backup cleanup state ID
```

This needs an operator reporting `policy_cleanup=1` from
`policy --cleanup-version` and the destination and key aliases.
Cleanup only finishes the pending expiry. It leaves a cancelled schedule
stopped. If the reply is lost, retry with the same ID. A changed latest
receipt requires another status review.

### Restore a recorded journal publication

This experimental development workflow uses a local history archive created
by `hc_server --history`. Use fictional data. The archive is **plaintext**.
Keep the history directory and the separately trusted status file in private
locations. See [Hemocortex's local history exercise](https://github.com/VampiricHQ/hemocortex/blob/main/docs/operations.md#recover-a-live-journal-at-a-recorded-time)
to create both. This workflow covers logical journals only.

Choose a trusted `hc_maintain` executable whose `history --version` prints
`hemocortex 0.0.1 history=1`. Save a copy of the operator's status before
planning. Use that same saved file for the review and restore.

```sh
export VAMP_HC_MAINTAIN=/opt/hemocortex/hc_maintain
umask 077
cp receipts/status.json saved-status.json
vamp db history list history saved-status.json
vamp db history plan history saved-status.json latest
vamp db history restore history saved-status.json latest recovered
```

Inspect `gap` and `choices` in the list. A gap means later writes may be
outside the archive. `latest` selects the last recorded publication in
the saved status. To go back further, replace `latest` in **both** commands
with a complete `utc_ns` integer from `choices`. Avoid floating-point
conversion. Review the lineage, `sequence` and `selected_ns` before restoring.
The target must be new. Reopen and check `recovered/database.hcx` before use.

The default output is the operator's JSON. Add `--json` to read it under
`data.history` in the Vamp envelope. Exit 2 means the command, time or
destination needs correction. Exit 1 means the operator or archive could
not be verified or the operation failed. Preserve any incomplete target
and retry with a fresh directory.

### Encrypt and relocate a recovery window

Use a trusted development operator whose `history --sealed-version` prints
`hemocortex 0.0.1 history_sealed=1`. This manual export covers recorded
publications through the saved status. The live archive stays **plaintext**.
Export again for later publications. Check `gap` for missing coverage.

Use the [backup aliases](#manage-offline-hemocortex-backups) for a private
destination directory and a separate private file holding 32 random bytes.
Pass only alias names on the command line. Keep the new state directory
outside both the original archive and the encrypted destination. Allow
space there for temporary plaintext, including a restored database.

```sh
umask 077
export VAMP_HC_MAINTAIN=/opt/hemocortex/hc_maintain
export HC_BACKUP_DEST_OFFSITE=/mnt/backups/archive
export HC_BACKUP_KEY_BACKUP_KEY=/private/keys/backup-key
mkdir -m 700 window-state
vamp db history seal history saved-status.json window-state offsite backup-key
```

The operator reads back the encrypted file, verifies the archive and
reopens a test restore before issuing the receipt. Keep the trusted
`window-state/hc-history-ID.json`, the destination's `hc-history-ID.hcb`
and the original key safe independently. Use the ID from the trusted
receipt. If you move these files, update both environment paths and use
the new state directory. Keep the alias names unchanged.

```sh
vamp db history inspect window-state ID
vamp db history recover window-state ID latest recovered
```

Replace `latest` with an exact `utc_ns` integer from `choices` to select an
earlier publication. Use a new directory outside the state and destination
directories. Check `recovered/database.hcx` before use. As with plaintext
history, `--json` puts the result under `data.history`. Protect any partial
work files after a failure. These commands do not schedule or expire exports.

When an embedded owner explicitly rotates a healthy journal archive, keep
the terminal receipt of the first window and the receipt for the second.
With a development operator reporting `history_locate=1`, verify the
overlap and locate a time across the two encrypted windows.

```sh
vamp db history locate first-state FIRST_ID second-state SECOND_ID UTC_NS
```

Use the returned `source` to choose the first or second state directory.
Pass that directory, the returned `id` and the same timestamp to
`vamp db history recover`. An exact boundary selects the second window.
This operation requires both keys and enough private scratch for both
drills. An independent server restart cannot bridge a gap.

#### Review retention across a rotation

Use a development operator whose `history --retention-version` prints
`hemocortex 0.0.1 history_retention=1`. Provide the same trusted state
directories, keys and destination aliases as for `locate`. Replace
`FROM_UTC_NS` with the exact start of the required interval in UTC
nanoseconds, or use `latest` to check only the newest publication.

```sh
vamp db history retention first-state FIRST_ID second-state SECOND_ID FROM_UTC_NS --json
```

Both copies are verified. Check `from_ns`, `boundary_ns` and `through_ns`
in `data.history`. An interval starting before the rotation boundary needs
the first copy. Exactly at the boundary or later, `requires_first` is false
and `bytes_outside_window` equals `first_bytes`. Otherwise the byte count
outside the interval is zero.

`first_bytes` and `second_bytes` include each encrypted history file and
any encrypted originals bundle. `shared_versions` and `shared_original_bytes`
count versions and plaintext original bytes present in both copies.
`additional_original_bytes` counts plaintext originals added in the
second copy. Distinct versions count separately even with identical bytes.
This report only describes coverage for the requested interval. It never
authorizes deletion or changes either retained copy.

### Schedule encrypted recovery windows

Use `vamp db protection` with a development operator whose
`protection --version` prints `hemocortex 0.0.1 protection=1`. Set the
[destination and key aliases](#encrypt-and-relocate-a-recovery-window)
and keep the live archive, trusted status, encrypted destination and
private policy state separate. For recurring exports use the status file
maintained by the server. A frozen copy cannot follow later publications.

Save this policy as `protection.json`. Choose an interval from 60 to 86400
seconds and keep 1 to 64 verified copies. Each copy holds a complete window.
The schedule alone cannot guarantee continuous coverage or a recovery time.

```json
{"version":1,"destination":"offsite","keyRef":"backup-key","intervalSeconds":3600,"retainCopies":4}
```

```sh
umask 077
mkdir -m 700 protection-state
vamp db protection plan protection.json history receipts/status.json protection-state
```

Review the lineage, time range, destination and `expires_after_export`.
Check `projects` for all project IDs seen across recorded publications.
The plan's `expires_bytes` estimates how many encrypted bytes would expire
across the history and any attached originals. Earlier development builds
may omit those fields. Treat a missing value as unknown. Replace `APPROVAL`
with the exact `approval` value. If the inputs or the recorded publication
change before you apply, review a new plan.

```sh
vamp db protection apply protection.json history receipts/status.json protection-state APPROVAL
vamp db protection tick protection-state
vamp db protection status protection-state
```

Applying makes the first export due. Each `tick` runs once. Have an
external scheduler call it regularly with the same executable and aliases,
using absolute paths. The operator can recheck an unchanged export. Inspect
`last_verified`, `missed`, `overdue` and `copies` before relying on coverage.
Preserve interrupted work and check `pending`, `last_unclaimed` and `retiring`.
Use [recorded lag](#check-recorded-lag) to check for publications waiting
for protection between exports.

```sh
vamp db protection cancel protection-state
vamp db history inspect protection-state ID
vamp db history recover protection-state ID latest recovered
```

Cancelling stops future exports and retains the verified copies. Choose an
ID from the trusted status. Keep previous keys until their windows expire.
The default output is the operator's JSON. With `--json`, read
`data.protection`. Exit 2 covers invalid inputs, changed approvals or
continuity problems. Exit 1 covers operator, storage or verification failures.

To finish interrupted expiry after cancellation, run
`vamp db protection status protection-state --json` and review the IDs
in `data.protection.retiring`. Use the **last retained copy's** `id`
from `data.protection.copies` as approval. Copy all 32 lowercase hex
characters into the following command in place of `ID`.

```sh
vamp db protection cleanup protection-state ID
```

Use an operator reporting `protection_cleanup=1` from
`protection --cleanup-version`. Cleanup receives destination, key and
receipt directory aliases. It keeps a cancelled schedule stopped. Repeating it with
the same latest ID returns `cleanup_complete`, even if expiry has already
finished. If the latest ID has changed, review status again.

#### Retain time across recorder rotations

For a seven-day recovery target, add `retainSeconds` to the version 1 policy.
The allowed range is 60 to 31536000 seconds.

```json
{"version":1,"destination":"offsite","keyRef":"backup-key","intervalSeconds":3600,"retainCopies":2,"retainSeconds":604800}
```

The operator keeps the newest `retainCopies` copies and the terminal copy
of any additional archive needed to cover the requested duration. It
measures back from the newest retained publication. If the policy would
need more than 64 copies, the operation fails before shortening coverage.
Keep all keys needed to verify the retained copies.

After a healthy recorder rotation, use the **same state directory** with
the successor archive and its trusted status. Keep the database, destination
alias and location, and any original store unchanged. When rotating keys,
use a fresh key alias and retain the previous one. Review the plan's
`previous_lineage` against the preceding window and check the successor
`lineage` and proposed expirations before applying the new approval.

```sh
vamp db protection plan protection.json next-history next-receipts/status.json protection-state
vamp db protection apply protection.json next-history next-receipts/status.json protection-state APPROVAL
vamp db protection tick protection-state
vamp db protection timeline protection-state latest --json
```

`timeline` is a read-only verification. Use a development operator whose
`protection --timeline-version` prints `hemocortex 0.0.1 protection_timeline=1`.
Supply the destination and key aliases. The command can run after loss of
the source database and original store. It verifies every retained copy,
even for `latest`. One broken copy prevents a complete report. An
independently verified copy can still be recovered by ID. To select an
earlier publication, replace `latest` with an exact UTC nanosecond integer.

The report under `data.protection` distinguishes `windows` (archive chains)
from `copies` (retained exports). It includes their combined encrypted
`bytes`, the bounds `oldest_ns` and `through_ns`, and the selected
`id` and `plan.selected_ns`. The requested duration appears in
`retained_seconds`. A zero value means no time target is configured.
`target_met` is true only when a configured duration fits inside verified
coverage. Check this field even on exit 0. A new schedule can take time to
build sufficient history.

To recover the selection, pass the returned copy ID and selected timestamp
to `vamp db history recover protection-state ID UTC_NS recovered`. Choose
a new recovery directory. A successful timeline check leaves the schedule
and retained copies unchanged.

#### Replicate retained recovery windows

Use a development operator whose `protection --replica-version` prints
`hemocortex 0.0.1 protection_replica=1`. Replication copies the retained
encrypted journal and original files to a second directory and publishes
a separate recovery receipt. It runs once per invocation. Use storage
that can survive loss of the primary and keep the trusted receipts and
keys separately.

Supply the primary destination alias and all retained key aliases. Choose
a different destination alias with 1–48 lowercase ASCII letters, digits or
hyphens, beginning with a letter. For example, `standby-2` resolves through
`HC_BACKUP_DEST_STANDBY_2`. Create private directories for the destination
and receipts before running the command. Vamp forwards destination and key
aliases and any original store aliases so the operator can reject overlapping
directories when those stores are available. The original database and live
file store can be offline.

```sh
umask 077
mkdir -m 700 /mnt/standby/replica /mnt/trusted/replica-receipts
export HC_BACKUP_DEST_STANDBY_2=/mnt/standby/replica
vamp db protection replicate protection-state standby-2 /mnt/trusted/replica-receipts --json
```

Check for `status` equal to `verified` in `data.protection`. Inspect
`timeline` for coverage and the latest copy ID. `uploaded` and `reused`
count encrypted files. `uploaded_bytes` counts only new transfers.
Repeating the same request with unchanged retained files reuses them
and returns the same generation.

Save the 64-character `generation` from the verified result independently.
It names a directory containing `hc-recovery.json`. Preserve its exact
name and protect the receipt from replacement. After losing the primary,
configure the secondary destination and the retained key aliases. Replace
`GENERATION` with the saved value and `ID` with a copy ID selected from
the timeline.

```sh
recovery=/mnt/trusted/replica-receipts/GENERATION
vamp db protection timeline "$recovery" latest --json
vamp db protection drill "$recovery" 3600 600 --json
vamp db history inspect "$recovery" ID
vamp db history recover "$recovery" ID latest recovered
```

This portable set supports read-only recovery operations. Allow private
scratch space for verification and use a new directory for the restore.
The drill reports lag as `unmeasured` because it cannot observe the live
writer. Repeat replication after new exports to keep the second copy current.

#### Manage and retire replica generations

Managed retirement requires a development operator whose
`protection --replica-retention-version` reports
`hemocortex 0.0.1 protection_replica_retention=1`. To use it, register
two dedicated **empty** private directories after applying the protection
policy and before the first transfer. Use fresh directories if an existing
replica already contains data. Keep the primary state, destinations and
keys available when managing the replica. This example starts with a
freshly applied policy for manual replication. The first `tick` creates
the retained primary export.

```sh
umask 077
mkdir -m 700 /mnt/standby/managed /mnt/trusted/managed-receipts
export HC_BACKUP_DEST_MANAGED=/mnt/standby/managed
receipts=/mnt/trusted/managed-receipts
vamp db protection replica-init protection-state managed "$receipts" --json
vamp db protection tick protection-state --json
vamp db protection replicate protection-state managed "$receipts" --json
vamp db protection replica-list protection-state managed "$receipts" --json
```

After registration, each manual transfer or configured replication tick
records the verified generation. `replica-list` reports up to 256
generations in publication order, oldest first. Read `data.protection`
for the generation IDs, copy counts, publication times and file sizes.
`unique_files` and `unique_bytes` count each registered encrypted file
once. During an interrupted retirement these totals may include removed
files. Keep the inventory private. If `pending` is present, review the
interrupted plan and resume it with the same generation and approval.

Choose an older `GENERATION` from the list. The newest generation and
the scheduler's `last_replica` are protected. Substitute the complete
64-character lowercase hex ID. Before retiring a generation you have
saved independently for recovery, [verify and save its replacement](#verify-the-newest-managed-replica-without-the-primary).

```sh
vamp db protection replica-preview protection-state managed "$receipts" GENERATION
```

Paste the plain output into Studio's **Review replica retention** form.
For scripts using `--json`, extract `data.protection` from the command
envelope first. The read-only report has `status` set to
`preview` and omits the `approval` field entirely. The generation IDs,
coverage intervals and file counts are the same as in a plan for the
same inventory. Keep these details private.

**Retirement can shorten recovery coverage.** Compare `oldest_ns` and
`through_ns` with `replacement_oldest_ns` and `replacement_through_ns`.
Verify that the replacement covers the times you need before approving.
`files` and `bytes` describe the encrypted files to remove, including
`original_bytes`. Other generations still need the files counted by
`shared_files` and `shared_bytes`, so those remain available. When ready
to retire that generation, request a fresh plan and review it again.

```sh
vamp db protection replica-plan protection-state managed "$receipts" GENERATION --json
```

Use the reviewed generation and its exact 64-character `approval` for
`APPROVAL`. The operator rechecks the approval before retirement. After
an interruption, retry the same command. If the plan has changed, review
it again before using a new approval.

```sh
vamp db protection replica-expire protection-state managed "$receipts" GENERATION APPROVAL --json
vamp db protection replica-list protection-state managed "$receipts" --json
```

After success, confirm `status` is `retired` in the expiry report and
check the remaining inventory. The retired receipt moves to
`.retired-GENERATION`. Its original directory no longer provides a
recovery set. Rehearse recovery from the replacement generation.

#### Verify the newest managed replica without the primary

Use a trusted operator whose `protection --replica-head-version` prints
`hemocortex 0.0.1 protection_replica_head=1`. This read-only command works
with a managed replica registered by `replica-init`. Keep the trusted
receipts directory, the replica destination and the required key files
available. The primary database, policy state and original store can be
offline.

Replace `KNOWN_GENERATION` with a 64-character lowercase hex generation ID
saved independently when replication succeeded. It must still be
registered. Supply the **receipts root** as the first argument.

```sh
export HC_BACKUP_DEST_MANAGED=/mnt/standby/managed
receipts=/mnt/trusted/managed-receipts
vamp db protection replica-head "$receipts" managed KNOWN_GENERATION --json
```

Check `status` is `verified` under `data.protection`. The operator checks
the saved ID and publication order, then verifies the newest registered
generation. Compare `known_publication` with `publication` and save the
returned `generation` independently. A saved ID establishes a lower bound.
An older copy of the entire receipts directory can still omit later
publications. Keep your independent record current.

Review `timeline.id` and `timeline.through_ns`. The reported `age_ns` is
the elapsed time between that publication and `sampled_ns`, including
any idle time. Without the live writer, `recorded_lag` is `unmeasured`.
Use the returned generation and copy ID to rehearse recovery.

```sh
vamp db protection drill "$receipts/GENERATION" 3600 600 --json
vamp db history recover "$receipts/GENERATION" ID latest recovered
```

#### Require a replica before primary expiry

To make replication part of scheduled exports, include both replica
aliases in the protection policy. The following example keeps the newest
two exports and requires a verified secondary copy before expiring older
primary files.

```json
{"version":1,"destination":"offsite","keyRef":"backup-key","intervalSeconds":3600,"retainCopies":2,"replicaDestination":"standby-2","replicaReceipts":"recovery"}
```

Use the separate private directories from the previous example. Set
`HC_BACKUP_DEST_STANDBY_2` and `HC_BACKUP_RECEIPTS_RECOVERY` to their
absolute paths on the host running the scheduler. Keep the primary
destination and all required keys available there. Both aliases are
required together and the secondary destination must differ from the
primary. Paths and key material stay outside the policy.

Run the usual `plan` and review `replica_vault_id` and
`replica_receipts_id` with the proposed expirations before `apply`.
Each due `tick` verifies the replica before removing expired primary
files. A successful replica appears in `status` as `last_replica`. Keep
that generation ID independently with the recovery instructions.

If `replica_pending` is true, the newest primary export still needs
replication. A previous `last_replica` may describe older coverage.
Preserve the primary files, restore access to the configured storage and
keys, then retry `tick`. To finish after cancellation, review the last
retained copy ID in `status` and use `cleanup` with that ID. Verify the
result with `status` and rehearse recovery from the new generation.

#### Follow numbered recovery windows

On a new policy, set `followWindows` to a number from 2 to 64 together
with `retainSeconds`. Use a server configured for numbered archives.
Start with the first archive directory and its corresponding trusted status
file. For example, set `"followWindows":8` on the seven-day policy above.

```sh
mkdir -m 700 numbered-state
vamp db protection plan protection.json archives/1 receipts/1.json numbered-state
vamp db protection apply protection.json archives/1 receipts/1.json numbered-state APPROVAL
vamp db protection tick numbered-state
vamp db protection status numbered-state --json
```

Review `archive_parent_id` and `status_parent_id` before applying the
approval. Inspect `current_window` in the plan and status to see which
window is selected. Only policies with `followWindows` include
`"expiry_scope":"current_window_only"` in the plan and apply reports.
Their expiry lists cover the known publication in that window. A single
`tick` can catch up by verifying later numbered windows and expire
additional copies in the same run. Check `status` afterward and verify
coverage separately with `timeline`.

#### Check recorded lag

Use a trusted operator whose `protection --lag-version` prints
`hemocortex 0.0.1 protection_lag=1`. Supply the local schedule state and
a goal of 1 to 31536000 whole seconds. This example allows five minutes.

```sh
vamp db protection lag protection-state 300 --json
```

The check reads the recorder history and trusted status without running
an export or restore. Keep the source available. The target is the latest
protected primary copy unless the policy requires a replica. For that
policy, set the configured receipts alias, such as
`HC_BACKUP_RECEIPTS_RECOVERY`. The operator uses the last recorded replica
even when the primary is ahead. Vamp forwards only `HC_BACKUP_RECEIPTS_*`
aliases. No vault or decryption key is required.

**Check `data.protection.alert` even on exit 0.** It is true when the
schedule is inactive, replication is pending or the goal is missed or
unmeasured. Inspect `status`, `active`, `replica_pending` and `target`.

- When measured, `observation.lag_ns` is the age of the first recorded
  publication beyond the protected sequence. It is zero when the two
  sequences match, even after a long idle period. Compare
  `pending_sequences` and `first_pending_ns` across samples.
- When `status` is `unmeasured`, `observation` is null. Check `reason`
  for `no_copy`, `receipt_unavailable`, `source_unavailable` or
  `clock_regression`.

The result covers recorded publications only. A saved status can miss
newer writes. Verify client acknowledgments separately and run a
[recovery drill](#rehearse-a-retained-recovery-window) to check that
the backup still opens.

#### Rehearse a retained recovery window

Use an operator whose `protection --drill-version` prints
`hemocortex 0.0.1 protection_drill=1`. Provide the encrypted destination
and key aliases and enough private scratch space to restore the latest
retained copy. The drill can run with the source database and original
store offline. Vamp withholds all `HC_BACKUP_ORIGINALS_*` aliases.

```sh
vamp db protection drill protection-state 3600 600 --json
```

The two goals are recorded lag and restore duration in whole seconds,
each from 1 to 31536000. In this example, allow an hour of recorded lag
and ten minutes for the recovery checks. The drill leaves the schedule,
retained copies and live data unchanged. Check `data.protection.id`,
`checks`, `original_bytes`, `recorded_lag` and `restore_time`.

`recorded_lag` measures the age of the first recorded publication beyond
the protected sequence. It is zero when the trusted observation matches
the copy. If the live history cannot be verified, `observed` is null and
`recorded_lag` is `unmeasured`. A saved status alone cannot establish
current writer health. `duration_ns` measures recovery and verification
on this machine. A completed drill can report `missed` or `unmeasured`
with exit 0. Check both findings before claiming a goal was met.

#### Include external originals

For a journal with Hemocortex's local object catalog, use an operator that
supports external originals. Choose a new protection state directory.
Set `HC_BACKUP_ORIGINALS_MEDIA` to the absolute path of the private object
store and add the matching alias to the policy before planning.

```json
{"version":1,"destination":"offsite","keyRef":"backup-key","intervalSeconds":3600,"retainCopies":4,"originals":"media"}
```

Keep the object store separate from the journal history, status file,
policy state and encrypted destination. Supply the same alias to the
scheduler. Review `originals_id` in the plan. Verify that `tick` reports
`external_originals` and check `object_count`, `object_bytes` and
`object_digest` on the retained copy. A database-only export cannot
recover external files.

When moving a copy, include **both** `hc-history-ID.hcb` and
`hc-originals-ID.hcb`. Keep the trusted receipt and original key separate.
Use `vamp db history inspect` and `recover` as above. Recovery no longer
needs the original store. It creates `database.hcx` and an `objects/`
directory containing the versions visible at the selected publication.
Choose a time before a deletion if you need the earlier story and its links.

#### Hold local originals for a branch

Before a branch starts using a shared object store, protect the versions
it needs from collection. Use a schedule with external originals and an
operator whose `protection --branch-version` prints
`hemocortex 0.0.1 protection_branch=1`. Set the schedule's destination,
key and originals aliases. Choose the exact UTC nanosecond time for the
branch as a nonnegative decimal integer without leading zeros. The
operator rejects `latest`. Branch names start with a lowercase ASCII letter
and allow up to 48 lowercase ASCII letters, digits and hyphens in total.

```sh
vamp db protection branch-plan protection-state draft-1 1798783500000000000 --json
```

Hemocortex verifies the historical SQL snapshot and finds the exact
versions of all live originals at that point. Check `branch`, `at_ns`,
`sequence`, `copy_id`, `objects` and `bytes` under `data.protection`. Use
the review's private `approval` for `APPROVAL` with the same arguments.

```sh
vamp db protection branch-hold protection-state draft-1 1798783500000000000 APPROVAL --json
vamp db protection branch-list protection-state --json
```

Confirm `held` and check `data.protection.branches` before relying on
the hold. Each schedule supports up to 16 branch names and 4,096 objects
across its holds. Each hold covers at least one object and at most 1 GiB.
The hold protects local payloads until explicit release. Branch creation
and backup retention remain separate.

Release only after the branch stops using these originals or you verify
an independent copy. Keep the destination and originals aliases available.
Review the release plan and use its separate `approval` for `RELEASE_APPROVAL`.

```sh
vamp db protection branch-release-plan protection-state draft-1 --json
vamp db protection branch-release protection-state draft-1 RELEASE_APPROVAL --json
vamp db protection branch-list protection-state --json
```

Confirm `released` and check the remaining holds before planning collection.

#### Expire a local branch hold

Use a timed hold only for a trusted job that reads through the Hemocortex
branch reader. Keep manual holds for readers that the operator cannot
drain. Check that `protection --branch-lease-version` reports
`protection_branch_lease=1`. Set `point_ns` to a covered publication in
UTC Unix nanoseconds. Choose a deadline in UTC Unix seconds within 365 days.

```sh
expiry=$(($(date -u +%s) + 600))
vamp db protection branch-lease-plan protection-state news "$point_ns" "$expiry" --json
```

Review the file count, bytes, sequence and `data.protection.lease.expires_at`.
Use that plan’s private approval without recalculating the deadline.

```sh
vamp db protection branch-lease protection-state news "$point_ns" "$expiry" APPROVAL --json
vamp db protection branch-list protection-state --json
```

Confirm `held` and give the local host the returned `lease.id` to identify
this hold. The host must authorize each read. The ID grants no access.
The deadline stops new reads. A protection tick releases expired holds once
readers have closed, including between backups. To retry cleanup explicitly,
keep the destination and originals aliases and run the following commands.

```sh
vamp db protection branch-reap protection-state --json
vamp db protection branch-list protection-state --json
```

Check `data.protection.expired` and the remaining list. A busy reader can
defer cleanup. Early release uses the separate release review above. Always
start a fresh collection review after a hold changes. These commands do
not extend backup retention, remove the original or release quota.

#### Collect one retired original offline

Use a trusted operator whose `protection --original-retention-version`
prints `hemocortex 0.0.1 protection_original_retention=1`. Enable
`hc_objects.RETIREMENT_SCHEMA` after the object catalog in the application.
Keep the retirement ledger. The example uses project 8 and upload 12.

1. In an authorized owner session, remove references to the exact object
   version, keeping restrictive foreign keys in place. A cascading reference to
   the versions table blocks retirement. Call
   `hc_objects.retire(object, grace_seconds)` and save the returned upload
   ID. The file still counts against quota.
2. Use one active schedule with `originals` and `retainSeconds`. Export
   the final retirement window and retain it through grace and review.
   Rotate the journal, capture the successor window and keep both copies.
   Supply the destination, key, original store and any required replica
   receipt aliases. Wait for the grace period and close the writer.
3. Review the exact original against the closed journal. Use positive
   decimal project and upload IDs without leading zeros.

```sh
vamp db protection original-plan protection-state app.hcx 8 12 --json
```

Check the object, revision, bytes and both recovery IDs under
`data.protection`. The `retired_at` and `eligible_at` timestamps are Unix
seconds. Positive grace starts no earlier than the verified publication
rounded up to a whole second. With the writer still closed, use the exact 64-character
lowercase hex `approval` from that review.

```sh
vamp db protection original-collect protection-state app.hcx 8 12 APPROVAL --json
```

Collection removes only the reviewed local payload. After a `collected`
receipt, finish any other approved collections against that closed journal.
Reopen the owner's session and call `hc_objects.release_retired(12)`
to release the quota charge. Keep the retained backup and keys for recovery.
Retry an interrupted collection with the same approval and private state.
Use a fresh recorder and schedule when restarting the application.

#### Collect an original protected by several schedules

For a store registered to multiple schedules, use a trusted operator
whose `protection --original-group-version` prints
`hemocortex 0.0.1 protection_original_group=1`. The single-state
`original-plan` and `original-collect` commands refuse a shared store.
Every schedule must protect the same journal and original directory.
Keep each retirement window and its verified successor through review,
including any required replica. Supply the destination, key, original
store and replica receipt aliases for every schedule.

Create an owner-only `group.json` listing all 2 to 16 distinct state
directories by absolute path. The first state holds the collection
receipt. Keep this order for review, collection and retries.

```json
{"version":1,"states":["/private/daily/state","/private/hourly/state"]}
```

After grace expires, close the writer and pause timer invocations while
leaving the policies active. Run the plan before collecting any bytes.

```sh
vamp db protection original-group-plan group.json app.hcx 8 12 --json
vamp db protection original-group-collect group.json app.hcx 8 12 APPROVAL --json
```

Review the upload, object version, bytes and eligibility time under
`data.protection`. Match each entry in `schedules` to the file order and
verify its destination alias, protected copy, replacement and replica
status. Schedules may share a destination alias. Every copy ID must be
distinct. Replace `APPROVAL` with the exact group approval. If interrupted,
retry with the same group, journal and approval. Only release the owner's
quota after receiving `collected`, as above. Preserve the backups and keys.

#### Retire a cancelled schedule from a shared store

Cancelling stops exports but keeps the schedule registered. To remove it
from future collection reviews, use a trusted operator whose
`protection --schedule-version` prints
`hemocortex 0.0.1 protection_schedule=1`. Retirement is permanent. Each
store supports up to 256 completed retirements.

Use the same owner-only `group.json` as above. Include **every** registered
state, including the one to retire. The first other entry is the successor.
In this example `/private/daily/state` retires and `/private/hourly/state`
takes over. Supply the destination, key, originals and any required replica
receipt aliases for all schedules.

Release any branch holds on the departing schedule once branch use ends
or you verify an independent copy. Then cancel the schedule.

```sh
vamp db protection cancel /private/daily/state
```

Close the writer. Verify fresh replacement exports for the closed
journal and pause timer invocations. The successor must cover all
retained exports of the departing schedule and provide a verified
replica if the departing policy requires one. Review the proposed
handoff with the complete group and the cancelled state path.

```sh
vamp db protection schedule-plan group.json app.hcx /private/daily/state --json
```

Under `data.protection`, check the distinct `retiring` and `successor`
state fingerprints. Their destination aliases may match. Confirm the
successor's recoverable interval from `oldest_ns` through `through_ns`,
its `sequence` and `replicated` status, and the number of `remaining`
schedules. The departing schedule's `copies` stay available for recovery.
`receipts` counts completed single and group collections recorded there,
up to 4,096. Keep the guard file in the private media directory. It
preserves those collection IDs even when the retired state is offline.

Replace `APPROVAL` with the exact private `approval` from that review.

```sh
vamp db protection schedule-retire group.json app.hcx /private/daily/state APPROVAL --json
vamp db protection status /private/daily/state --json
```

If interrupted, retry with the same approval, unchanged group file and
original paths. Once confirmed, `status`, `tick` and `cancel` report
`retired`. The state cannot be reactivated. Keep the state, backups,
receipts and keys while their recovery points are needed. Preserve the
retirement guard with the live original directory. For future collections,
use a new group file listing the remaining schedules, or use
`original-plan` with the sole remaining state.

#### Preview original collection in Studio

With the writer closed, choose the command for your store. These commands
repeat the live recovery checks without removing the original or returning
a collection approval. Use a trusted operator whose
`protection --original-preview-version` prints
`hemocortex 0.0.1 protection_original_preview=1`.

```sh
# One protecting schedule
vamp db protection original-preview protection-state app.hcx 8 12

# All schedules protecting a shared store
vamp db protection original-group-preview group.json app.hcx 8 12
```

Paste only the preview JSON into the owner's Studio page at
`/local/backup/original`. With `--json`, copy only `data.protection`.
Keep the private plan, group file, paths, keys and approval on the operator
host. Check the upload, object version, bytes and eligibility time. For
each schedule, compare the destination, both copy IDs and replica status.

Before collecting, rerun the preview with the same inputs and compare
`review_id` with Studio. The operator computes this ID as the lowercase
hex SHA-256 digest of `hc-original-review-1/` followed by the private plan
approval. The ID cannot authorize collection. If the report changes, stop
and review the new evidence. Only the corresponding `original-plan` or
`original-group-plan` supplies the approval for collection.

#### Measure allocated storage before removal

Use a trusted operator whose `protection --space-version` prints
`hemocortex 0.0.1 protection_space=1`. Each command runs the corresponding
preview checks and measures the files on the local filesystem. The commands
leave the files in place and issue no approval.

```sh
# With the writer closed, choose the original command for your store
vamp db protection original-space protection-state app.hcx 8 12 --json
vamp db protection original-group-space group.json app.hcx 8 12 --json

# For an older managed replica generation
vamp db protection replica-space protection-state managed "$receipts" GENERATION --json
```

Read `data.protection` with `--json` or the plain report without it.
For an original, compare `allocated_bytes` with the logical length in
`original.bytes`. A group measures the same local payload once, so
`shared_allocated_bytes` is zero. For a replica, `allocated_bytes` covers
files selected for removal and `shared_allocated_bytes` covers files still
needed by other generations. Compare these with `replica.bytes` and
`replica.shared_bytes`.

To review allocation in Studio, paste the complete plain output without
`--json` into the original or replica review form. Keep the approval
from the separate plan on the operator host.

The filesystem reports allocation in 512-byte units. Sparse files can
occupy zero blocks. Snapshots and shared storage can retain blocks after
deletion, so the report cannot predict how much free space will increase.

### Review v2 content offline

Set `VAMP_HC_MAINTAIN` to an absolute path to a trusted development
operator whose `content --version` prints `hemocortex 0.0.1 content=1`.
These commands read local files without opening an application, importing
records or applying schema changes. Vamp passes the operator an empty
environment. Keep the input files private.

Save this example as `content.json`.

```json
{
  "format": "hemocortex-schema",
  "version": 2,
  "tables": [{
    "name": "stories",
    "kind": "rich_text",
    "blocks": ["paragraph", "image"],
    "marks": ["bold", "row"],
    "columns": [
      {"name":"cover","kind":"image","alt":"required"},
      {"name":"gallery","kind":"image","many":true,"max":4},
      {"name":"download","kind":"file","accept":["application/pdf"]}
    ]
  }]
}
```

Save one field value in `gallery.json`. Each use has a stable key and
references an exact asset version in project 8.

```json
[
  {"key":"left","asset":{"project":8,"id":3,"version":1},"alt":"A lantern"},
  {"key":"right","asset":{"project":8,"id":3,"version":1},"decorative":true}
]
```

```sh
vamp db content review content.json --json
vamp db content validate content.json stories gallery 8 gallery.json --json
```

Review returns the version, table and column counts and content capabilities.
Validation returns the table, field, kind, project and counts of placements
and row links. For a rich text document, use `body` as the field and pass
the document's JSON file. The project must be a positive decimal integer.

The default output is the operator's JSON receipt. With `--json`, read
`data.content`. Exit 2 indicates invalid input. Exit 1 indicates an
operator or report failure. Offline validation cannot confirm referenced
rows or files exist, authorize access or deploy the schema.

### Recover access on an offline journal backup

Set `VAMP_HC_MAINTAIN` to the absolute path of a trusted development
operator whose `recovery --version` prints `hemocortex 0.0.1 recovery_access=1`.
Use a private journal backup and an absent destination under a private,
writable parent with room for a full temporary restore.

```sh
vamp db recovery plan journal-backup recovered access.json
vamp db recovery apply journal-backup recovered access.json APPROVAL
vamp db recovery plan studio-backup clean-studio studio
vamp db recovery apply studio-backup clean-studio studio APPROVAL
```

For embedded access, use an owner-only version 1 JSON file with `epoch`,
`members` and `shares` covering **every project**. The epoch must exceed
every previously issued epoch. Omitted memberships and shares are removed.
If the backup uses external originals, append the private originals
directory to both commands, after the approval on apply. For Studio, the
literal `studio` invalidates old clients, sessions, requests and file links
and pauses automation. Studio takes no originals argument.

Plan rehearses the restore in a disposable copy. Review its counts and
checks, then replace `APPROVAL` with that plan's exact approval and keep
the same inputs. Apply prepares a new directory and leaves it offline.
Keep any incomplete directory isolated. Plain output is the operator's
JSON receipt. With `--json`, read `data.recovery`. Exit 2 indicates invalid
usage and exit 1 indicates an operator or report failure.

#### Save a counts-only preview for standalone Studio

Use a trusted operator whose `recovery --preview-version` prints
`hemocortex 0.0.1 recovery_access_preview=1`. Keep the approval-bearing plan
on the operator host. In a private directory, use fresh filenames and save
plain command output for both steps.

```sh
umask 077
vamp db recovery plan journal-backup recovered access.json > private-plan.json
vamp db recovery preview private-plan.json > access-preview.json
```

If you already ran plan with `--json`, save only the `.data.recovery`
object to the owner-only plan file, preserving field order and exact
integers. A prepared receipt cannot be used as a plan.

Paste **only `access-preview.json`** into standalone Studio at
`/local/backup/access`. Compare the displayed review ID and counts with
the preview generated on the trusted host. The preview omits the approval,
private paths, grants and input digests. It describes the saved rehearsal.
Apply still checks the original inputs and requires the private approval.

#### Recover a deleted SQL child while preserving its current parent

Select a trusted `VAMP_HC_MAINTAIN` whose `recovery --related-version`
prints `hemocortex 0.0.1 recovery_related=1`. Use two private embedded
journal backups and an absent destination under a private writable
parent. The earlier journal must be a strict prefix of the current one.
This workflow handles one deleted child with one required parent
reference. It excludes Studio and databases with external originals.

Keep both JSON inputs owner-only, separate and outside both archives.
`access.json` supplies the complete, newer access authority for every
project, including the selected owner's role. Prepare `selection.json`
from trusted host configuration. This example recovers comment 41 as
73 when its only payload fields are `parent_id` and `note`.

```json
{
  "version": 1, "project": 8, "owner": 12, "role": 1, "row": 41, "replacement": 73,
  "child": {
    "role": 1, "table": "comments", "create": true,
    "visible": ["id", "revision", "parent_id", "note"],
    "editable": ["parent_id", "note"]
  },
  "parent": {"role": 1, "table": "stories", "visible": ["id", "revision"]}
}
```

Use distinct tables keyed by `(project, owner, id)`. The child grant
must allow creation and expose and permit edits to every payload field.
Both grants must expose `id` and `revision`. Reserve a fresh replacement
ID. Keep the selection within 16 KiB. See the [Hemocortex recovery
requirements](https://github.com/VampiricHQ/hemocortex/blob/main/docs/operations.md#recover-a-related-sql-row).

```sh
umask 077
vamp db recovery related-plan before current recovered access.json selection.json > private-related.json
vamp db recovery related-preview private-related.json > related-preview.json
vamp db recovery related-apply before current recovered access.json selection.json APPROVAL
```

Review the project, table names, IDs, source revision, payload count,
parent revisions, access counts and checks in the private plan. A newer
parent remains at its current revision. The child starts at revision 1.
Replace `APPROVAL` with the plan's exact approval and keep all inputs
unchanged. Apply leaves the prepared directory offline. After a lost reply,
an identical retry returns `replayed` only for a matching published copy.
Keep any incomplete copy isolated.

For Studio, run `related-preview` on the private plan. If you used
`--json` for planning, save only the `.data.recovery` object, preserving
exact integers and field order. Paste **only `related-preview.json`**
into standalone Studio at `/local/backup/access`. The version 3 preview
shows numeric IDs, revisions, access counts and checks. It omits table
names, owner identity, row contents, archive digests and approval.
Compare its review ID with the trusted operator's output. Apply still
requires the original private approval.

#### Find incoming references before choosing rows

Use `graph-incoming` to find which rows in an earlier backup referenced
one parent. Select a trusted operator whose `recovery --incoming-version`
prints `hemocortex 0.0.1 recovery_incoming=1`. Use the same two embedded
journal backups and current access file as for related-row recovery.
The operator needs a private, writable parent directory for `current`
to rehearse access on disposable copies. The search leaves both backups
unchanged.

Save an owner-only `incoming.json` of at most 64 KiB outside the backups.
Supply current grants for the parent and 1 to 15 distinct child tables.
Each child table must be different from the parent and reference it
directly. Read grants exposing `id`, `revision` and every foreign key ID
are sufficient. This example looks for comments that referenced story 7.

```json
{
  "version": 1, "project": 8, "owner": 12, "role": 1,
  "parent": {"role": 1, "table": "stories", "visible": ["id", "revision", "section_id"]},
  "row": 7,
  "children": [
    {"role": 1, "table": "comments", "visible": ["id", "revision", "story_id", "section_id"]}
  ]
}
```

```sh
vamp db recovery graph-incoming before current access.json incoming.json --json
```

Read `data.recovery.matches` in child and row order. For example,
`{"child":1,"row":41,"revision":4,"links":[1],"current_revision":0}`
means comment 41 referenced the story through its first declared
foreign key and is now absent. Child numbers follow the
order of grants in `children`. The search stops with an error above
64 matches. It never expands to other tables or issues an approval.

For the parent and each match, `revision` comes from the earlier backup.
A zero `current_revision` means the ID is absent in the current backup.
A positive value means the ID exists. The row may have changed, lost
the link or been replaced. Review these results before explicitly
selecting rows for recovery.

#### Find the parents of a deleted row

Use `graph-outgoing` when you know the child ID and need the parent IDs
for your recovery selection. Select a trusted operator whose
`recovery --outgoing-version` prints `hemocortex 0.0.1 recovery_outgoing=1`.
Use the same private backups, scratch space and current access file as
for [incoming references](#find-incoming-references-before-choosing-rows).

Save an owner-only `outgoing.json` of at most 64 KiB outside the backups.
Provide the child grant and one grant for each distinct direct parent
table, up to 15. Use current read grants exposing `id`, `revision` and
the foreign key IDs. This example starts from comment 41.

```json
{
  "version": 1, "project": 8, "owner": 12, "role": 1,
  "child": {"role": 1, "table": "comments", "visible": ["id", "revision", "story_id", "section_id"]},
  "row": 41,
  "parents": [
    {"role": 1, "table": "stories", "visible": ["id", "revision", "section_id"]},
    {"role": 1, "table": "sections", "visible": ["id", "revision"]}
  ]
}
```

```sh
vamp db recovery graph-outgoing before current access.json outgoing.json --json
```

Read `data.recovery.links` in foreign key declaration order, up to 16
entries. Each `parent` number counts from one in the supplied `parents`
array. Two keys pointing to the same row produce two entries. In this
example, story 7 has `current_revision` zero and is missing. Section 5
went from revision 2 to 6. A current ID can have been reused, so check
the record before keeping it. Search story 7 separately to follow its
own links. Discovery leaves the backups unchanged and issues no approval.

#### Recover several connected SQL rows

Use a trusted `VAMP_HC_MAINTAIN` whose `recovery --graph-version` prints
`hemocortex 0.0.1 recovery_graph=1`. The two embedded journal backups,
new destination and current access authority follow the same rules as
single-child recovery. Save the selection in a separate owner-only
`graph.json` of at most 64 KiB, outside both backups.

Select 2 to 16 rows for one project, owner and current role. In this
example a deleted comment points to a deleted story. Both point to a
section that an editor has since updated. The replacement IDs 73 and 18
are reserved for the new rows. A zero replacement keeps section 5 at its
current revision.

```json
{
  "version": 1, "project": 8, "owner": 12, "role": 1,
  "rows": [
    {"row": 41, "replacement": 73, "grant": {
      "role": 1, "table": "comments", "create": true,
      "visible": ["id", "revision", "story_id", "section_id", "body"],
      "editable": ["story_id", "section_id", "body"]
    }},
    {"row": 7, "replacement": 18, "grant": {
      "role": 1, "table": "stories", "create": true,
      "visible": ["id", "revision", "section_id", "title"],
      "editable": ["section_id", "title"]
    }},
    {"row": 5, "replacement": 0, "grant": {
      "role": 1, "table": "sections", "visible": ["id", "revision"]
    }}
  ]
}
```

Use grants from trusted host configuration. Reuse the same grant for
each appearance of a table. Include `id`, `revision` and every foreign key
ID in its visible fields. For restored rows, require creation rights and
make every payload field visible and editable. Put a restored row first.
Include every referenced parent explicitly. Select any incoming children
you want to restore individually. All selected rows must connect without
cycles. Retained rows may reference only other retained rows. The limit is
16 references per row and 64 overall.

```sh
umask 077
vamp db recovery graph-plan before current recovered access.json graph.json > private-graph.json
vamp db recovery graph-preview private-graph.json > graph-preview.json
```

Review the table names, replacements, revisions, access changes and
checks in the private plan. The operator restores parents first and
rewrites references to their new IDs. Each restored row starts at
revision 1. The plan lists rows in selection order. Each `parents` entry
is a one-based row number in that list. Repeated numbers mean multiple
foreign keys point to the same row.

Paste only `graph-preview.json` into standalone Studio at
`/local/backup/access`. The version 4 preview numbers tables in order of
first appearance. Compare its review ID with a fresh preview generated
on the trusted host. With `--json`, extract only `data.recovery` before
saving either document, preserving exact integers and field order.

```sh
vamp db recovery graph-apply before current recovered access.json graph.json APPROVAL
```

Use the private plan's exact `approval`. The public review ID cannot
authorize recovery. Keep all input files and paths unchanged. A successful
apply leaves the new directory offline. An exact retry verifies the same
output and reports `replayed`. Keep incomplete copies isolated.

#### Discover links to text and composite keys

Use version 2 of the private incoming or outgoing search file when at
least one table lacks a scoped integer ID. The operator must report
`recovery_key_search=1` for `hc_maintain recovery --key-search-version`.
Keep the current grants and expose each primary key component,
revision and required link. To start at a text or composite primary key,
replace `row` with a `key` array such as
`[{"field":"language","text":"en"},{"field":"slug","text":"tide"}]`.
Follow primary key order and omit project and owner. Keep a positive
`row` when starting at an integer ID.

Use the same read-only `graph-incoming` or `graph-outgoing` command.
The first `key_widths` value describes the selected table. The rest
follow the grant order. Zero means an integer ID. A private key appears
as `row` zero and a one-based `entry` number. Repeated links to one
parent share that number. A current revision indicates presence only.

If you need the actual keys, choose a new private directory per search.

```sh
umask 077
vamp db recovery graph-incoming-keys before current access.json incoming.json private-children --json
vamp db recovery graph-outgoing-keys before current access.json outgoing.json private-parents --json
```

Each directory receives one owner-only `keys.json`. Compare its
`incoming` or `outgoing` report with `data.recovery`. Entry 1 means
`keys[0]` in that same file. After review, copy only the needed
`source` arrays into the private selection. Keep these files away
from Studio. The commands do not choose replacement keys or issue
approvals. Discard partial outputs and retry with fresh paths.

#### Recover a row with a text or composite key

The same three commands support a version 2 `graph.json` with 1–16 rows.
Use a development operator reporting `recovery_graph_key=1` for
`hc_maintain recovery --graph-key-version`. Include at least one row
selected by its scoped primary key. Keep version 1 for integer IDs alone.

Supply the current table grant on each row. For a table without an integer
ID, replace the two numeric fields with a `key` object like this one.

```json
{
  "source": [{"field":"language","text":"en"},{"field":"slug","text":"tide"}],
  "replacement": [{"field":"language","text":"en"},{"field":"slug","text":"morning-tide"}]
}
```

Follow primary key order, skipping the required project and owner fields.
Use one to four required text or integer components. Supply a fresh tuple
for a missing row or an empty replacement array for an unchanged parent.
The operator rewrites the selected
children's links and records both types of recovery receipt atomically.

Compare the values in the private selection before approving. The version 5
preview shows only the key width and decision for each such row. Under
`--json`, pass only the `data.recovery` preview to Studio. Keep the input
and plan private. Reusing the preview's review ID as approval fails.

#### Find deleted Studio rows

Use a trusted `VAMP_HC_MAINTAIN` whose `recovery --list-version` prints
`hemocortex 0.0.1 recovery_row_list=1`. Compare two private standalone
Studio journal backups, with the earlier journal a strict prefix of the
current one. Allow space for a temporary restore in the current backup's
private, writable parent. Select a project by ID and a table by ID or its
name in the earlier backup. Names start with a lowercase ASCII letter
and use at most 48 lowercase ASCII letters, digits and underscores.

```sh
umask 077
vamp db recovery row-list before current 8 stories > comparison.json
vamp db recovery row-list before current 8 4 title.txt > filtered.json
```

For an exact title match, prepare an owner-only regular file outside both
backups. Store the nonblank UTF-8 title in up to 160 bytes, with no trailing
newline. Pass only the file path. Filtering narrows
the deleted entries while keeping the counts for the whole table. Output
uses numeric IDs and omits titles, field values, names and paths. The
table can have up to 100 rows in each backup.

Inspect the returned table ID and sorted deleted row IDs. A `candidate`
still needs a full rehearsal. Other entries explain why the row cannot
currently be selected, with `schema_changed` taking precedence over
`already_recovered`, `owner_changed` and `table_full`.

To bind a rehearsal to the reviewed backups and table, use the numeric
table and row IDs and append the report's `comparison_id` to `row-plan`.
Both commands use the same list-capable operator.

```sh
vamp db recovery row-plan before current recovered 8 4 17 COMPARISON_ID > private-row-plan.json
```

Vamp checks the comparison against both returned journal digests, the
project and the table. A new backup requires a fresh comparison. The
comparison ID grants no permission to apply. Continue with `row-preview`
and `row-apply` below using the private plan and its approval.

#### Recover one deleted Studio row

For a plan without a comparison ID, a preview or an apply, choose a trusted
`VAMP_HC_MAINTAIN` whose `recovery --row-version` prints
`hemocortex 0.0.1 recovery_row=1`. Use two private standalone Studio journal
backups. The earlier journal must be a strict prefix of the current one.
In this example project 8, table 4 and row 17 identify the deleted row.
Use a fresh destination and private filenames under a writable private parent.

```sh
umask 077
vamp db recovery row-plan before current recovered 8 4 17 > private-row-plan.json
vamp db recovery row-preview private-row-plan.json > row-preview.json
vamp db recovery row-apply before current recovered 8 4 17 APPROVAL
```

The operator rehearses a new copy of **current** with Studio access reset
and automation paused. It requires the row to be absent and checks the
table definition, policy and owner against the earlier backup. The row
and cells receive a fresh row ID. Review the selected IDs, source version,
new ID, visibility policy, exposed cell count and feed notification before
applying. The preview contains these details and counts without field
values, owner identities or the approval. Paste only `row-preview.json`
into standalone Studio at `/local/backup/access`.

Keep the plan private. Replace `APPROVAL` with its exact approval, never
the preview's review ID. As with access recovery, save only `.data.recovery`
if using `--json`. Apply leaves the prepared directory offline. After a
lost reply, repeat the identical command to verify the published copy.
`replayed` confirms the same result. Keep a partial or changed directory
isolated and review again before using a new destination.

### Inspect worker activity on a journal backup

Use a private journal backup created with `hc_maintain backup` and a
trusted development operator whose `worker --version` prints
`hemocortex 0.0.1 worker_activity=1`. The backup's parent directory must
be private, writable and have room for a temporary restore. The operator
inspects the restored copy and removes it afterward. It does not run
handlers, replay jobs or change the source backup. Vamp passes no
credentials or application environment.

```sh
export VAMP_HC_MAINTAIN=/opt/hemocortex/hc_maintain
hc_example --job-activity example-jobs
vamp db worker activity example-jobs/backup 8 publish 1
vamp db worker activity example-jobs/backup 8 publish 1 --json
```

Supply a positive project ID, a handler of 1–64 lowercase ASCII letters,
digits, underscores or hyphens and an event version from 1 to 65535.
The default output is a JSON report. With `--json`, read `data.worker`.
The report groups up to 4,096 jobs by phase and includes the 16 newest
sequence numbers, ages and retry timing. It omits event IDs and payloads.
Treat the remaining scope and timing information as private.

Times are Unix seconds. Leases and schedules reflect the saved journal
evaluated at `sampled_at`. Later live changes are outside the report.
Zero generation and timeout indicate the generic worker. Exit 2 indicates
incorrect usage. Exit 1 covers backup, operator and report failures.

### Inspect a query on a journal backup

Use a trusted development build of `hc_maintain` whose `explain --version`
prints `hemocortex 0.0.1 explain=1`. Use a private, verified journal backup
directory on a machine authorized to read its full contents. Keep the
SQL file and diagnostics private. The
[Hemocortex invoice example](https://github.com/VampiricHQ/hemocortex/blob/main/docs/query-diagnostics.md)
creates the snapshot used here.

```sh
umask 077
export VAMP_HC_MAINTAIN=/opt/hemocortex/hc_maintain
printf '%s\n' 'SELECT public_id FROM invoices WHERE amount_minor = 9007199254740993' > read.sql
vamp db explain plan invoice-snapshot read.sql
vamp db explain analyze invoice-snapshot read.sql --json
```

Both commands verify and replay the backup. `plan` estimates the access path
for one unordered, single-table read without executing the query. `analyze`
executes one bounded read. On the two-invoice fixture the indexed predicate
visits one row. Replacing it with `due_day = 21243` visits two rows in a scan.

Recent development builds of the operator also accept one read-only
`WITH` query that ranks rows from a single table. The outer read may
filter, order and page those rows. Keep the query in the same file and
omit the SQL `EXPLAIN` prefix. Planning estimates base access. Analysis
counts visits to the base table and the ranked result. The index trial
does not support this form.

Supply one UTF-8 `SELECT` file up to 16 KiB, without placeholders or compound
reads. Analysis allows up to eight sources and 4,096 rows. The reported
duration excludes replay. Vamp passes no backup credentials or application
environment. Reports include a query fingerprint and access statistics.
They omit SQL, identifiers and result values. Fingerprints can still
reveal usage patterns.

The default output is the operator's redacted JSON. With `--json`, inspect
`data.explain.estimate` for plans or `data.explain.measured` for analysis.
Exit 2 covers invalid arguments and unreadable or oversized input files.
Exit 1 covers unsupported reads, invalid backups and operator failures.

#### Try a proposed index

Use an operator whose `explain --trial-version` prints
`hemocortex 0.0.1 explain_trial=1`. To test the invoice due date lookup,
save the read and the proposed index in separate files.

```sh
printf '%s\n' 'SELECT public_id FROM invoices WHERE due_day = 21243' > due.sql
printf '%s\n' 'CREATE INDEX invoices_by_due ON invoices(due_day)' > index.sql
vamp db explain trial invoice-snapshot due.sql index.sql --json
```

The operator runs the same read twice on one verified backup, building
the proposed index in memory between reads. It rejects changes to the
result rows or their order. The backup and the live database stay
unchanged. Vamp passes no credentials and reports no SQL or row values.

Use two regular UTF-8 files of at most 16 KiB each. Supply a single-table
`SELECT` and one plain `CREATE INDEX` on that table. Use 1–64 columns
and a table with at most 4,096 rows. The trial rejects unique, conditional,
partial and duplicate indexes. Exit 2 covers input files and command usage.
Exit 1 covers rejected trials and operator failures.

With `--json`, compare `data.explain.before.measured` and
`data.explain.after.measured`. On the two-invoice example the scan visits
two rows and the new index prefix visits one. Both return one row.
`same_rows` must be true. `build_ns` measures the build in nanoseconds.
`order_bytes` counts eight bytes per entry for the logical order buffer,
16 bytes here. It excludes keys, the catalog, build scratch space and
allocator overhead. A single trial cannot establish production speed or
write cost.

### Review PostgreSQL compatibility

Use a trusted development build of `hc_maintain` with PostgreSQL preflight
version 1. Set the same absolute executable path used by `vamp db backup`.
Provide a UTF-8 file of declarations and representative reads in dependency
order. The helper checks the text locally without opening a database or
executing SQL. No app or Cloud login is needed.

```sh
export VAMP_HC_MAINTAIN=/opt/hemocortex/hc_maintain
vamp db pg capabilities
vamp db pg preflight schema.sql > review.json
vamp db pg verify schema.sql review.json
```

Keep the original stdout document for CI. A change to the input, even
whitespace, the capability pins or the report requires a new review.
Protect reports because they contain object identifiers and digests.
For the Vamp envelope, add `--json` and read `data.pg`. Save the plain
command's output for `verify`.

| Exit | Meaning |
| --- | --- |
| 0 | The capability request succeeded or every finding is direct. |
| 1 | A blocked review is on stdout. If no report is present, check the tool diagnostic. |
| 2 | Check the arguments, input or stale review. |
| 3 | Review the required translations on stdout. |

The initial scope covers a subset of `CREATE TABLE`, `CREATE INDEX` and
`SELECT` with integer bindings. Check `capabilities` for the exact limits.
Read the [Hemocortex guide](https://github.com/VampiricHQ/hemocortex/blob/main/docs/postgresql-preflight.md)
for the current scope and example inputs.

### Reset the SQLite test database

In the development build, stop test processes and run `vamp db reset --environment test --json` from the app. Review `data.database_path`. Stopping here leaves the target untouched. To proceed, repeat the command with `--confirm` and the exact absolute path from the preview. The CLI builds and seeds a replacement in a private directory, checks the result and reports the previous database under `data.files` if one existed.

Only the local SQLite writer at `tmp/test.sqlite3` is supported. A busy file, journal, alias or failed migration or seed stops replacement. Development databases, custom paths, replicas and Hemocortex are excluded.

## Validate fixtures in a generated app

Run these commands from a fresh generated app. Each resource registers a typed builder and a dependency list under `test/sample_data/`.

```sh
vamp generate resource Post title:str
vamp generate resource Comment post:references body:str
vamp db fixtures load --json
```

Expect `data.labels` to contain `post` then `comment` and `data.count` to be 2. Running the last command again produces the same result. The comment uses the inserted post's ID. Edit sample inputs in `posts_tests.blood` and `comments_tests.blood`. Keep fixture payloads fictional. Leave the generator markers in `registry_tests.blood` intact.

The command validates labels and dependencies before opening a new disposable SQLite database under `tmp/`. It applies migrations, then inserts every fixture in one transaction using the app's validations. Fixture effects record events without delivering anything. A failed child rolls back the parent. Follow the reported source path to repair a missing dependency, cycle or invalid input. The output omits fixture contents and process logs.

The command removes its database on exit. It takes no database or environment overrides. It leaves both development and ordinary test data alone. Use `vamp db seed` for persistent sample rows in a prepared database.

## Cache public HTML fragments

Night Journal caches only the HTML it can show an anonymous reader. Each request repeats the visibility query first. The cache key covers the application, environment, generation, locale, full page or frame, template revision, target, page offset, selected records and stylesheet URL. The public list and detail page never share entries with the editor. Forms, editor links, cookies and tokens stay out of the cache.

Run these commands from `framework/journal/` with the local `vamp` binary on PATH.

```sh
vamp db prepare
vamp cache clear --json
vamp db prepare --environment test
vamp cache clear --environment test
```

The SQLite command switches the app and environment to a new generation in one statement. Its first result is generation 2. Requests in another namespace keep their keys. A clear leaves previous entries unreachable until bounded cleanup removes them. The command refuses unknown environments and custom database paths. Install the [migration](https://github.com/VampiricHQ/web/blob/main/framework/journal/database/changes/004_create_fragment_cache.blood) before using it. A missing database stays absent.

For another public projection, start with [the Journal reader](https://github.com/VampiricHQ/web/blob/main/framework/journal/app/actions/public_cache.blood) and [its database operations](https://github.com/VampiricHQ/web/blob/main/framework/journal/config/cache.blood). Capture a key after permission and publication checks. Include every contributing version and bump the template revision when the view changes. Pass the next scheduled visibility change as `FragmentLifetime.transition_ms` in Unix milliseconds. Supply a shorter TTL when needed. Skip caching when a dependency is unknown. Use the original lookup slot for a late fill. Render normally when a read or write fails.

Journal advances list and detail revisions in the same transaction as a public change. After commit it sends the event and evicts older revisions. An interrupted eviction leaves stale keys inaccessible. The SQLite owner serves worker requests through its bounded queue. PostgreSQL uses the same migration. Each fill stores at most 256 KiB and reclaims at most 16 expired rows.

Use `MemoryFragments` with explicit clock ticks for deterministic tests. See [the cache contract](https://github.com/VampiricHQ/web/blob/main/framework/web/cache_tests.blood) for get, put, fetch, delete and expiry and [the integration tests](https://github.com/VampiricHQ/web/blob/main/framework/journal/test/cache_tests.blood) for visibility, rollback and shared workers.

## Verify and reproduce a SQLite schema

From a migrated app, run `vamp db verify --json` and `vamp db schema dump`.
The CLI compares ordered migration identities and the live catalog against
a clean replay by your compiled app. Dump writes `database/schema.json` atomically.
A second dump of the same schema has identical bytes. Add that file and the
original migrations to source control.

Use `vamp db schema load` in a clean copy with no target database. The CLI
checks the file against a fresh replay before publishing a database. The
snapshot never supplies executable SQL. Existing targets, PostgreSQL, views,
triggers, generated columns, expression or partial indexes and migrations
that leave rows in the replay are refused. Keep fixture data in seeds.

## Plan a compensating migration

On the primary development writer, `vamp db rollback VERSION` writes a new forward migration. It requires a reviewed declaration at `database/compensations/NNN.json`. For version 2 named `index_posts` that created `CREATE INDEX posts_title ON posts (title)`, add this declaration at `database/compensations/002.json`.

```json
{"version":2,"migration":"index_posts","inverse":"drop_posts_title_index","check":"exact_index","index":"posts_title","table":"posts","columns":["title"]}
```

```sh
vamp db rollback 2 --dry-run --json
vamp db rollback 2
vamp db status
```

Preview reads source only and reports `live_verified` as false. Applying the plan checks the latest applied entry, registry, pending work and exact index definition under the migration lock. It writes `database/changes/003_drop_posts_title_index.blood` and registers it. Review both edits before `vamp db migrate`, then run `vamp db verify`. The new migration rechecks the index inside its transaction before dropping it. The original migration and its history remain intact.

Only ordinary non-unique SQLite indexes on named columns are supported. Use the exact spelling shown above, or consistently double-quote each identifier. List multiple columns in order with a comma and space. Changed definitions, unsupported inverse operations, later registrations and repeated compensation requests are refused.

## Select a database

`vamp db prepare --db primary` uses the same writer as `vamp db prepare`.
The Journal example also registers an archive in `config/databases.blood`.
Run `vamp db status --db archive --json` to see its name and pending versions.
Selecting `--environment test` keeps both writers out of the development files.
Use either `--db NAME` or `--database PATH` in a command. A path override
always uses the primary registry.

| Journal writer | Development file | Registry | Snapshot |
| --- | --- | --- | --- |
| primary | `storage/databases/development.sqlite3` | `database/migrations.blood` | `database/schema.json` |
| archive | `storage/databases/archive_development.sqlite3` | `database/archive_migrations.blood` | `database/archive_schema.json` |

Each writer has an independent lock and applied history. Archives in the
Journal example support schema operations on SQLite. The server and seed
commands use the primary writer. Leave PostgreSQL settings in private files.
The CLI never routes a migration to a replica.

Select a group once per request or job. Pass the selection through related
operations. Writes and transactions pin later reads to the writer for that
operation. Authorization and schema checks always use the writer. Only a
named stale-tolerant read can choose a replica. Configure a read-only
database identity before using that endpoint. The live PostgreSQL test
checks read privileges and proves an insert fails at the database. A grouped
query or transaction spanning writers or shards must fail before issuing SQL.

For another app, return the declarations as JSON from the internal
`metadata databases` command. Register the selected migrations before opening
the writer. The app receives the resolved path with `--database` and, for
a secondary registry, the validated name with `--db`. Start with the Journal
files above and `journal/config/boot.blood`. New apps use `primary` without
extra declarations.

From the framework root, run `blood test vamp/databases_tests.blood` and
`blood test --engine native journal/test/databases_tests.blood`. With the
[PostgreSQL test tools](https://github.com/VampiricHQ/web/blob/main/framework/README.md#database-adapter-checks), run
`VAMP_TEST_PG=1 blood test --engine native web/databases_tests.blood`.

## Run a task in a generated app

With a Post model in a new app, register and run a reader count.

```sh
vamp generate task CountPosts
vamp tasks --json
vamp db prepare --environment test
vamp runner CountPosts --environment test --json
vamp runner CountPosts '{"id":1}' --environment test --json
```

`tasks` lists signatures without opening a database. `runner` accepts one JSON object up to 4 KiB and defaults to `{}`. Omit secrets from command arguments and public results. Use the same `--environment` and `--database` options as `db prepare`. An undeclared key, duplicate key, wrong type or invalid ID fails validation. A task declared with `writes: true` in `config/tasks.blood` requires `--write`. Keep the generated test and signature in sync with any changes.

In a terminal, `vamp console` builds the app once. Type `help`, `tasks`, `routes`, `run NAME [JSON]`, `write NAME [JSON]` or `exit`. Enter a JSON object directly without shell quotes. End of input exits. The console accepts only named operations. For automation use `vamp runner`.

`vamp dbconsole [--database PATH]` opens an existing local development database in the installed SQLite client. It requires a terminal and a client supporting `-noinit`, `-safe`, `-readonly` and `-nofollow`. Use `.quit` to exit. From `framework/` run `blood test vamp/runner_tests.blood` and `blood test --engine native test/runner_smoke_tests.blood`.

## Find the code behind a request

Run `vamp middleware` to see the request entry order and `vamp initializers` for startup order. Each row lists a name and source file. The CLI reads app metadata without running the startup steps. Add `--json` for the ordered `data.hooks` list. The journal applies the response steps in reverse order even after a handled failure.

Use `vamp context Post --json` or `vamp context --route 'GET /posts/42' --json` to find the reader rule, view, migrations and one focused test. Follow the suggested test command in `next`. The route selector uses the app router and returns the pattern without concrete parameters. The app reports all declared routes, including optional local editor routes marked with `editor`.

Use `vamp context Post --field title --explain --json` before a field edit.
Read `data.focus` for the test argument vector, action names, effects and
source positions. A declaration matches a field reported by Blood. A
`possible` hit is a whole-word match to review. The first page favors one
location in each file. Repeat the query with `--cursor VALUE` while
`remaining` is positive. Start again if a source or registration changes.

The default Post answer fits in 12 lines and its JSON fits in 2 KiB on the
two-resource fixture. Missing files or a failed build mark the map incomplete
and suggest a full check. The CLI reads files afresh and omits source text.
With a local Web recording, [follow a request](docs/context-trace.md) with
`vamp context --route 'GET /api/v1/posts/42' --trace 57 --json`. The
development build links the route, database spans, job attempts and
delivery outcome to a focused test.

From the framework root, use `vamp context --command 'generate scaffold'`
to locate the command registration, planner, templates and tests without
starting an app.

Use `vamp routes --resource Page --limit 5` to narrow a list, `vamp stats` for counts and `vamp about` for versions. The default route limit is 25. Choose 1 through 100. In the development CLI, `--offset N` skips N matching routes after filtering. For example, `vamp routes --limit 100 --offset 100 --json` reads the second page. `data.truncated` counts routes still to come and `next` suggests the next page. A failed build returns its diagnostic and marks the result incomplete. The CLI includes only conventional paths it can find and skips the old binary.

## Find and check an editor behavior

In a new full-stack app, start with an editable text field and preview the
binding before applying it. Skip scaffold generation if Post already exists.

```sh
vamp generate scaffold Post title:str
vamp generate behavior TitleFeedback --resource Post --dry-run --json
vamp generate behavior TitleFeedback --resource Post
vamp check
vamp test test/title_feedback_tests.blood
vamp context Post --explain --json
vamp docs interactivity
```

Inspect `data.behaviors` for the selected resource. Each entry names the
frame, owner view, declaration, input, output, hint rule, focused test and
required host capabilities. The default context omits these details.
The generated hint starts neutral. Bind the app's own rule in
`app/interactions/title_feedback.blood` and add its cases to the focused test.
Keep the HTML form usable without a browser host. Server validation decides
whether to persist a write.

Both `vamp check` and `vamp check --changed` verify registered bindings after
the Blood check. They read the generated registration and declaration
without executing application code. For `VAMP_BEHAVIOR_BINDING`, follow the
reported path. Keep one keyed entry per editor in `config/interactions.blood`.
In `app/pages/posts.blood`, restore `let binding = editor_behavior("Post")`.
Pass `local` as the fifth argument of the matching text control. Keep
`$attrs` on the form and `$feedback` inside it. Both local target names
come from the registered binding. If the generator
reports `app_edits`, review the change in that view. Run the checks again.

Scaffold text fields default to a required textarea. When the server
should handle blank values, keep `local` in the fifth position and pass
an explicit presentation as the sixth argument. For example, the
generated Journal uses a single-line title and a multiline body.

```blood
let fields = [
    vamp_web.form_control("title", .Text, values[0], invalid == "title", local, .ServerLine("Enter a title.")) ?? return http.Response.status(500),
    vamp_web.form_control("body", .Text, values[1], invalid == "body", local, .ServerArea("Enter the body.")) ?? return http.Response.status(500),
]
```

Both controls keep their label and local binding. A rejected field
gets focus and references its escaped error message. Supply a literal
message in a generated view so the binding checker can read the call.

Generate one behavior per scaffold editor. Existing apps without a
`config/interactions.blood` registry still generate ordinary forms. To opt
in, copy that file from a new full-stack app with the same namespace.
Preview generation and apply the returned view guidance by hand. Run
`vamp destroy behavior TitleFeedback --dry-run` before reversing the
change. The generator leaves edited files in place.

## Create an independent app

These choices describe Vamp CLI 0.0.19. Run `vamp new journal`
in a terminal. Press Enter to accept the first
choice at each step or type a number. JSON API asks for a database and
skips the two browser questions.

| Prompt | 1 · Enter | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Mode | Static site | Server (full stack) | JSON API | | |
| Database | Hemocortex + Studio | Pages in code for static sites, SQLite for servers | | | |
| Frontend | Automatic | Preact | HTML and CSS | Wasm islands | Blood Wasm v1 |
| Styling | daisyUI with Tailwind | Tailwind only | | | |

Four Enters give the same project as `vamp new journal --yes`. Choosing
2 at every prompt gives `vamp new journal --full-stack --preact --style tailwind`.
Use `--yes` for the defaults or write out the choices for a script.
HTML apps include [page metadata](#audit-seo-and-accessibility). Add `--no-seo`
to either form to omit the package and its editable adapter. JSON APIs
already omit them. Downloaded `--example` projects keep their pinned source.

| Choice | Command for CI and agents | Output |
| --- | --- | --- |
| Wizard defaults | `vamp new journal --yes` | Same as `--static --hemocortex --style daisyui` |
| [Static site](STATIC.md) | `vamp new coast --static` | Fixed pages in Blood, HTML and CSS in `dist/` |
| [Preview the export](STATIC.md#preview-the-exported-files) | `vamp preview [--port PORT]` | Serve `dist/` locally after a build |
| [Static blog starter](STATIC.md#build-from-hemocortex) | `vamp new myblog --static --hemocortex` | HTML, CSS and published posts with covers and galleries |
| Full stack | `vamp new garden --full-stack` | Server, SQLite and automatic enhancement |
| Full stack with Hemocortex | `vamp new garden --full-stack --hemocortex` | The same server backed by Hemocortex |
| JSON API with Hemocortex | `vamp new catalog --api --hemocortex` | Hemocortex and a JSON service without browser dependencies |
| JSON API | `vamp new catalog --api` | SQLite service for independently managed clients |

For a site or full-stack app, omit the frontend flag for
[automatic enhancement](https://github.com/VampiricHQ/web/blob/main/framework/web/ISLANDS.md).
Plain pages load no scripts. Typed toggle and copy controls share a small
Blood Web tap script. The CLI discovers portable components in
`app/interactions/NAME.blood` with a matching `NAME_island()` binding and
`test/NAME_tests.blood`. Render the component and call `page.host()?` once in
the view. Only pages that mount a component request its Wasm group.

Choose `--islands` to start with working examples. Try
`vamp new reading --static --hemocortex --islands` for an archive reading
goal or `vamp new garden --full-stack --hemocortex --islands` for a server.
The CLI carries the pinned Blood Web scripts and their MIT license. Use
`vamp doctor --browser` to check the Wasm tools before building islands.

Use `--wasm` for the original Blood client, `--no-wasm` for HTML and CSS
or `--preact` for Preact. Preact adds an editable reading control in
`public/frontend/application.js`. Choose `--style tailwind` for Tailwind
alone or keep the precompiled daisyUI and Tailwind default. The optional
`vamp add daisyui` extension adds typed components.

Explicit template flags, `--dry-run`, `--json`, a set `CI` variable or
redirected input or output skip the prompts. Outside the wizard, a bare
`vamp new journal` uses `--yes`. The legacy unattended form with only
`--local WEB` still creates an HTML-only server. Specify the same flags in
your preview and generation commands.

The installed bundle supplies the Web and Server packages. To work from
a checkout, pass `--local WEB` or set `VAMP_WEB` to its `framework/web`
directory. For example, with `WEB` set to that absolute path, run

```sh
vamp new garden --full-stack --no-wasm --local "$WEB" --dry-run --json
vamp new garden --full-stack --no-wasm --local "$WEB"
cd garden
vamp check
vamp test
vamp build
vamp db prepare
vamp server --port 0
```

The starter has an empty route registry plus `/assets/vamp.css`. It includes
Tailwind and daisyUI, a short AGENTS.md and a project-local Vampiric skill.
The CLI copies the web and sibling server packages into `framework/` as independent
Blood workspace members. It locks dependencies, checks the staged project and
runs the boot tests before publishing. Track package.lock and generator receipts.
This full-stack example creates the database at `vamp db prepare`.

Use a new destination. Preview never invokes Blood or creates the directory.
For template maintenance, edit files under `templates/app/`, refresh the
[source build workspace](#build-from-source) and run
`blood run tools/templates/main.blood` from its root. Add `-- --check` to
detect a stale bundle. Copy the updated `framework/vamp/templates/packed.blood`
back to `templates/` in this repository. The packer takes both stylesheets
from the journal so generated applications work without an asset build.

## Moving an existing project to 0.0.8

This alpha release changes the layout that generators and updates expect.
Commit your work and back up the database first. Create a fresh project of
the same type alongside the original. Keep its framework files, workspace
and generator receipts together. Bring over your app code, tests, dependencies
and custom settings, following these paths.

| Earlier path | New path | What belongs here |
| --- | --- | --- |
| `vendor/vamp_web`, `framework/vamp_server` | `framework/vamp_web`, `framework/vamp_server` | Code managed by `vamp web update` |
| `db/migrate` | `database/changes` | Changes to tables and columns, in order |
| `db/migrations.blood`, `db/schema.json` | `database/migrations.blood`, `database/schema.json` | List of changes and a snapshot of the table structure |
| `db/seeds.blood` | `database/starting_data.blood` | Records to start with |
| `app/policies`, `test/policies` | `app/permissions`, `test/permissions` | Who can do what and the tests for those rules |
| `app/behaviors`, `config/behaviors.blood` | `app/interactions`, `config/interactions.blood` | What happens when someone uses the page |
| `test/fixtures` | `test/sample_data` | Example records for tests |

New development databases live in `storage/databases/`. An existing
development database in `tmp/` is still recognized. If both exist, choose
one with `--database`. Keep test databases in `tmp/`. Check your data and
run `vamp check`, `vamp test` and `vamp web update --dry-run` before switching
over. A folder rename alone leaves old paths in manifests and receipts.

## Update Vampiric Web in one project

Run `vamp web update` from a project or one of its subdirectories. Use
`vamp web update --dry-run --json` to preview every path. The command
checks the latest stable Vamp release on GitHub and uses its matched Web
and Server modules. If the installed bundle matches that release it can
reuse those sources. A newer compatible release runs from a verified
temporary bundle. Your global launcher, templates, database, and published
files stay in place. Use `vamp update` separately to upgrade the global tools.

Generated applications track framework files in `.vamp/generators/new.json`.
Small static sites can instead commit a `vamp-web.lock.json` containing
`{"format":1,"files":[{"path":"framework/vamp_web/package.blood","sha256":"…"}]}`
with one entry per managed module, including the package manifest.
Use the lowercase SHA-256 digest of each original file. The smaller
manifest keeps its selected dependencies. New modules outside that list
need explicit review when a release adds dependencies.

The updater refuses local edits, downgrades and incompatible major
versions. It checks a staged copy with `blood check --frozen` before applying
changes. Run the project's tests and rebuild before deployment.
`vamp web update --offline` uses the local runtime. To preview a matching
checkout explicitly use `vamp web update --local /path/to/framework/web --dry-run`.

When the server adds a direct Blood TLS dependency, the plan also removes
the obsolete HTTP-to-TLS grant from `workspace.blood` and adds the toolchain
ref to the existing TLS entry in `package.lock`. The commit, hash and other
package pins stay unchanged. The update leaves HTTP as the default.

## Upgrade a generated application

To [try local Web, Server, extension or Studio changes](docs/trial.md)
first, use `vamp trial`. It repeats the selected tests on the original
pins in a second disposable app.

In a development build, [`vamp upgrade`](docs/upgrade.md) previews
project changes against your installed distribution. It can also stage
a Blood rewrite and verify the candidate with frozen CI and a release
rehearsal before applying edits.

On Linux x64, run `vamp update` to install the
[latest published release](https://github.com/VampiricHQ/cli/releases/latest).
Inside a generated app this also updates its runtime and template. Commit
or back up your app first, including `framework/`, `package.lock` and
`.vamp/generators/new.json`.

```sh
vamp update --dry-run
vamp update
vamp doctor
```

| Command | What changes |
| --- | --- |
| `vamp update --dry-run --json` | Checks GitHub and previews the proposed installation and app changes. Downloads and runs a verified candidate in a temporary directory when needed. |
| `vamp update --cli-only` | Installs the CLI and its bundled libraries. Use this anywhere to leave app files alone. |
| `vamp update --offline` | Updates just the app from the installed distribution or `VAMP_WEB`. The older `vamp app update` command also uses this local path. |
| `vamp update --local /path/to/framework/web` | Uses a matching local checkout for the app and skips the GitHub check. |

**What gets installed.** The updater uses `curl` over HTTPS and requires a
writable directory containing the `vamp` launcher. It checks the asset size
and SHA-256 against GitHub’s release metadata, verifies every archive member
against the bundled manifest, and checks the executable’s version. This
trusts the project’s GitHub release and the local toolchain. A source build
without a bundled runtime installs the distribution even at the same version.
An up-to-date distribution skips the download and still checks the app.

New versions go under `.vamp-releases/` beside the launcher. Vampiric switches
the launcher atomically and prints the path of its saved predecessor. If an
app upgrade fails, the updater restores the previous launcher. To roll back
manually, move the saved file or link back over the launcher and restore your
app backup. Keep the corresponding version directories while you need them.
No shell configuration changes are required. Use `vamp docs upgrade` for help.

**Review the plan.** `vamp update --dry-run --json` lists paths, operations
and conflicts without invoking the compiler. Both runtime packages must match
the CLI. A runtime refresh can add, replace or retire Blood files owned by the
generator under `framework/vamp_web` and `framework/vamp_server`. An edited or
untracked file there stops the upgrade. Move custom code into the app or an
extension, restore the original, and preview again. Downgrades, major-version
jumps and unknown templates are refused.

**Apply and verify.** When changes are needed, Vampiric stages a copy, checks
the frozen dependencies, runs tests and builds a release for the app’s target.
Static Studio projects verify the exporter with the CLI's sample stories in
a temporary Hemocortex database. This check leaves the project's database,
page metadata and published files alone. Run `vamp seo audit` and
`vamp lighthouse` in the updated app to check your own content.
Keep Blood 0.0.30, Clang and the locked dependencies available locally.
HTML apps need their compiled
CSS and WebAssembly apps need the tools listed by `vamp doctor --browser`.
The CLI rechecks inputs before publishing and writes the receipt last. Your
extension pins, editable starters, data and existing build outputs stay in
place. Run a repeat preview to confirm the update and rebuild for deployment.

Template 1 apps also receive the template 2 boot fix for padded database
paths, a regression test and a guide link in an unmodified `AGENTS.md`.
Reconcile boot edits first. Database preparation remains separate. Review
`vamp db status` and use `vamp db prepare` only when required. To revert,
restore the saved app tree, including the lockfile and receipt, and use its
matching CLI.

### Shipping the next version

Keep the CLI, web and server package versions in sync. Build and verify the
[release archive](dev/tools/package_cli/README.md) from a clean checkout.
Publish the matching `vamp-X.Y.Z-linux-x64.tar` asset on the `vX.Y.Z`
GitHub release before marking it latest. Use a new version for each build.
A runtime-only
release can use the existing update path. If generated boot code must
change, add a reviewed transition in `update.blood` and a previous-version
fixture before raising `APP_TEMPLATE`. Keep the receipt format version
separate. From `framework/`, run the following checks before release.

```sh
blood test --engine native vamp/update_tests.blood vamp/update_runtime_tests.blood vamp/update_verification_tests.blood
blood test --engine native test/update_smoke_tests.blood
```

## Generate a resource with a composite key

```sh
vamp generate resource Membership tenant_id:i64 user_id:i64 --key tenant_id,user_id
vamp generate resource Assignment tenant_id:i64 user_id:i64 job_id:i64 title:str --key tenant_id,user_id,job_id --parent membership
vamp generate scaffold Enrollment tenant_id:i64 user_id:i64 title:str --key tenant_id,user_id
vamp db migrate
vamp test
```

`--key` takes two to four distinct required `i64` fields in identity order. The generated model replaces the synthetic ID with a typed key and a primary key over all parts. Only positive decimal values are accepted. Pass the entire key and an explicit access predicate to scoped model operations. Public readers deny access until you change the policy. A linked resource requires the registered parent's complete key as its ordered prefix. Its generated joins check both scopes and its migration declares one multi-column foreign key.

An Enrollment at `/enrollments/4/7` has the same identity in its links, fixture, `/editor/enrollments/4/7/new` and `/editor/enrollments/4/7/edit`. The local editor reads identity only from the path and rejects identity fields in the body. Its fixed local access policy is for development. Restrict both creation and existing-row access to the authorized tenant before exposing any editor elsewhere.

Composite support is limited to generated resources and standalone HTML scaffolds. Keep `--parent` on a resource, use one immediate parent and avoid ordinary references, generated tasks, API or field generators on this model. With no `--key`, the existing single-ID convention applies.

## Reverse a generation

Use `vamp destroy scaffold Post --dry-run --json` in an app before applying the same command without `--dry-run`. The CLI reconstructs the original generator output from its receipt, checks ownership and refuses changed files or shared registrations. It checks the remaining app in a temporary workspace before making any deletion. Only the newest migration can be removed and only while pending in the default development database. A preview leaves that database check for apply time. No rollback or SQL deletion occurs.

## Inspect a derive

Run `vamp expand PostInput --json` inside an app to see the declaration and derived members. Add `--full` to include the implementation source. `vamp_web.FormFields` reads the required string, integer and Boolean fields on the input type. It leaves authorization, storage defaults and validation to the named application functions.

## Use Vampiric Icons

Run `vamp add icons` in an HTML app. The generated `app/pages/vamp_icons.blood` helper returns `html.Html`. Use `extension_icon("bat")` beside text or `extension_icon("night-search", alt: "Search", size: 18)` for a named image. [Browse the catalog](https://vampiric.dev/icons/) and use names without the `vi-` prefix. Images use embedded SVG data URLs. See [vamp_icons](https://github.com/VampiricHQ/vamp_icons) for motion, content security policy and redistribution notes.

## Build responsive images

Run `vamp add image` in the app. Put public JPEG, PNG, WebP and still AVIF
originals in `app/images/`. Install ImageMagick 7 on the build host for
stills. For AVIF, also install `avifdec` and `avifenc` from libavif. Run
`vamp assets build` or `vamp build`. The generated `extension_image` helper
renders the active manifest's width candidates. Studio cover and gallery
records get responsive markup automatically during export.

For record uploads, run `vamp generate storage`, `vamp generate variants`
and `vamp db migrate`. Build `APP.worker.main` as `tmp/bin/vamp-variants`
and run `vamp jobs work`. Declare a `vamp_image.Field`, use its slot for the
POST endpoint's `image_field` and render `image_file(field)` in a multipart
form. The generated `app/actions/vamp_images.blood` supplies `image_request`,
`stage_images`, `save_record_images` and `record_image`. The
[tested action](https://github.com/VampiricHQ/vamp_image/blob/main/examples/record_images.blood.in)
saves the parent and queues both sizes in one database transaction. Configure
your session, authorization and storage providers before enabling private
downloads. The owner-level `save_image` helper remains available.

Both build and
server variants apply orientation and preserve animated WebP frames. AVIF
inputs produce AVIF variants. The private AVIF worker needs the libavif
tools in `/usr/bin`. The CLI grants `vamp_image` filesystem and process
access for the worker.
Use `attachment_image` to render ready variants. See the
[image guide](https://github.com/VampiricHQ/vamp_image#server-actions-and-private-storage)
for worker setup, limits, S3 and upgrades.

## Publish a local asset bundle

From the app root, list browser-ready files in `app/assets/manifest.json`.
Use an array of exact, relative names, for example
`["vamp.css","art/cover.png","fonts/reader.woff2"]`. Copy the image and font
to those paths under `app/assets/`. Names are case sensitive. Regular CSS,
PNG, JPEG, WebP, GIF, AVIF, WOFF, WOFF2, TTF and OTF files are supported.
Do not add scripts, SVG, source maps, or credentials. The source is private
until named in the declaration.

`vamp.css` names the precompiled Tailwind stylesheet shipped in
`public/assets/vamp.css`. The corresponding `app/assets/vamp.css` is its
build recipe. Both include daisyUI unless you chose `--style tailwind`.
Vamp copies ready-to-serve bytes and does not run CSS plugins.
An app without a declaration uses only the shipped stylesheet.

```sh
vamp assets build --json
vamp assets build
vamp assets clean --json
```

Build computes a SHA-256 filename for each distinct file and extension.
Names in `public/assets/manifest.json` sort by logical name, independent
of declaration order. A failed build leaves the previous manifest active.
A successful rebuild records replaced files as expired. Clean checks
ownership and content before removing expired files. It leaves current
assets, unrelated files and the original stylesheet alone. Run clean
after older application instances and cached documents are retired.

### Package the Blood client

`vamp assets build --wasm --json` publishes the [portable v1 client](https://github.com/VampiricHQ/web/blob/main/framework/client/README.md)
with the ordinary assets in one manifest. Journal already declares the
required workspace members. The flag needs Blood 0.0.30, Clang with wasm32
support, `wasm-ld` (or `BLOOD_WASM_LD`) and `wasm-validate` on PATH.
`vamp doctor --browser --json` checks the compiler and linker separately.
Apps with a generated `clients/browser/main.blood` and its
`// vamp:browser v1` marker use this toolchain for `vamp build`,
`vamp assets build` and `vamp ci`. Their sample module exposes a title
hint through the v1 ABI. The [static starters](STATIC.md#choose-a-frontend)
include a browser host in `clients/browser/start.js`. In a full-stack app,
connect your own host to the form events and keep server validation
authoritative. HTML-only builds work without the Wasm tools.

When an app [registers a behavior](#find-and-check-an-editor-behavior),
`vamp` stages the checked registry and registered declarations in an
isolated Blood workspace. This path needs no application-owned client
package. The server, views and unregistered files stay out of the build.
All registered definitions must pass `blood check` without platform
capabilities. The v1 host dispatches only `title_feedback`. Other bindings
are checked and included in the registry, pending a host interface that
can select a behavior.

To opt into Journal's blank-title decision, copy
`framework/journal_rules/{package,title}.blood` into `journal_rules/`
in your app. Add `"journal_rules"` to the workspace members and
`Dep { name: "journal_rules", caps: [] }` to the application dependencies.
Run `blood pkg lock`. In `app/interactions/title_feedback.blood`, replace
the neutral hint with the shared rule.

```blood
priv fn title_feedback_hint(value: str) -> bool {
    journal_rules.check_title(value) is .Blank
}
```

Use the same rule for server validation and add blank and valid cases to
`test/title_feedback_tests.blood`. Run `vamp test test/title_feedback_tests.blood`
before publishing the client.

For an app without registrations using Journal's standalone example,
copy `client/{package,main}.blood`
and `journal_rules/{package,title}.blood` from `framework/` to those same
paths under the app root. Add `"client"` and `"journal_rules"` to the
existing `members` list in `workspace.blood` and run `blood pkg lock`.
Keep the package files as distributed. The two source files implement
the example's title validation. Only those four inputs are staged.
Never put credentials or privileged providers there.

Run the following inside Journal or the prepared app.

```sh
vamp assets build --wasm --json
vamp assets build --json
vamp assets clean --json
```

The first command builds in a private workspace without the application
or server. It runs `wasm-validate`, then checks the seven typed exports,
the unshared memory and the absence of imports and a start function.
It does not execute application code. The integration test separately
calls the version export in Wasmtime. An unavailable linker reports
`VAMP_WASM_LINKER`. A rejected interface reports `VAMP_WASM_ABI`.
Failure leaves the previous manifest active.

The optional file takes one of the 256 entries and shares the 16 MiB
bundle limit. Keep `vamp.wasm` out of `app/assets/manifest.json`. Only
the fingerprinted URL serves the module. Journal's pages request zero Wasm
bytes by default. The [dedicated WebKitGTK test host](https://github.com/VampiricHQ/web/blob/main/tools/webkit/README.md#test-the-packaged-client)
recognizes Journal's opted-in Post forms. A missing or incompatible module
leaves ordinary submission in place.
The second command retires the module. The third removes unchanged
retired files, so wait for old readers to finish before cleaning.

To verify publication from `framework/`, run
`VAMP_TEST_WASM=1 blood test --engine native test/wasm_assets_tests.blood test/behavior_wasm_tests.blood`
with the build tools and Wasmtime installed.

## Serve JSON from a controller

A controller route with JSON output is an API endpoint. In a full-stack
app with a Post scaffold, run `vamp generate controller Post --output json`.
The HTML and JSON actions live in `app/actions/posts.blood`, use the
same model scope and run in the same `vamp server` process. For a preview,
append `--dry-run --json`. The `--json` flag formats the CLI response.

For apps created before 0.0.5, [review the routing changes](generate/README.md#add-json-output-to-a-controller) before adding an output.
The older command `vamp generate api Post` remains a shortcut.

For an app that only serves JSON, start with the slim `--api` preset.
To try modified libraries, add `--local /path/to/framework/web` to `vamp new`.

```sh
vamp new catalog --api
cd catalog
vamp generate resource Post title:str published:bool=false
vamp generate controller Post --output json
vamp db prepare
vamp routes --json
vamp api schema
vamp test test/posts_api_tests.blood
vamp server --port 3000
```

Try `curl http://127.0.0.1:3000/api/v1/posts`. Readers start private.
Define the publication rule in `app/data/post.blood` and review the public
fields in `app/actions/posts.blood`. This example uses SQLite. Choose
`vamp new catalog --api --hemocortex` to serve JSON from Hemocortex
and edit records with `vamp db studio`. Run a single owner of an embedded
file at a time. When Studio is open, pass its loopback `hc://` address
to the server with `--database`.

An API app keeps the migrations, tasks, health probes, agent instructions
and boot tests. It omits the direct HTML dependency, CSS, view directories
and editor startup. Its declaration lives in `config/api_only.blood`.
The framework still uses HTML internally for shared full-stack utilities.
Use `vamp routes --json` to see each route's output and `vamp api schema`
to export the version 1 contract for JSON routes. The generated routes use
`/api/v1/` by convention. A controller can declare JSON at any path.
Use `vamp api schema --json` to read the same object under `data.api`
in a CLI envelope. Neither command needs a running app or a database.

## Generate a desktop reader

In a full-stack application with a `Post` scaffold that declares `title:str` and
`body:str`, run `vamp generate controller Post --output json`, then `vamp generate client desktop --dry-run --json`.
Review the proposal, apply without `--dry-run` and run `blood pkg lock`.
The [native reader guide](NATIVE.md) covers platform libraries, local testing,
public fields, keyboard navigation and cancellation.

## Rehearse a release or project upgrade

For a CLI distribution, [check the example applications and public
guides](docs/release-verification.md) against the chosen builds.

Run [`vamp release rehearse --json`](docs/release-rehearsal.md) in a Web
project to verify static output or start a moved server and exercise
shutdown. The report identifies the build inputs, settings and artifacts.

Use [`vamp upgrade --json`](docs/upgrade.md) to review a project upgrade
from the installed distribution or pass `--local WEB`. Include a Blood
migration with `--rewrite PASS`. Applying the reviewed digest runs frozen
CI and rehearses the staged release before changing project files.

## Package a native release

Development builds also stage local libraries declared in `workspace.blood`,
including nested members and packages matched by workspace globs. For example,
a member at `packages/journal` can supply Blood sources without including
other projects under `packages/`. Keep workspace libraries inside the project
and outside `tmp/`. Staged source files stay out of the runtime bundle.
If you see `workspace_refused`, check the member paths and run `blood check`
from the project root.

From a generated Linux x64 application run `vamp doctor` and `vamp build --release --json`.
Use the relative `data.binary` path to find the bundle in `tmp/releases/`.
Move that entire version directory. Keep the executable, `release.json`
and fingerprinted assets together. Launch from the moved directory with a writable,
absolute database path outside the bundle. For an application named garden run

```sh
bin/garden db migrate --database /data/garden.sqlite3
bin/garden server --port 3000 --database /data/garden.sqlite3
```

Run migration once as an explicit operation before bringing up the loopback
listener. Check `/up` and `/ready`. The server refuses `--editor` and ignores
the development asset switch. The release directory includes neither the
database nor the compiler. Keep credentials out of source and public assets.

Packaging stages the pinned workspace in a private directory, validates the local
versions, builds with the frozen lock, checks migration order and hashes the
payload before promotion. Inspect `release.json` for target, schema, package
versions, byte sizes and SHA-256 digests. Failed builds leave earlier directories
intact. The image plan records a pinned runtime, UID, library and volume
requirements. Container rehearsal belongs to P06. Only native Linux x64 has
passed the moved-bundle exercise. The image plan does not deploy anything.

## Check translations

Run `vamp locales check` inside the journal app. The command reads the
compiled app metadata without opening the database. It checks declared
view keys, duplicates and placeholders in the English and French catalogs.
A failure reports `VAMP_LOCALE`, the source view, stable key, language and
issue. Use `vamp locales check --json` for the same result and a key count.
An application with no registered catalogs reports that explicitly.

Declare the view keys in `config/locales/catalog.blood`, translate each key
in the language files and return `vamp_web.check_locales(keys, catalogs)`
as the optional `locales` field of `vamp_web.Metadata`. Read
[locales and civil time](https://github.com/VampiricHQ/web/blob/main/framework/web/LOCALES.md) for placeholder and timezone
handling.

## Find a change without reading every resource

Use `vamp docs change-field`, `vamp docs visibility` or `vamp docs test-selection`.
Search an exact diagnostic with `vamp docs --search VAMP_STALE_FIELD`.
For broken generated route bindings `vamp doctor --json` names the registry,
declaration and repair. It leaves application files unchanged.

New applications provide `config/inspector.blood`. Inspection checks current
sources before building the small metadata entry. `vamp context` runs its
own temporary inspector, including from a read-only app, and removes it
when the query returns. Other inspection commands such as `vamp routes`
still use `tmp/bin/APP-inspect`.

The first reader reuses Blood's `vamp-inspect` slot. Overlapping readers
take the first idle numbered slot so one command cannot cancel another.
Blood releases the file lock on exit. Empty lock files stay in
`$XDG_CACHE_HOME/vamp` or `$HOME/.cache/vamp`, one per simultaneous reader
at peak use. A compile error returns incomplete context without stale routes.
Older workspaces use the ordinary entry for metadata. The
[scale exercise](https://github.com/VampiricHQ/web/blob/main/bench/agents/README.md#how-much-context-does-a-growing-application-return)
shows how to compare one resource with 100 using native Blood tests.

## Process background jobs

Workers can receive [selected app settings](#forward-nonsecret-app-settings)
from the operator's environment. After generating a job and migrating,
run `vamp jobs work --once` to
try one delivery. Use `vamp jobs work` in a separate process to poll.
Stop that process with Ctrl-C or SIGTERM. Inspect the latest 50 jobs
using `vamp jobs list --json`. Select a non-default queue with
`--queue NAME` on work and list. After correcting the cause, an authorized
operator can return a parked job to the queue with `vamp jobs retry ID`. See
[leases and replay](https://github.com/VampiricHQ/web/blob/main/framework/web/JOBS.md#run-work-separately-from-http)
for the transaction boundary and duplicate delivery precautions.

With the paired development builds, `vamp jobs status --queue exports --json`
shows depth, running leases, blocked count and oldest known wait.
Use `vamp jobs pause --queue exports` to stop new claims and
`vamp jobs resume --queue exports` to continue. `vamp jobs cancel ID`
requests cancellation at a safe boundary. Configure the generated
`AppQueueOperator` in `config/jobs.blood` before using pause, resume,
retry or cancel. The app denies these operations by default and audits
successful changes. See the [queue migration and scheduling rules](https://github.com/VampiricHQ/web/blob/main/framework/web/JOBS.md#queue-control).

Run `vamp generate schedule PublishPost` for a registered job, then
`vamp db migrate`. Review `app/jobs/publish_post_schedule.blood` and
run `vamp jobs tick --json` once per external timer invocation. See
[UTC schedule semantics](https://github.com/VampiricHQ/web/blob/main/framework/web/JOBS.md#schedule-recurring-work) before
starting the separate `scheduled` queue.

For multi-step local work, run `vamp generate workflow PublishPost`,
then `vamp db migrate`. The generated
[workflow](https://github.com/VampiricHQ/web/blob/main/framework/web/JOBS.md#resume-a-job-in-bounded-batches) shares the
original handler and resumes from the last committed cursor.

## Preview a weekly email

Run `vamp generate mailer Digest`, `vamp db migrate` and
`vamp mail preview Digest weekly`. See the [mail guide](https://github.com/VampiricHQ/web/blob/main/framework/web/MAIL.md)
for the recording provider, consent checks and queue examples.

Generated apps also share `tmp/vamp-mail/` between `vamp mail test`, a local
server's `LocalInboxMail` deliveries and committed `mail` queue deliveries
from workers. `vamp mail inbox` merges them newest first and prints only
counts and event kinds in the terminal (`--json` returns letters explicitly).
To exercise a real loopback server, a separate worker process and Chromium
through browser sign-up, activation link, worker-delivered password reset and
session revocation with a local `.invalid` provider — without sending external
mail or logging private links — run `vamp mail rehearse --json` (with Chromium
and ChromeDriver on `PATH`). The rehearsal runs in a disposable directory and
removes it on exit. See [Offline account mail](docs/offline-mail.md) for provider
setup, opt-out (`VAMP_LOCAL_MAIL=0`), security boundaries and test commands.

## Mount a reader engine

From a generated HTML app with the engine-aware route table, run
`vamp generate engine Reports --dry-run --json`. Apply without the preview
flag. The registry gains an isolated reader called `ReportsEngine`.
A host model called `Reports` can coexist. Check the route table with
`vamp check` and look up `vamp context --route 'GET /reports' --json`.
Use `vamp test app/engines/reports/engine_tests.blood` for its HTML,
typed client, missing detail and origin policy.

Change only the prefix in `app/engines/reports/routes.blood` to move the page
and both `/api/v1/items` endpoints. The handler and API sit in the adjacent
`controller.blood`. The fixture uses a constant public record. Replace its
reader in `model.blood` with an authorized projection before using real data.
Do not edit the route helper namespace when moving the prefix. A reserved
path, duplicate helper or duplicate resource must fail `vamp check`.
The host owns the listener, request limits and deployment.

Both `vamp check` and `vamp check --changed` read the generated declarations
without compiling or launching the application inspector. Keep the mount as
a literal `vamp_web.EngineMount { prefix: "/weekly", scope: "reports_engine" }`
in its generated route function. Keep the namespace tied to the directory.
The static check composes host readers, editor routes, stream paths, typed
API routes and engine mounts in registration order. Computed mounts or routes
that do not follow those declarations require a manual route review.
`vamp routes` and `vamp context` still use the application inspector.

### Start a disposable backend

Use matching **development builds** of Vamp and Hemocortex Studio. From an existing Next.js, JavaScript or Rails project, start a fresh local backend for one test run.

```sh
vamp db studio --sandbox --app-origin http://localhost:3000 --port 45217 --no-open
```

Use the exact app origin, including the scheme and any non-default port. Studio accepts HTTP or HTTPS on `localhost` or `127.0.0.1`. Omit any path or trailing slash. The sandbox registers that origin as client 1 in project 2. It starts with private `notes` for each signed-in user and public-read `posts`. Both use text bodies. Notes also expose an optional boolean `done` field.

Leave Studio running. In another terminal, check the public table and preview [setup for your app](#set-up-an-existing-app).

```sh
vamp db query --origin http://127.0.0.1:45217 --project 2 --client 1 --app-origin http://localhost:3000 --table posts
vamp db connect --origin http://127.0.0.1:45217 --project 2 --client 1 --app-origin http://localhost:3000 --setup nextjs --dry-run
```

For JavaScript or Rails, replace `nextjs` with `javascript` or `rails`. To try your own tables, download the **full schema** and **access** files from the same Studio project revision. Supply both files at launch. Paths start in the directory where you run the command. Keep both exports private.

```sh
vamp db studio --sandbox --app-origin http://localhost:3000 --schema hemocortex.json --access hemocortex-access.json
```

For automated sign-in tests, add `--approve-test-users` at launch. This allows automatic approval of ordinary sign-ins for email addresses ending in `.test` on this sandbox registration only. Recovery still requires manual approval.

For a test runner, omit the port to let Studio select one and pass `--json`. This skips opening a browser and replaces the private launch notice with a **ready event on stderr**. Wait for a line like this before starting your app.

```sh
vamp db studio --sandbox --app-origin http://localhost:3000 --approve-test-users --json
```

```json
{"event":"ready","mode":"sandbox","url":"http://127.0.0.1:45217/api/v1/2","client":1,"origin":"http://localhost:3000","approve_test_users":true}
```

Use `url`, `client` and `origin` as `HEMOCORTEX_URL`, `HEMOCORTEX_CLIENT_ID` and `HEMOCORTEX_APP_ORIGIN`. The event contains public app settings only. The CLI reserves stdout for its final JSON report when Studio exits.

Press **Ctrl+C** to stop Studio. Each sandbox starts fresh. It implies `--backend`, skips the project database and cannot be combined with `--database` or `--mcp`. Use [ordinary backend mode](#open-hemocortex-studio) to keep your data across runs.

### Verify a Hemocortex app registration

Start a matching development Studio with `vamp db studio --backend --port 45217`. Register the exact loopback browser origin under **API clients**. Run the command from **Connect an app** in any project. A typical local invocation is

```sh
vamp db connect --origin http://127.0.0.1:45217 --project 2 --client 1 --app-origin http://localhost:3000
```

After Studio confirms the project, client and origin, copy `HEMOCORTEX_URL`, `HEMOCORTEX_CLIENT_ID` and `HEMOCORTEX_APP_ORIGIN` into your JavaScript, Next.js or Rails server environment. The default command prints settings and writes no files. With `--json`, check the exit status before using `data.connection` or the settings in `data.summary`. Private records still require a user session.

To create a new Next.js settings file, append `--output .env.local`. Keep this file out of Git. For generated types append `--types typescript --output database.ts` or `--types ruby --output app/models/hemocortex_schema.rb`. Use a relative path in an existing directory. Vamp stages the verified result and links it into place without replacing an existing file. With `--output PATH --json`, read the path in `data.files`. The response omits file contents. Choose a fresh path if you get `VAMP_CONNECT_OUTPUT`. Use `--check` separately for drift detection.

For a Cloud HTTPS listener you can register a deployed browser origin such as `https://notes.example.test`. With a local TLS rehearsal, append `--ca tmp/https/ca.pem` to `vamp db connect`, `vamp db schema push` or `vamp db schema pull`. The public PEM bundle replaces system roots only for that command. Use a regular file up to 64 KiB. Keep the server private key on the server.

#### Connect to a background backend

With matching **development builds**, run [`vamp cloud backend start`](#run-a-local-backend-in-the-background) first. From the app root, use the same trusted runtime executable, backend directory and project ID. Resolve relative paths from the app root. For example, preview setup for client 1 on project 7 with

```sh
vamp db connect --runtime /opt/backend/editor --directory ../field-notes --project 7 --client 1 --app-origin http://localhost:3000 --setup nextjs --dry-run
```

Vamp asks the runtime for the current loopback URL, then verifies the client and exact app origin against that server. It only needs the public service report. Keep `owner.key` private. Use this form in place of `--origin` or `--from-env`. For [local HTTPS](#test-a-local-backend-over-https), append `--ca ../local-tls/ca.pem`. HTTP rejects `--ca`. For foreground `serve`, pass the server's `--origin` instead.

Omit `--dry-run` to create the [app files](#set-up-an-existing-app). Omit both `--setup nextjs` and `--dry-run` to print settings or use `--types`, `--check` or `--output`. If a restart assigns a new port, rerun the command to print the current settings and update `HEMOCORTEX_URL` in your app. Setup preserves existing files. Use the same `--port` on each start for a stable URL.

### Set up an existing app

Use [client verification and migration review](docs/client-verification.md)
to check generated definitions, exercise private data in a sandbox and
review additive schema changes against a live destination.

Use the development CLI from the app root. Install the JavaScript package or Rails gem separately. Preview the files with the command in Studio’s **API clients → Connect an app**, then omit `--dry-run` to create them.

```sh
vamp db connect --origin http://127.0.0.1:45217 --project 2 --client 1 --app-origin http://localhost:3000 --setup nextjs --dry-run
vamp db connect --from-env --setup javascript --dry-run
vamp db connect --from-env --setup rails --dry-run
```

Explicit registration flags create `.env.local` for Next.js or `.env.hemocortex` for Node.js and Rails. Keep those files out of Git. Load the settings in your server. With `--from-env`, export the three variables first. Vamp leaves environment files alone in this mode.

| Target | Existing app | Generated integration |
| --- | --- | --- |
| `nextjs` | `package.json` and exactly one of `app/` or `src/app/` | App Router handler for `POST /api/session`, `lib/hemocortex` server helper and `lib/hemocortex-schema.d.ts` under the same root as the app directory. A root `tsconfig.json` selects TypeScript. JavaScript routes require ES module support, so an explicit `"type": "commonjs"` stops JavaScript setup. |
| `javascript` | `package.json` | `hemocortex.mjs` and `hemocortex-schema.d.ts`. Import `{hemocortex}` in your server and run `await hemocortex().verify()`. |
| `rails` | `config/routes.rb` | Session controller, route fragment and `app/models/hemocortex_schema.rb`. Add `draw :hemocortex` inside the routes block. |

Vamp verifies the registration and app-visible schema before creating files. Matching files stay unchanged. A conflict stops the entire setup. Run `--types`, `--output` and `--check` separately. With `--json`, inspect `data.changes` and `data.connection`. Setup omits file contents. Exit 1 indicates a registration, schema or filesystem failure. Invalid setup options exit 2.

### Query public app data

In the development Studio, open **API clients → Explore**, choose a public table and preview a request. Copy the Vamp command from **HTTP request**. It uses the registered project, client and browser origin. You can also export the three server settings from [db connect](#verify-a-hemocortex-app-registration) and run the same reads from an app directory.

```sh
vamp db query --from-env --table weather --query 'field=height&gte=-2&lt=10&order=asc&limit=2'
vamp db query --from-env --table weather --count --query 'field=height&gte=10&field2=featured&equals2=true' --json
vamp db query --from-env --table weather --count --query 'field=height&is_null=true' --json
vamp db query --from-env --table weather --row 42
```

Use `--query` with a URL-encoded query string up to 2,304 bytes. Omit the leading question mark and quote the argument so the shell preserves ampersands. Lists accept `order`, `limit` and `after`. Counts accept the same filters without page controls. A single row ID takes no filters. For a local TLS rehearsal add `--ca PATH`.

With a backend that supports two comparisons, add `field2` and an operator ending in `2`. Choose a different exposed field. Both comparisons must match.

The command only sends the public registration. Studio, user and schema credentials in the environment stay out of the request. Use an app SDK with a signed-in user to read private data. On success, `--json` returns the list, single row or count object in `data.query`. An invalid command exits 2. A refused request, network failure or invalid response exits 1. Keep public results and any filter values out of logs when appropriate.

### Generate live app types

After exporting all three settings, the development CLI can reuse your app’s registration. Run the verification and the check for your language in CI.

```sh
vamp db connect --from-env --json
vamp db connect --from-env --types typescript --check database.ts
vamp db connect --from-env --types ruby --check app/models/hemocortex_schema.rb
```

Vamp reads the process environment. Load any dotenv files with your usual tooling first. Use the endpoint printed by Studio, including its project ID and no trailing slash. Environment mode accepts `--ca PATH` and rejects explicit registration flags. It ignores user tokens. Without `--from-env`, Vamp still requires all four registration flags.

Append `--types typescript` or `--types ruby` to the registration command above. Vamp prints only the generated code for owner and public tables and their exposed columns. Use the same command in CI with `--check database.ts --json` or `--check hemocortex_schema.rb --json`. A mismatch returns exit 1 and `VAMP_TYPES_DRIFT` without printing either file. This compares type shape, so changing an owner table to public alone does not trigger drift.

### Check a Hemocortex backend schema

Run `vamp db studio --backend` from any app. Save **Schema → Download app schema** as hemocortex.json. From the same directory run

```sh
vamp db schema check
vamp db schema types > database.ts
vamp db schema types --lang ruby > hemocortex_schema.rb
```

Both commands accept `--file PATH` and work outside a Blood project. TypeScript is the default. Use the generated Database type with @vampiric/hemocortex. For the hemocortex-rails 0.9.0 preview, put the Ruby file in `app/models/hemocortex_schema.rb` and pass `schema: HemocortexSchema` to the client. Offline generation includes every definition in its input. Keep full deployment exports private because they contain hidden names. Neither command connects to a server or modifies the database.

### Check an access file and generate app types

With a development Studio build, use **Schema → Download schema** and **Transfer API access → Download access** from the same project. Both files can contain private names. Keep them out of public assets and logs.

```sh
vamp db schema check --file hemocortex.json --access hemocortex-access.json --json
vamp db schema types --file hemocortex.json --access hemocortex-access.json > database.d.ts
vamp db schema types --file hemocortex.json --access hemocortex-access.json --lang ruby > hemocortex_schema.rb
```

The CLI requires matching complete sets of tables and fields, including hidden ones. Ordering follows the schema. With `--access`, the types include only owner and public tables and exposed fields. A malformed access document returns `VAMP_BACKEND_ACCESS`. A mismatch returns `VAMP_ACCESS_MISMATCH`. Neither produces types. Use fresh output paths for shell redirection.

Deploy definitions separately. Review access in the destination Studio or use a [dedicated access key](#review-and-deploy-api-access) in the development CLI. A schema deployment grant cannot apply access files. The destination may have additional tables, so regenerate from its own exports or check the registered app with `vamp db connect --from-env --types typescript --check database.d.ts`. Type checks cannot tell public and owner-only access apart.

### Compare API access between environments

Download the access file from each owner dashboard. The development CLI compares names and types, table policies and field exposure, including hidden fields on closed tables. It ignores file ordering. Compare private exports on a trusted machine.

```sh
vamp db schema diff --access --source expected-access.json --target cloud-access.json
vamp db schema diff --access --source expected-access.json --target cloud-access.json --check --json
```

Without `--check`, the report can contain private names. JSON groups the results under `data.access_diff` by `source_only`, `target_only`, `types`, `policies` and `exposures`. The check returns exit 0 for a match or exit 1 with `VAMP_ACCESS_DRIFT` for any difference, including destination-only tables. Invalid inputs return `VAMP_BACKEND_ACCESS`. Check mode omits the detailed report. This compares the files you supply. Download new exports when settings change.

### Review and deploy API access

Use matching **development builds** of Vamp and Studio. Deploy the table and field definitions first. Changing access can expose existing rows immediately or interrupt connected apps. Review the destination, audience and field names before applying.

The backend owner issues separate credentials for reading and publishing. Each key works for one operation on one backend. Supply the appropriate key as `VAMP_ACCESS_KEY` through your secret manager. Keep keys out of command arguments, logs, source control and browser settings. These commands ignore `VAMP_SCHEMA_KEY` and application sign-in credentials.

| Host | Read policies and field visibility | Review or apply changes |
| --- | --- | --- |
| Standalone Studio | Sign in and open `/local/schema` → **Reveal access reader key** | On the same page, choose **Reveal access publish key**. Both local keys last for this launch. |
| Vampiric Cloud | Backend **Settings → API access deployment → Create access reader** | Choose **Create access key**. Revoke either grant under **Project keys**. |

**Pull a private snapshot.** Set the reader key for the source backend. A snapshot includes closed tables and hidden fields. Choose a fresh relative filename in an existing directory. The CLI confirms the project and validates the file before publishing it with owner-only permissions. It leaves existing files untouched and never prints the definitions.

```sh
vamp db access pull --origin http://127.0.0.1:4181 --project 2 --output hemocortex-access.json
vamp db access pull --origin http://127.0.0.1:4181 --project 2 --check hemocortex-access.json --json
```

Choose either `--output PATH` or `--check PATH`. The check compares the full export by name, including types, policies and field visibility. Ordering does not matter. Differences exit 1 with `VAMP_ACCESS_DRIFT`. To inspect drift privately, pull a second file and [compare the exports](#compare-api-access-between-environments).

**Review changes on the destination.** Switch to the destination's publish key. Choose `--origin URL --project ID` or set `HEMOCORTEX_URL` to the destination API URL ending in `/api/v1/ID` and use `--from-env`. Both access commands require HTTPS or loopback HTTP. An invalid or ambiguous destination exits 2 with `VAMP_ACCESS_TARGET` before any request. For a private HTTPS certificate authority, add `--ca PATH` with a PEM bundle. Requests do not follow redirects.

```sh
vamp db access push --from-env --file hemocortex-access.json
vamp db access push --from-env --check --json
```

The default file is `hemocortex-access.json`. Include at least one table and all its fields, with matching types. Omitted tables retain their access. The publish key cannot read row contents or change the schema. The review lists the changed policies and fields, the row and client counts, and any connected dependencies. Review the affected clients before continuing. With `--json`, read the report under `data.access_push`. Keep it private. A CI check exits 1 with `VAMP_ACCESS_PENDING` when changes are pending and omits the names, approval and confirmation.

**Apply a reviewed change.** Repeat the review command with both `--apply` and `--confirm`. Use the exact code and phrase from your review. For example, a review widening access across a batch of two changed tables might require the following command.

```sh
vamp db access push --from-env --apply CODE --confirm 'WIDEN 2 TABLES'
```

The phrase counts changed tables. A reduction on one table uses `APPLY 1 TABLE`. The service reports `current`, `review`, `applied` or `replayed`. After a lost response, retry the same approved request. A stale review requires a new review. For denied requests, verify the project and key type. For incompatible definitions, compare the schemas before trying again.

### Push a reviewed backend schema

Use the CLI development build with a backend that supports schema deployment. Supply the destination schema key to the CLI through your secret manager as `VAMP_SCHEMA_KEY`. Keep keys out of command arguments and public application variables.

- For local development, point `VAMP_HC_STUDIO` at a matching development Studio binary. Run `vamp db studio --backend --no-open`, sign in and open `/local/schema` on the printed origin. Create a schema key there. It works only for local project 2 until Studio exits. The Studio sign-in key cannot deploy a schema.
- For a Cloud development instance, open **Settings → Schema deployment → Create schema key** as the signed-in project owner. Select the correct project ID and revoke the grant in project settings when done.

### Pull a schema and check for drift

With matching development builds, use the temporary local schema key or choose **Create schema reader** in the Cloud source project's Settings. Supply it as `VAMP_SCHEMA_KEY`. Cloud reader keys and deployment keys have separate permissions.

Use a new relative output path in an existing private directory. Vamp checks the project and schema before creating an owner-only file. An existing destination returns `VAMP_SCHEMA_OUTPUT` and stays untouched. Use `--check` and `--output` separately.

```sh
vamp db schema pull --origin http://127.0.0.1:4181 --project 2 --output source.json
vamp db schema check --file source.json
vamp db schema pull --origin http://127.0.0.1:4181 --project 2 --check source.json --json
```

The first command saves schema v1, including closed tables and hidden fields. With `--output source.json --json` the receipt lists the file in `data.files` and omits definitions. Without either `--output` or `--check`, a pull prints the complete document, including in `data.summary` for JSON output. The check compares ordered table and column names and types, ignoring whitespace and object key order. It omits definitions from output and fails with `VAMP_SCHEMA_DRIFT` on a mismatch. Rows, permissions, exposure and data migrations are outside the comparison.

### Check a deployment from an existing app

With the development CLI, export the trusted destination as `HEMOCORTEX_URL` ending in `/api/v1/PROJECT_ID`. Run schema commands with `--from-env` in place of both `--origin` and `--project`. Use the exact URL printed by Studio. No browser client registration is required. Vamp sends `VAMP_SCHEMA_KEY` to this URL, so set it in a trusted deployment job and keep unreviewed app settings out of that job.

With the destination deployment key, run

```sh
vamp db schema push --from-env --file hemocortex.json --check --json
```

This requests a review and returns success if no additions are needed. Extra destination tables and fields are allowed. Missing definitions return exit 1 with `VAMP_SCHEMA_PENDING`, and conflicts return exit 1 with `VAMP_SCHEMA_CONFLICT`. The check omits names, definitions and approval codes. Use a separate Cloud reader key and `vamp db schema pull --from-env --check hemocortex.json` to test exact ordered equality.

Run `vamp db schema push --from-env` privately to review additions. After confirming the destination and file, repeat with `--apply CODE`. Combining `--check` with `--apply` fails before sending the request.

### Compare two exports offline

The development CLI can explain drift without connecting to either project. Put the intended schema in `source.json` and export the current destination to `target.json`. Keep both files and the detailed report private because they include hidden definitions.

```sh
vamp db schema diff --source source.json --target target.json
vamp db schema diff --source source.json --target target.json --json
vamp db schema diff --source source.json --target target.json --check --json
```

The first two commands return success when both documents are valid, including when an import would be blocked. Inspect `data.schema_diff` in JSON output.

| Field | Meaning |
| --- | --- |
| `additions` | Tables and fields missing from the target |
| `retained` | Extra target tables with their contents, or extra fields on matching tables |
| `conflicts` | Type mismatches, with the source and target kinds |
| `limits` | Capacity violations if all additions were applied |
| `ordering` | Source order and projected order after appending missing definitions, excluding target-only names |

An empty `column` identifies a table. In an ordering entry an empty `table` means table order. A table conflict or capacity error blocks the whole import. Extra definitions or ordering differences can leave a successful import out of sync with the source.

Use `--check` in CI to omit names and fail on any difference with exit 1 and `VAMP_SCHEMA_DRIFT`. Invalid or unreadable documents fail with `VAMP_BACKEND_SCHEMA`. Always review the current destination with `push` before applying changes.

### Review and apply

Switch to the destination deployment key. Replace the example origin and project with the destination you reviewed.

```sh
vamp db schema push --origin http://127.0.0.1:4181 --project 2 --file hemocortex.json
```

The default is review only. Check the origin, project name, ID and additions. Repeat the command with `--apply CODE`, replacing CODE with the returned review code. Every addition is permanent. A timeout can be retried with the same file and code. A changed file, grant or destination requires another review. If the file already matches, no approval is needed.

The client accepts explicit HTTPS origins or loopback HTTP. The development server has been exercised locally only. Apps, SQL migrations, rows, files and permissions are outside this command. Schema conflicts stop the entire transfer.

With `--json` the review is available under `data.schema_push`. It includes the project ID, name, state, additions, conflicts and approval code. A conflict exits with an error. Review the destination and planned changes before passing the code to a separate apply step. The code cannot authorize a request without the schema key.
