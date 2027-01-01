# Review a dependency change

Run inside a Blood package or a workspace member. Keep an exact `toolchain` pin in the top-level manifest and install it with `vamp setup`. If you are starting a library without a lockfile, run `blood pkg lock` and review the new lock before changing dependencies.

```console
vamp pkg find html
vamp pkg add html --offline --json
vamp pkg add html --offline --apply DIGEST
vamp pkg info html
vamp pkg why html
vamp pkg update html --offline
vamp pkg remove html --offline
```

`find` looks for an exact first-party package name in the pinned compiler's bundled guide. It works without a lockfile. Blood 0.0.24 and 0.0.28 have no registry search command. For an installed dependency, [inspect its metadata and paths](pkg-review.md).

`add`, `remove` and `update` preview a single named change by default. Read the affected files, the before and after records for the named package and affected dependencies, revisions, capabilities and native permissions. To accept, repeat the same command with `--apply` and the displayed 64-character digest in place of `DIGEST`. A no-op has an empty digest. Updating asks Blood to resolve the named dependency under its existing manifest constraints. To change an exact Git revision, preview `add` with a new commit.

## Sources and permissions

```console
vamp pkg add sql --caps Clock
vamp pkg add html --test-only
vamp pkg add vamp_image --github VampiricHQ/vamp_image --rev 32e47f9978097df45434ccab5a16849ffda48d57 --caps Fs,Process
vamp pkg add vamp_image --github VampiricHQ/vamp_image --tag v0.0.7 --caps Fs,Process --json
```

Bare names select first-party Blood packages. For GitHub, supply an owner and repository with either a full 40-digit hexadecimal commit or a release tag of the form `vX.Y.Z`. Vamp declines branch names, arbitrary URLs and local paths. Supply direct capabilities as a comma-separated list and review `--allow-ffi` before permitting native code. Blood reports missing direct and transitive grants separately. Check transitive grants in the manifests with `blood pkg add --dry-run` before editing them. Vamp never approves missing grants automatically.

## Install a tagged library

The last two commands above select the same revision of `vamp_image`. With `--tag`, Vamp asks Blood to resolve the tag in a temporary project, then stages the change from the original manifests at the full commit. Check `data.pkg_change.tag`, `commit` and the requested permissions. Verify the commit against the release you intend to install. Offline resolution can use a previously cached commit even if the local Git mirror has since changed. Use `--rev` for an independently verified commit.

Repeat the tag command with `--apply DIGEST` using the approval from that preview. The manifest and lockfile pin the commit. The tag is resolved again at apply time. A different result requires another review. Repeating the same preview after installation reports no changes. Use `vamp pkg info vamp_image` to inspect the installed revision and `vamp test` to exercise the consumer. To move to a new release, preview `pkg add` with its new tag.

## Safety and automation

The pinned Blood compiler resolves changes in a temporary copy of the manifests and lockfile. It can fetch packages into its cache unless you supply `--offline` or set `BLOOD_OFFLINE=1`. Offline resolution may require cached Git mirrors in addition to already unpacked dependencies. The CLI runs frozen metadata queries on both sides of the change. It does not run application code. The preview rejects unsupported reports, more than 32 changed lock entries or a review over 256 KiB.

Approval covers the checkout, selected member, request, workspace manifests, original lock and proposed file contents. The CLI resolves again before applying and rejects a changed plan. It checks the original files under the existing apply lock, stages replacements and restores displaced contents if a later edit fails. If recovery is interrupted, inspect `.vamp-apply/journal.json` and its saved originals before retrying.

With `--json`, read `data.changes` and `data.pkg_change`. The requested package is `name`. Compare the `before` and `after` arrays by package name, including `source.commit`, `deps`, `test_only`, `caps`, `allow_ffi` and callback permissions. The response omits source URLs, raw manifests and cache paths. Read `approval` only on a successful preview. A successful write sets `applied` to true. Exit 1 signals a lookup or resolution failure, 2 signals invalid arguments and 3 signals missing grants or a stale approval. Review `required` for missing permissions.

Use `vamp add` for reviewed Web extensions and `vamp update` for CLI and application upgrades.

## Offline regression

From the staged development framework, select the local CLI with `VAMP_CLI`. Set `VAMP_TEST_BLOOD_STORE` to a store containing `v0.0.24` and `v0.0.28` and `VAMP_TEST_BLOOD_MIRRORS` to Blood's `v1/pkgs/git` cache directory containing both public mirrors. The fixture copies the two compilers and the Blood and vamp_image mirrors into a disposable home.

```console
blood test --frozen --engine native vamp/pkg_change_tests.blood test/pkg_change_smoke_tests.blood test/pkg_tag_smoke_tests.blood test/command_contract_tests.blood
```

The tag test needs the `v0.0.7` tag and its parent in the `vamp_image` mirror. It moves the tag in a private copy to check that the CLI rejects a stale approval. A separate consumer gets just the approved manifest and lockfile, a compiler, bare mirrors and a Blood test. Blood 0.0.24 first needs `blood pkg fetch --offline` to populate package receipts. The fixture checks that the files stay unchanged, then runs a frozen offline fetch and a native test of the installed library.
