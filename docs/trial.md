# Try local components against an application

Run `vamp trial` from a generated Web app. Select one or more trusted
inputs. The default runs the app's native tests. Use `--test-path` for
a single test file under `test/`.

```sh
vamp trial --web ../web/framework/web --json
vamp trial --extension ../vamp_seo --test-path test/profile_tests.blood
vamp trial --studio ../hemocortex/tmp/bin/hc_studio --json
```

Web and Server must be sibling source packages matching the CLI release.
For an extension, use a checkout of an installed package at its current
version. A reviewed Git dependency becomes a local workspace member in
the temporary copy. A community extension must retain its installed
descriptor. Vamp checks the installed files and license against the
installation receipt. The local copy uses only the four public files.
The author's example package stays outside the app. No setup hook runs.
Use the extension author workflow to
test a package before installing it.

For Studio, supply a built executable. Vamp checks its MCP handshake
against the Studio bundled with the current CLI using fresh databases.
A development CLI can select the reference bundle by setting
`VAMP_HC_STUDIO` to the absolute path of its matching `bin/hc_studio`.
App tests can read `VAMP_TEST_HC_STUDIO` to exercise the selected binary.

## Read the comparison

Vamp stages two separate copies of the source, declared assets and
generator receipts. It omits development databases, environment files
and caches. The first copy uses the selected components. The second
uses the original app sources and frozen lock. A failed local run stops
the trial. A failed or skipped test in either run prevents success.
Both runs must select the same test names.

Inspect `data.trial.local` and `data.trial.pinned` for component versions,
source paths and SHA-256 digests. The reviewed Git reference reports the
lock digest. Compare `local_passed` and `pinned_passed`. The path fields
identify local checkouts, so review them before sharing the report.

Only use trusted code. Staging protects the working copy from Vamp's
temporary edits. The compiler, Studio and tests still run as your user.
Package the original app after a successful pinned run. Neither copy
is a distributable artifact.

The [executable test](../dev/framework/test/trial_smoke_tests.blood) uses
the matching Web sources, `VAMP_TEST_TRIAL_SEO` pointing to vamp_seo 0.0.1,
`VAMP_TEST_HC_STUDIO` pointing to a candidate and `VAMP_HC_STUDIO` pointing
to a matching release. It refuses a version mismatch and checks the app
manifests, lockfile and database after both runs.
