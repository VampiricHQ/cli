# Build and verify a Vamp CLI release

Follow [Build from source](../../../README.md#build-from-source) first. In the temporary workspace, change from `framework/` to `../tools/package_cli/`.

Use Linux x64, Blood 0.0.30, a compatible Clang toolchain, the checked-in lock
and the local Blood package store. Build the matching Hemocortex Studio
release from the [Hemocortex](https://github.com/VampiricHQ/hemocortex) checkout
with `blood build --frozen --release hc_studio.main -o "$work/framework/tmp/bin/hc_studio"`.
The packer requires this file. To use a separate build, set `VAMP_HC_STUDIO`
to its absolute path. Run these commands in the prepared copy of `tools/package_cli/`.

```sh
blood check
blood lint
blood test
blood run
blood run -- --verify tmp/vamp-0.0.25-linux-x64.tar
```

To choose another output directory, use `blood run -- --out DIRECTORY`.
The packer builds `vamp.main` with frozen dependencies, reads the CLI version
and checks the CLI, web and server package versions before publishing.
The archive contains `bin/vamp`, `bin/hc_studio`, the matching `web/` and `server/` runtime
sources, the license, the CLI guide and a manifest. The executable embeds
the generator templates, reviewed extension setup scripts and offline recipe index. Before
packaging, [check the bundled setup sources](../../../README.md#maintain-extension-setup)
against the reviewed extension checkouts from the CLI repository root. Keep the whole directory
together when moving the installation.

### Check the Blood Web hosts

From the prepared workspace root, set `VAMP_BLOOD_WEB` to the absolute path
of [Blood Web at 6c5bf35](https://github.com/anomalyco/blood-web/tree/6c5bf35a295272aa863b7b6f11ff21ebdbd56eaa).
Run `blood run tools/hosts/main.blood -- --check` to compare the embedded
tap script, DOM host and MIT license against the pinned bytes. To regenerate,
omit `--check` and copy `framework/vamp/templates/packed_hosts.blood` back
to the CLI's `templates/` directory. Unset `VAMP_BLOOD_WEB` to exercise the
bundled hosts. No separate checkout is needed to run Vamp.

### Verify the built-in publication renderer

The CLI workspace pins the same Hemocortex adapter, engine and SEO
extension as the generated static blog starter. From the prepared workspace root (the
parent of `framework/`), check that the CLI and the generated app use the
same views, database migrations, feed reader and portable browser module.
Rebuilding the module requires Blood 0.0.30, Clang with wasm32 support,
`wasm-ld` and `wasm-validate`.

```sh
blood run tools/templates/main.blood -- --check
blood run tools/browser/main.blood -- --check
(cd framework && blood test --frozen --engine native publication)
```

Omit `--check` to regenerate from the sources in `framework/vamp/templates/`.
Copy changed `packed.blood` and `packed_browser.blood` back to the CLI
checkout's `templates/`, and the generated publication sources and manifest
back to `dev/framework/publication/`. Keep the workspace lock in sync.

After extracting the archive, run `vamp new sample --yes` with that executable
in a disposable directory. From `framework/`, verify the lock and runtime
fingerprints against the unmodified sample.

For a release candidate use the bundled sources and leave
`VAMP_TEST_FACTORY_WEB` unset. The [paired runtime](../../../publication_runtime.blood)
and the [Web 0.0.19 compatibility build](../../toolchains/web-0.0.19/vamp/publication_runtime.blood)
each accept one exact publication fingerprint. Use the matching build
for each test. To test a second copy of the same sources, set
`VAMP_TEST_FACTORY_WEB` to its absolute `framework/web` directory and
generate the sample with `--local "$VAMP_TEST_FACTORY_WEB"`. The adjacent
`server` must match. This variable cannot change a build's expected
fingerprints. Never change a pin to allow an unreviewed checkout.

Run the [component and documentation checks](../../../docs/release-verification.md)
on the extracted directory before publishing. A successful archive
verification alone only confirms the contents of the package.

```sh
VAMP_TEST_FACTORY_APP=/absolute/path/to/sample \
  blood test --frozen --engine native --show-output vamp/factory_tests.blood
VAMP_TEST_AUTO_CLI=/absolute/path/to/extracted/bin/vamp \
  blood test --frozen --engine native test/automatic_browser_tests.blood
VAMP_TEST_EXTENSION_CLI=/absolute/path/to/extracted/bin/vamp \
  blood test --frozen --engine native --show-output test/extension_install_smoke_tests.blood
VAMP_TEST_LIGHTHOUSE_CLI=/absolute/path/to/extracted/bin/vamp \
  blood test --frozen --engine native test/lighthouse_smoke_tests.blood
VAMP_TEST_PREVIOUS_CLI=/absolute/path/to/previous/bin/vamp \
  VAMP_TEST_UPGRADE_CLI=/absolute/path/to/extracted/bin/vamp \
  blood test --frozen --engine native test/publication_upgrade_smoke_tests.blood
```

The extension test checks Docs and all 25 starters added in 0.0.22. It needs Git access to the published tags and Botan 3 for linked sign-in. It tests a preview, installation in an independent app, the resolved lock entry and reinstallation over an edited starter. Set `VAMP_TEST_EXTENSION_NAME=docs` to focus on one case or use a comma-separated list.

The browser test needs matching Chromium and ChromeDriver executables.
Use the two complete distributions for the publication upgrade test. It checks
that a real runtime update preserves the database, SEO adapter and existing export.
Repeat the factory check with `vamp new plain --static --hemocortex --no-wasm`. From each
generated app, run the extracted `vamp seo audit --json`. Before configuring
an origin, expect three public pages, no unchecked routes and three
`seo.canonical` findings. Also check that `vamp new example --yes --no-seo`
omits the SEO package and adapter. When updating
the release pins, review the changes to the dependencies and source files
before updating the expected fingerprints in the CLI and its test.

This directory is a launcher for [the shared Blood packer](../../framework/distribution/pack/main.blood).
You can also run it directly from `framework/` with
`blood run --frozen --slot pack-build vamp_pack.main -- --out tmp/releases`.
The packer and updater use [the same archive verifier](../../framework/distribution/archive.blood).

Verify a local build before extraction. Verification requires the precise
set of regular files, file order, modes, byte counts, SHA-256 digests and
manifest for this format. The manifest detects corruption. For a downloaded
archive, also compare its full SHA-256 digest to the matching asset on the
[official GitHub release](https://github.com/VampiricHQ/cli/releases).
Each release tagged `vX.Y.Z` supplies `vamp-X.Y.Z-linux-x64.tar`. The online
updater performs both checks before installation.

```sh
mkdir extracted
tar -xf tmp/vamp-0.0.25-linux-x64.tar -C extracted
extracted/bin/vamp install
vamp version
vamp docs db studio
vamp db studio
```

The installer verifies both executables and all runtime files against
the extracted manifest before switching the launcher. The release lives
under `~/.local/bin/.vamp-releases/`. Keep `~/.local/bin` on PATH and use
the printed previous launcher to roll back if needed. The extracted copy
can be removed. Studio, version and documentation lookup work without
launching Blood. Run `vamp new garden --full-stack --no-wasm` in the
destination parent to create an app with the bundled libraries.
Preparing the lock, checking, running tests and
building a release require Blood and its dependencies. Keep the compiler and
linker available to the child process. No shell configuration is changed.

From the framework workspace run the [archive tests](../../framework/distribution/archive_tests.blood)
and [independent installation test](../../framework/test/distribution_smoke_tests.blood).
The [Studio installation check](../../framework/test/studio_smoke_tests.blood)
installs the extracted bundle twice in a temporary home. It opens the raw
catalog and the backend sign-in page with no development overrides, then
checks that the two modes use separate journals.

```sh
blood test --engine native distribution
VAMP_TEST_STUDIO_BUNDLE="$PWD/../tools/package_cli/extracted" blood test --engine native -k "an extracted bundle installs Vamp"
VAMP_TEST_STUDIO_CONTENT="$PWD/../tools/package_cli/extracted" blood test --engine native -k "the installed CLI publishes a static blog"
blood test --engine native --show-output test/distribution_smoke_tests.blood
```

The static blog exercise requires the static page and media helpers in the
bundle, plus access to the pinned Hemocortex Git dependencies. It creates a
fresh project, links a cover and gallery through Studio and exports the same
large articles and public media
from both the running server and the closed file.

The distribution test verifies the archive twice, rejects damaged bytes, moves the extracted
tree to a path containing a space and resolves the new executable first
on a temporary PATH. It creates a fresh app, checks it, runs its tests and
builds a release. A library version mismatch must then make `vamp doctor`
identify the exact manifest. The test cleans up its own temporary files.
