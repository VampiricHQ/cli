# Author and install an extension

These commands require a development build of Vamp. Use `vamp commands
--json` to check availability. Each command accepts `--json`. Look at
`data.extensions` for the selected name, version, source commit and
permissions.

## Look up a reviewed extension

```sh
vamp extension search mail
vamp extension info image
vamp add image --dry-run --json
```

Search uses the reviewed catalog bundled with the CLI. Info includes the
Blood and Web versions, install pin, direct and workspace grants, native
requirements, FFI and setup summary. Check the app with `vamp doctor`
before installing. See [reviewed setup](../README.md#maintain-extension-setup)
for Image maintenance and optional local setup.

To check a website listing from a checkout of VampiricHQ/vampiric.dev,
pass the local JSON catalog explicitly.

```sh
vamp extension check image --catalog ../vampiric.dev/site/ecosystem/catalog.json
```

The CLI compares owner, CLI review status, release tag, capabilities,
FFI, native requirements and setup. A listing can declare `native` as a
list of required library names. For older listings, the written steps
must identify the required libraries. Image also accepts the reviewed
website description of its three setup directories. Catalog text never
runs as setup.

## Create a community package

Start outside existing packages and workspaces. Use an unused lowercase
name with underscores between words. Standard CLI extension names are
reserved. The example uses Blood 0.0.30.

```sh
vamp extension new payments --dry-run
vamp extension new payments
cd vamp_payments
vamp extension check
vamp extension test
vamp extension test --app ../garden --json
```

The new workspace includes a library, tests, a second package that uses
the public API, a guide and a license file. Review the initial MIT
license declaration before publishing. Run `blood test --frozen --engine
native example` to exercise just the offline example without Web.

Describe the package in `vamp.extension.json`. Keep the short name,
version and matching Blood and Web pins. Update both the descriptor
and `package.blood` when releasing a new version. Put the library code
in `extension.blood` and keep the public `label() -> str` entry point
for the generated app starter. Version 1 accepts only this source file
with the generated dependency-free manifest, empty capability and native
lists and no setup script. Community installation supports neither FFI
nor additional workspace grants. Use the ordinary [Blood package
workflow](pkg-rehearse.md) for a more general library.

`extension check` verifies the descriptor, guide, tests, workspace and
frozen compilation. Add `--catalog FILE` to compare a community listing
whose `cli` flag is absent or false. `extension test` runs native tests
including the example. With `--app` it also stages a copy of a compatible
generated Web app and runs a test calling the app starter and Web
runtime. It leaves the source app alone. Run tests only on trusted
sources. Compiling and running native code provides no sandbox.

## Publish a reviewed tag

Initialize Git, commit the intended release and configure the destination
as a named remote. Verify the destination with `git remote get-url --push
--all origin`. A local bare Git repository can be used for rehearsal.

```sh
vamp extension publish --remote origin --json
vamp extension publish --remote origin --apply DIGEST --json
```

The preview runs extension tests and the [package publication
checks](pkg-publish.md) using `example/consumer_tests.blood`. Review
`data.rehearsal` and `data.publication`, including the exact commit,
destination hash and tag. Replace `DIGEST` with
`data.publication.approval`. Applying pushes that one lightweight tag
and tests the fetched release in a new consumer. Read
`data.publication.verified_tests` before announcing the release. This
does not automatically register the repository in the reviewed catalog.

## Install, repair and upgrade a community extension

From a compatible generated Web app, supply an explicit HTTPS Git URL
or absolute local Git repository path and a stable `vX.Y.Z` tag. Use
`--offline` with an absolute local repository. Keep credentials out of
the URL. For example, set `REPO` to the absolute path of the bare Git
repository used for rehearsal.

```sh
vamp extension search pay --from "$REPO" --tag v0.1.0
vamp extension info payments --from "$REPO" --tag v0.1.0
vamp add payments --from "$REPO" --tag v0.1.0 --json
vamp add payments --from "$REPO" --tag v0.1.0 --apply DIGEST
```

An explicit source selects a community release. Review the repository,
commit, package contents and license independently before approving.
The CLI reads regular Git objects and never runs package setup.
It prints the source URL hash and the selected commit. The first add
command previews the transaction. Read `data.changes` and replace
`DIGEST` with `data.extensions[0].approval`. A changed tag, approval or
reviewed input requires a fresh preview. Vamp will not replace an
installed tag with a different commit.

Commit the new workspace member under `vendor/vamp_payments/`, the
manifest changes, `app/services/vamp_payments.blood` and the receipt
`.vamp/extensions/community-payments.json`. The receipt includes source,
commit and file hashes. The app can now call `extension_payments_label()`.
No repository path is stored in the Blood lock. Repeat the add preview
and approval to repair missing files from the same tag. A locally edited
starter is kept. Changes to vendored files block replacement.

After publishing a higher version from the same repository, preview it
and use the new approval.

```sh
vamp extension upgrade payments --from "$REPO" --tag v0.2.0 --json
vamp extension upgrade payments --from "$REPO" --tag v0.2.0 --apply DIGEST
```

## Remove the extension

Remove app references to the extension first. Community removal also
uses a preview and a separate approval.

```sh
vamp extension remove payments --json
vamp extension remove payments --apply DIGEST
```

Vamp checks the proposed app in isolation before applying the transaction.
It restores the workspace membership and removes the vendor files and
receipt. An edited starter is kept under
`.vamp/retained/payments/app/services/vamp_payments.blood`. A conflict
at that location stops removal. Data and migrations remain app-owned.

The [executable test](../dev/framework/test/extension_author_smoke_tests.blood)
exercises the workflow with two tagged versions and a disposable Web app.
