<img src="https://raw.githubusercontent.com/VampiricHQ/cli/main/vampiric-cli-animated.svg" width="88" alt="">

# Vamp CLI

[Website](https://vampiric.dev/cli/) · [Install Vamp CLI](https://vampiric.dev/cli/#install) · [Command reference](https://vampiric.dev/docs/cli/)

**Vamp CLI is the standalone command-line toolkit for the Blood and Vampiric ecosystems.** This repository owns the `vamp` executable, its commands, generators and releases. [Vampiric Web](https://github.com/VampiricHQ/web) is the web framework. Building a Web app is one of the things you can do with Vamp.

Our ambition is to make Vamp CLI **the [Vite+](https://viteplus.dev/guide/) of the Blood ecosystem**. We want one command to take you from choosing a Blood version to creating, testing, building and deploying a project. Blood version management should work in any Blood project, even one that doesn’t use Web.

**Vamp CLI 0.0.24** creates and runs Web apps, installs extensions, opens Hemocortex Studio, runs tests and builds release packages.

Vamp CLI 0.0.24 also [manages Blood versions](#manage-blood-toolchains), [starts local database services](#open-hemocortex-studio), [reviews backend schemas](#check-a-hemocortex-backend-schema) and [previews deployments](#preview-a-deployment). Check `vamp commands --json` for the options in your build.

**[Hemocortex Studio](#open-hemocortex-studio)** — Run `vamp db studio` to open a local Hemocortex database in your browser. Edit records and connect your app to the same server.

**[Static sites](STATIC.md)** — Build a static blog from Hemocortex or a
local JSON feed. The unmodified starter can use the built-in renderer on the
first build. Custom Blood exporters compile locally. Run `vamp preview` to
inspect the generated site.

[Download for Linux x64](https://github.com/VampiricHQ/cli/releases/latest) · [Roadmap](ROADMAP.md) · [Web documentation](https://vampiric.dev/docs/)

## Run Blood commands

From a Blood package or workspace, use `vamp check`, `vamp lint`, `vamp test` and `vamp build`. These commands keep Vamp diagnostics and options. For example, `vamp test -k login` filters tests. In a Web app, `vamp dev` starts the development server.

Run Blood directly through Vamp with `run`, `bench`, `profile`, `map`, `show`, `pkg`, `guide`, `rewrite` and `toolchain`. For overlapping commands use `vamp blood new`, `vamp blood check`, `vamp blood lint`, `vamp blood test` or `vamp blood build`. These use the project pin, Blood output (including native JSON) and its exit code. Use `-h` for Blood options.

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

**Upgrading from 0.0.1 or 0.0.2?** Use the installer above once. The older
updater cannot read the new Studio manifest. Put `~/.local/bin` ahead of
any previous extracted bundle on PATH. Check `command -v vamp` and
`vamp version`. For later releases use `vamp update --cli-only`.
To roll back, move the saved launcher back to `~/.local/bin/vamp`. Keep its
previous release directory in place.

For application development install Blood 0.0.24 and run the
[project wizard](#create-an-independent-app) in a terminal.
Vamp selects this installed toolchain for its Blood commands without
changing the compiler you use outside Vamp.

Vamp CLI 0.0.24 selects Blood 0.0.24 for Web tools, including staged
builds, checks and tests. Automatic toolchain installation stays disabled.

```sh
vamp new journal
```

In **0.0.24**, press Enter four times or run `vamp new journal --yes`
to create a static Hemocortex blog with Studio, daisyUI and
[automatic enhancement](#create-an-independent-app). The first build
needs access to the pinned Hemocortex packages.
The blog loads one small script on the archive and none on home or article
pages. No Wasm tools are needed until you add a Blood island.

## Manage Blood toolchains

Start with a working Blood launcher on `PATH`. The source build uses Blood's
own installer and compiler store. You can run these commands from a library
without a Web entry point, runtime packages or Cloud account.

```sh
vamp blood list
vamp blood install 0.0.24
vamp blood current --json
vamp blood use 0.0.24
export BLOOD_TOOLCHAIN=0.0.24
```

`use` checks the version and prints the export line. Run that line in the
calling shell. To restore normal selection, run `unset BLOOD_TOOLCHAIN`.
To select an installed compiler for the managed launcher, run
`vamp blood default 0.0.24`. Blood updates `~/.blood/bin/blood`. A different
binary earlier on `PATH` still wins. Neither command edits shell startup files.
`current` explains Blood's selection from the environment, project pin or
launcher on `PATH`. An explicit override can hide a project pin. A newer
launcher may refuse an old pin until you explicitly select it.

From a package or workspace, run `vamp blood pin 0.0.24`. The command
updates the root `workspace.blood` or a standalone `package.blood` and
preserves unrelated fields. Resolve conflicting member pins, ambiguous
declarations or a different shell override first. Review changes to
dependencies separately when switching Blood versions. Generated Vampiric
Web projects in this release still require 0.0.24.

### Check a plain Blood project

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

In a generated app with a reviewed lockfile, run either spelling.

```sh
vamp deploy --dry-run --project garden
vamp cloud deploy --dry-run --project garden --environment staging --json
```

The plan identifies the local build command, inputs, output and requested
destination. The environment defaults to `preview`. Use `--target linux-x64`
or `--target linux-arm64` for a native server. A plan runs no build, sends
no data and cannot verify Cloud project access. Sign-in, linking, remote
deployments and other hosted operations still return `VAMP_COMING_SOON`
and exit 1. See `vamp cloud` for the command list.

## Build from source

Use Blood 0.0.24, CLI v0.0.24 and [Web fd18283](https://github.com/VampiricHQ/web/tree/fd1828385a659fbab7a5ae2e9e20b72ad20a6363). The patch below sets the shared distribution version in the temporary copy. Start with the Web checkout next to this one or set WEB_ROOT.

```sh
work=$(mktemp -d)
export PATH="$HOME/.blood/toolchains/v0.0.24:$PATH"
export BLOOD_TOOLCHAIN=0.0.24
web=${WEB_ROOT:-../vampiric-web}
cp -R dev/framework dev/tools "$work/"
for part in web server test client live journal journal_rules probes browser; do
  cp -R "$web/framework/$part" "$work/framework/"
done
cp LICENSE "$work/"
git -C "$work" apply "$PWD/dev/web-version.patch"
mkdir "$work/framework/vamp"
cp -R *.blood docs generate templates README.md "$work/framework/vamp/"
cd "$work/framework"
mkdir -p tmp/bin
blood build --frozen vamp.main -o tmp/bin/vamp
export VAMP_CLI="$PWD/tmp/bin/vamp"
"$VAMP_CLI" --version
"$VAMP_CLI" help version
"$VAMP_CLI" commands --json
```

Repeat the copy step after editing CLI or Web sources. Run the tests below in the same temporary workspace. The integration tests use `VAMP_CLI` to select your build.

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
tar -xf tmp/releases/vamp-0.0.24-linux-x64.tar -C tmp/extracted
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
blood test --frozen --engine native test/command_contract_tests.blood test/jobs_smoke_tests.blood test/db_reset_smoke_tests.blood
VAMP_TEST_SCHEMA_STUDIO=/path/to/development/hc_studio blood test --frozen --engine native hc_schema/ vamp/backend_schema_tests.blood test/schema_deployment_smoke_tests.blood
```

The compiler smoke test copies Blood 0.0.24 and 0.0.28 into a disposable
home and runs offline. The separate install test downloads 0.0.28 into a disposable home to exercise interruption and concurrent installs. The database smoke test uses the matching Studio
binary. Keep `VAMP_CLI` set to the build under test.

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

Run these from a generated app using Blood 0.0.24.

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

### Maintain extension setup

Follow the [extension setup contract](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup). Each reviewed extension repository supplies a root `setup.blood`. An empty `SUMMARY` means no local work. For an active script the CLI supplies a small `main` that calls `run()` with filesystem access from the app root. Review all paths and file edits. A package download, an app-local script or a website listing cannot supply executable code to this step.

Place reviewed source checkouts in `../vampiric-extensions/vamp_NAME/` and run these commands from the CLI root with Blood 0.0.24.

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

In a Web app configured for Hemocortex, prepare the development database
first. Run `vamp dev --with-db` to start the app and its database together.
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
start in a fresh directory with Blood 0.0.24 and access to the pinned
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
Use Blood 0.0.24, GitHub access, `curl` and `tar`.
Previewing the files works offline. Installing downloads
the specified app’s pinned source archive and checks its digest before extracting
it. The first argument is the destination. The application keeps its original
package name and framework code.

```sh
vamp new paper --example nightwire --database hemocortex --dry-run --json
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
run `vamp db prepare` and `vamp server --port 3000 --workers 2` again.
This starts with a new database. Keep each unauthenticated endpoint on
trusted loopback. The independent app guides cover other comparison providers.

To run the installation and conflict tests from `framework/`, set
`VAMP_TEST_EXAMPLES_CLI` to the absolute path of your development binary
and run `blood test --engine native vamp/generate/examples_live_tests.blood`.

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

For Web commands, use a Blood 0.0.24 app with one quoted `name` and an `entry` of `NAME.main`, each on its own line in `package.blood`. Keep the quoted `toolchain` pin there for standalone apps or in the enclosing `workspace.blood` with an explicit one-line `members` list. The CLI asks Blood to resolve dependencies. Captured tool output is limited to 4 MiB. The default deadline is two minutes. Cold builds, checks, lint and test runs have ten minutes, and browser-provider tests have thirty.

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
`vamp jobs work` modes. The compiler, discovery, tests, `vamp dev`, and
other job commands retain their usual environment. Project files cannot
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
For template maintenance, edit `templates/app/*.in` or its subdirectories and
run `blood run tools/templates/main.blood` from the repository root. Add
`-- --check` to detect a stale bundle. The packer takes both stylesheets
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
Keep Blood 0.0.24, Clang and the locked dependencies available locally.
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
required workspace members. The flag needs Blood 0.0.24, Clang with wasm32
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

## Package a native release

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
`--queue NAME` on work and list. After correcting the cause, return a
parked job to the queue with `vamp jobs retry ID`. See
[leases and replay](https://github.com/VampiricHQ/web/blob/main/framework/web/JOBS.md#run-work-separately-from-http)
for the transaction boundary and duplicate delivery precautions.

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

### Check a Hemocortex backend schema

Run `vamp db studio --backend` from any app. Save **Schema → Download schema** as hemocortex.json. From the same directory run

```sh
vamp db schema check
vamp db schema types > database.ts
```

Both commands accept `--file PATH` and work outside a Blood project. Use the generated Database type with @vampiric/hemocortex. Schema exports include hidden column names. Keep them private. Review the file under **Schema** on the destination Cloud backend to apply additions. Neither command connects to a server or modifies the database.

### Push a reviewed backend schema

Use the CLI development build with a backend that supports schema deployment. Supply the destination schema key to the CLI through your secret manager as `VAMP_SCHEMA_KEY`. Keep keys out of command arguments and public application variables.

- For local development, point `VAMP_HC_STUDIO` at a matching development Studio binary. Run `vamp db studio --backend --no-open`, sign in and open `/local/schema` on the printed origin. Create a schema key there. It works only for local project 2 until Studio exits. The Studio sign-in key cannot deploy a schema.
- For a Cloud development instance, open **Settings → Schema deployment → Create schema key** as the signed-in project owner. Select the correct project ID and revoke the grant in project settings when done.

### Pull a schema and check for drift

With matching development builds, use the temporary local schema key or choose **Create schema reader** in the Cloud source project's Settings. Supply it as `VAMP_SCHEMA_KEY`. Cloud reader keys and deployment keys have separate permissions.

Use a new private output path. Shell redirection truncates an existing file even if the request fails.

```sh
vamp db schema pull --origin http://127.0.0.1:4181 --project 2 > source.json
vamp db schema check --file source.json
vamp db schema pull --origin http://127.0.0.1:4181 --project 2 --check source.json --json
```

The first command prints schema v1, including closed tables and hidden fields. With `--json` this document is a string in `data.summary`. The check compares ordered table and column names and types, ignoring whitespace and object key order. It omits definitions from output and fails with `VAMP_SCHEMA_DRIFT` on a mismatch. Rows, permissions, exposure and data migrations are outside the comparison.

### Review and apply

Switch to the destination deployment key. Replace the example origin and project with the destination you reviewed.

```sh
vamp db schema push --origin http://127.0.0.1:4181 --project 2 --file hemocortex.json
```

The default is review only. Check the origin, project name, ID and additions. Repeat the command with `--apply CODE`, replacing CODE with the returned review code. Every addition is permanent. A timeout can be retried with the same file and code. A changed file, grant or destination requires another review. If the file already matches, no approval is needed.

The client accepts explicit HTTPS origins or loopback HTTP. The development server has been exercised locally only. Apps, SQL migrations, rows, files and permissions are outside this command. Schema conflicts stop the entire transfer.

With `--json` the review is available under `data.schema_push`. It includes the project ID, name, state, additions, conflicts and approval code. A conflict exits with an error. Review the destination and planned changes before passing the code to a separate apply step. The code cannot authorize a request without the schema key.
