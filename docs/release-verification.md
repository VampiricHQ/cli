# Verify an ecosystem release

Use a Linux x64 machine with Blood 0.0.30, Git, tar, Clang and the
[paired source workspace](../README.md#build-from-source). Use trusted
checkouts. Run these checks from the temporary `framework/` directory.
Keep the extracted CLI with its own Web, Server and Studio files. Record
the Git revisions as well as the CLI version. Development builds can
report the same version as an earlier distribution.

## Test the extracted components together

Build and [verify the archive](../dev/tools/package_cli/README.md) first.
Extract it into an empty directory and set these variables to absolute
paths. Use a checkout of the installed SEO version.

```sh
export VAMP_TEST_DISTRIBUTION="$HOME/tmp/extracted"
export VAMP_CLI="$VAMP_TEST_DISTRIBUTION/bin/vamp"
export VAMP_TEST_TRIAL_SEO="$HOME/Work/vampiric-extensions/vamp_seo"
blood test --frozen --engine native test/command_contract_tests.blood test/release_matrix_tests.blood
```

Both cases must pass without skips. The [command contract](../dev/framework/test/command_contract_tests.blood)
walks every installed help page in an empty directory. The
[component test](../dev/framework/test/release_matrix_tests.blood) clears
component overrides and checks the bundled Studio sandbox with two users.
It creates a fresh Web app, compares the selected SEO checkout and Studio
with installed pins, then changes just the disposable Server manifest.
Vamp must reject the conflicting version and preserve the app lockfile.

Use the [client checks](client-verification.md#run-the-disposable-checks)
for generated Blood, JavaScript, Next.js and Rails definitions. Run those
tests with a dedicated loopback Cloud editor. The test creates the first
owner and writes disposable records. No hosted account is required.

### Linux x64 results on 2027-01-01

| Combination | Result |
| --- | --- |
| CLI [`2e4e6da`](https://github.com/VampiricHQ/cli/actions/runs/53174642556), Blood 0.0.30, Web and Server `5b77288`, patched vamp_image 0.0.7 | The frozen source build, two-compiler checks and offline Cloud tests passed. A separate run published two snapshots to a local Cloud editor built with Blood 0.0.30. |
| CLI `a11ef6a`, Blood 0.0.24, Web and Server `9f316e7` with the 0.0.21 development patch, SEO 0.0.1, Studio 0.0.1 | Archive verification, 270 help pages, private notes and the frozen app trial passed. The deliberate Server 99.0.0 conflict failed with `VAMP_COMPAT_LIBRARY`. The publication fingerprint caught an older Web pin. |
| Web and Server `09eb73f` with the 0.0.21 version patch and [0.0.19 adapters](../dev/toolchains/web-0.0.19/vamp) | Fresh SQLite and Hemocortex starters passed compiler and boot checks. Both publication tests passed on the extracted build with its original runtime fingerprint. |
| Paired Web and Server `4b491e1` with the same version patch | Web and Server sources matched `9f316e7`. Both publication tests passed with the updated runtime fingerprint. Supplying the other build's runtime to the generator test was correctly rejected. |
| Studio and maintenance tool 0.0.1 based on Hemocortex `c8d66bc`, Cloud editor based on `d66af2d` | Both local backends passed registration, type drift, isolation and sign-out checks. An encrypted backup restored the private note separately. |
| `@vampiric/hemocortex` 0.14.0 on Node 26.13.1 and `hemocortex-rails` 0.15.0 on Ruby 4.0.10 | Local client examples passed. Tests rejected mismatched project, client and origin, and stale generated definitions. |
| Community extension v0.1.0 and v0.2.0 | The [author workflow](extensions.md) verified installation, repair, upgrade and removal from a disposable Git remote. |

The Studio, Cloud and client checks used development sources with local
changes. The SDK checkouts were based on `733e1c5` and `b930c3e`
respectively. These results describe the tested checkouts only. They
do not certify published packages or a hosted Cloud deployment.

### Match a starter to its runtime

Web `09eb73f` lacks the queue operator required by current job templates.
Use the complete compatibility build for that revision. Pointing only
`--local` at older sources leaves the current templates in place. The
older adapter keeps workers available and refuses status, pause, resume,
retry and cancellation. It never enables retry without authorization.

Each build checks one exact runtime fingerprint and the same frozen
publication lock. The [factory checks](../factory_tests.blood) compare
the bundled sources against an unmodified `vamp new sample --yes` app.
A different runtime, lockfile or edited template prevents reuse of the
precompiled publication. Keep this check separate from archive verification.

After separating the fingerprints, both optimized archives passed the
command and component tests. Both used Blood 0.0.24 and reported Vamp
0.0.21. The development archive SHA-256 started with `512c5e28871c`,
the compatibility archive with `3b45b0e0d6c1`. These prefixes identify
the local test runs. Verify a downloaded release with its published
full checksum.

After adding the Canvas command and the catalog compatibility check, both
rebuilt packages verified successfully. Their archive SHA-256 prefixes
were `ca22f0690d8b` and `dc047bdf561f` respectively. Both passed the
component and command checks for 271 commands, plus the [Canvas executable
test](../dev/framework/test/canvas_smoke_tests.blood). Both reproduced the
same reviewed `static-v1` digest with `vamp cloud canvas`.

The [guide checker](../dev/tools/release_docs/README.md) returned identical
reports against the checksum-verified 0.0.23 CLI using clean exports of
`vampiric.dev` at `e28cd96`, `hemocortex.com` at `97cb456` and the public
`vampiric.cloud` at `e70f6d7`. Of 384 references, 345 matched the release
and 38 required a development build. The [structure guide](https://github.com/VampiricHQ/vampiric.dev/blob/e28cd96/site/pages/structure.html#L134)
used `vamp db` alone. Use `vamp db status` to inspect the database.
Working checkouts can contain more examples for unreleased commands.

## Install the catalog examples

Use the extracted CLI and allow access to GitHub. This opt-in test needs
both Blood 0.0.30 and 0.0.24 installed. Run the suite in the paired
`framework/` workspace with Blood 0.0.30. The test explicitly selects
0.0.24 in the tutorial subprocesses and checks refusal without that selection.

```sh
export VAMP_TEST_EXAMPLES_CLI="$VAMP_TEST_DISTRIBUTION/bin/vamp"
BLOOD_NO_VERDICT_CACHE=1 blood test --frozen --engine native vamp/generate/examples_live_tests.blood
```

The [installation test](../generate/examples_live_tests.blood) downloads
the catalog revisions of Nightwire `cf8a771`, Coven `f5ba103` and Fangmates
`2a2188c`. The CLI verifies each archive before extraction. It keeps the
vendored Web and Server 0.0.19 pair and the example's original package
lock. The test runs the app's boot suite, prepares a real Hemocortex
database twice and reads its routes.

For manual use, [select the reviewed compiler](../README.md#generate-one-of-the-three-database-examples)
with `export BLOOD_TOOLCHAIN=0.0.24` in your tutorial shell. The CLI
never selects an older compiler from an example receipt alone.
The 0.0.21 development CLI accepts these older libraries only for the
verified installation, `db prepare`, `db status`, `routes` and local
`server` or `dev` sessions. It checks the source receipt, both framework
trees, the manifests, lock and generator receipt against the
[catalog fingerprints](../generate/example_runtime.blood). Editing an app
page or changing the local database target keeps that workflow available.
The ordinary compatibility checks still apply to other commands, including
`vamp jobs`, and to projects without the catalog installation receipt.

On 2027-01-01 the opt-in case passed with zero skips for all three
archives on Linux x64. The 0.0.21 development CLI passed when built
with Blood 0.0.24 and again with 0.0.30. Both runs used Blood 0.0.24
inside the example workspaces.
Each database applied four migrations on the first run and zero on the
second. The CLI refused a modified Server manifest even after the test
updated its digest in the local receipt.

## Run the application tutorials

Place [Nightwire](https://github.com/VampiricHQ/nightwire),
[Coven](https://github.com/VampiricHQ/coven) and
[Fangmates](https://github.com/VampiricHQ/fangmates) in sibling directories
named `nightwire`, `coven` and `fangmates`. Restore the packages in their
locks first if the local Blood store is empty. Record the revisions with
`git rev-parse HEAD` in each checkout. Install both Blood 0.0.30 for
the runner and 0.0.24 for the three trusted exports. The opt-in runner
checks the shared workspace digest before selecting 0.0.24 for each child,
including the standalone database build. By default it looks in
`~/.blood/toolchains`. Set `VAMP_TEST_BLOOD_STORE` for a different store.

```sh
export VAMP_TEST_EXAMPLES="$HOME/Work"
BLOOD_OFFLINE=1 BLOOD_NO_VERDICT_CACHE=1 blood test --frozen --engine native test/release_tutorial_tests.blood
```

The [runner](../dev/framework/test/release_tutorial_tests.blood) exports
each committed tree into a new directory and checks that its lock is
unchanged after the tests. Uncommitted files stay out of the exercise.
All three cases must pass with **zero skips**. Without the environment
variable the opt-in checks skip. For one app, run
`BLOOD_TOOLCHAIN=0.0.24 blood test --frozen --engine native test/tutorial_tests.blood` in its
checkout. The three apps below use vendored Web and Server 0.0.19 and
Hemocortex 0.0.1. These source checkouts are independent of the catalog
installations above. Keep each tutorial on its own compiler and dependency
pins.

On 2027-01-01 the Blood 0.0.30 runner passed all three cases on Linux x64
with Blood 0.0.24 in the application processes. Nightwire `a0ff3e1`,
Coven `e27bdff` and Fangmates `42156b9` passed all five underlying checks
across the two database modes. All three lockfiles stayed byte-identical.

### Nightwire

In [Nightwire's walkthrough](https://github.com/VampiricHQ/nightwire/blob/a0ff3e13740e51710cd959b0224790f66c0a17df/README.md),
choose Sol and open the Moon story in two tabs. Submit both upvotes.
Top stories should show a single vote. Keep the same browser profile,
restart with the same file and check the ranking again.

### Coven

In [Coven's walkthrough](https://github.com/VampiricHQ/coven/blob/e27bdff55df4c882ca67cc19aecde0d4937f6af3/README.md),
switch to Sol. The feed should be empty, and post 42 should return 404.
Accept Mira's invitation. Check that **Meet at moonrise** appears once
and that its live view loads. Restart both HTTP workers and reload the
feed with the same cookie. Sol should retain access.

### Fangmates

In [Fangmates' walkthrough](https://github.com/VampiricHQ/fangmates/blob/42156b9aa09f63bd864c57fac75b0bab11e9d8f6/README.md),
have Mira like Sol. There should be no match until Sol likes Mira back.
Send a note, switch back to Mira and reopen the conversation after a
restart. There should be exactly one match and one copy of the note.

For each app, use separate fresh data for the embedded file and the
standalone loopback server. In standalone mode stop the app first, then
the database. Restart the database before the app. Keep the original
file, ports and browser profile for that run.

On 2027-01-01 all three exported trees passed on Linux x64. Nightwire
`a0ff3e1` and Fangmates `42156b9` each passed two native cases. Coven
`e27bdff` exercised both modes in one native case.

## Check the public guides

Use the [release documentation checker](../dev/tools/release_docs/README.md)
with two explicit executable paths and the three public site roots.
Review every `errors` entry. The tool reports missing commands, unsupported
flags, unlabeled development examples and unavailable hosted operations.
It reads literal code examples and never runs the site's instructions.
A failing report blocks a clean documentation result even if every
application test passes.
