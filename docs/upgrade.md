# Review and apply a Web project upgrade

Run `vamp upgrade` from a generated app. It previews changes to the app
using the Web and Server sources paired with the running CLI. It leaves
the global launcher alone. Use [`vamp update`](../README.md#upgrade-a-generated-application) to change the
installed distribution.

## Review the candidate

Keep a known good source revision, the previous release and a recent data
backup. Restore the locked dependencies, then preview the upgrade.

```sh
vamp upgrade --json
vamp rewrite --list
vamp upgrade --rewrite namespace-semicolon --json
```

Use `--local /path/to/framework/web` to select a trusted checkout with a
sibling `server` directory. Both must match the CLI version. This release
supports generated root apps pinned to Blood 0.0.24. It handles template
1 to 2 and compatible Web and Server upgrades within the same major
version. A project already using template 2 can still require runtime
and provider changes.

Read `data.changes` for the affected paths, operations and reasons.
`data.upgrade` records the previous and proposed versions, the selected
Blood pass, rewritten files and the approval digest.

- **Local edits.** The `manual` list identifies changed source inputs that
  differ from the original generator receipt. Review them alongside
  `rewritten`. Modified files in the vendored runtime block the upgrade.
  Keep application code outside those directories.
- **Blood rewrites.** An optional built-in pass runs with the pinned
  compiler in a disposable copy under `app/`. The plan accepts only
  in-place edits to existing Blood source files. Migrations, manifests
  and vendored dependencies stay outside the rewrite.
- **Queue control.** For a Server version that requires a queue operator,
  Vamp adds a deny-by-default binding at the generated provider markers.
  Review any existing custom operator manually. Configure authenticated
  queue access separately.
- **Extensions.** Vamp checks recognized extension sources, revisions and
  grants against the local catalog, including the Image receipt when
  present. It checks registered plugin descriptors against the target
  Web version. Resolve conflicts before applying. The frozen build and
  tests cover other application dependencies.
- **Studio.** The plan records the selected Studio executable's SHA-256
  after checking it against the matching distribution manifest. Studio
  is optional for an app without the Hemocortex adapter. For a source
  build, set `VAMP_HC_STUDIO` to the absolute path of a matching bundled
  `bin/hc_studio`. No database connection is required for this check.

## Apply a reviewed plan

Repeat the preview with exactly the same options, adding the value of
`data.upgrade.approval`. For the second preview above, run

```sh
vamp upgrade --rewrite namespace-semicolon --apply DIGEST --json
```

The digest covers the project location, input hashes, proposed contents,
toolchain, runtime and compatibility results. A changed source, receipt
or target invalidates approval. Review a fresh plan before retrying.
Apply only in a trusted project. This step runs application tests and a
native build on the host.

Vamp runs `vamp ci` on the staged sources, then [rehearses the release](release-rehearsal.md)
using temporary outputs and test data. A generated mixed app must be
able to export with a freshly migrated SQLite database. The bundled
static publication uses sample stories. Vamp leaves the project's
development database out of the copy. A server has to start from a moved
bundle, reach readiness and shut down. Only after verification and another
input check does Vamp apply the reviewed edits in a file transaction.
Read `data.ci`, `data.upgrade.verified` and `data.upgrade.applied`. Run
the original preview again. A current app has no changes and an empty
approval digest.

## Recover from a failed candidate

A failure before the file transaction leaves the previous source,
running release and production data in place. Keep serving that release,
fix the reported cause and preview again. For an interrupted file
transaction, inspect `.vamp-apply/journal.json` and the preserved originals
before retrying. After a completed upgrade, revert the reviewed source
change in version control and redeploy the previous artifact if needed.

**Database recovery is separate.** The upgrade never applies migrations
to the live database. If a deployment already changed the data, check
`vamp db status` and review compatibility before switching versions.
Use a forward migration or a verified backup and the database recovery
procedure appropriate to your deployment. Restoring code alone does not
reverse a schema change.

## Reproduce the previous-release test

With Vamp 0.0.20 and its matching Web sources, create a fresh SQLite app
and one release. Keep this directory as a test fixture.

```sh
"$OLD_VAMP" new ledger --full-stack --local "$OLD_WEB"
(cd ledger && "$OLD_VAMP" build --release --json)
export VAMP_TEST_UPGRADE_FIXTURE="$PWD/ledger"
```

In the [development build workspace](../README.md#build-from-source),
set `VAMP_CLI` to the new executable and run

```sh
blood test --engine native --frozen test/upgrade_smoke_tests.blood
```

The [test](../dev/framework/test/upgrade_smoke_tests.blood) works on a
copy. It keeps the old server running with a migrated SQLite database,
changes the SEO configuration, exercises a compiler rewrite, rejects an
incompatible extension and checks a stale approval. It then forces a
release-only startup failure, verifies the old server and database,
applies a working candidate and checks for a clean second preview.
