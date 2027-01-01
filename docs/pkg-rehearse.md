# Rehearse a Blood library release

Run this development command in a clean Git checkout with a Blood library
at the repository root. Commit the compiler pin, `package.blood`, `package.lock`
and a nonempty UTF-8 license. Install the pinned compiler and restore any
locked dependencies with [setup](../README.md) first.

```sh
vamp pkg rehearse
vamp pkg rehearse --base v0.1.0 --json
vamp pkg rehearse --docs > ../API.md
```

Vamp reads Git objects at `HEAD` into a temporary directory and lists every
committed file. Ignored files stay behind. Blood checks the staged workspace
with the frozen lock. Include each example package in the workspace so Blood
can check its sources. A library cannot depend on a local workspace member.
An example can depend on the root library. Replace filesystem Git URLs with
published sources before rehearsing.

## Review the API

By default, Vamp looks for the nearest release tag reachable from the first
parent of `HEAD`. Tags on the candidate itself are skipped. Use `--base vX.Y.Z`
to select an exact local tag, including in a shallow clone. The earlier
revision also needs its root manifest and lock. Without an earlier tag the
report lists the current public API and marks the comparison as unavailable.

Blood prints declarations for both revisions with the same compiler. Vamp
compares the qualified names, kinds and printed signatures. A moved
declaration or a documentation edit alone does not count as a signature
change. Review additions (`+`), changes (`~`) and removals (`-`) before
choosing a version. These are review prompts. A passing check cannot
establish behavioral compatibility.

`--docs` prints Markdown with public declarations and their doc comments.
Redirect it outside the checkout to avoid creating an untracked input.
With `--json`, read `data.rehearsal` for the candidate and base commits,
file list, license path, checked packages and `api` details. Check
`api.compared` before interpreting an empty change list.

## Exercise a clean consumer

Commit a standalone test file in a separate namespace. For example, the
[executable test](../dev/framework/test/pkg_rehearse_smoke_tests.blood)
uses an `almanac` library and a `field_notes` example.

```blood
namespace field_notes

test "two weeks in the candidate library" {
    assert almanac.days(2) == 14
    assert almanac.week() == 7
}
```

```sh
vamp pkg rehearse --consumer example/consumer_tests.blood --json
```

Vamp copies just the selected test into a temporary package. Blood resolves
the candidate commit and its runtime dependencies with `pkg lock --offline`
in a fresh cache seeded from bare Git mirrors. Vamp compares each dependency's
source, revision, content hash, permissions and dependency list with the
candidate's frozen graph. It then runs the native tests with a frozen lock.
At least one test must pass and none can fail, skip or be refused.
`consumer_passed` is omitted when the test was not requested.

Run only trusted code. The temporary package isolates dependencies but
provides no OS sandbox. The manifest starts with no capability grants.
For a library that needs them, add an explicit list such as `--caps Fs,Clock`.
Vamp generates a grant for each transitive package that needs one. It refuses
capabilities outside that list, native bindings and callbacks. Inspect
`data.rehearsal.dependencies` to review each locked runtime package.
The consumer cannot rely on other example files, workspace helpers or an
uncommitted local copy of the library.

## Limits and next steps

- Commit a root `LICENSE` or `COPYING`, optionally ending in `.md` or `.txt`.
  Vamp checks that it contains text. The maintainer chooses and reviews the terms.
- Use regular files and portable paths with ASCII letters, digits, dots,
  hyphens and underscores. Symlinks and submodules are refused. Each revision
  can contain up to 2,048 files, 4 MiB per file and 32 MiB in total.
- API inspection covers up to 512 library source files, 1,024 public
  declarations and 256 KiB of API data. Test files and nested packages
  are excluded. Incomplete compiler output fails the rehearsal.
- Restore the locked Git mirrors before testing a consumer. Blood 0.0.24
  resolves `.Blood` and HTTPS Git packages from its v1 cache. This check
  supports up to 128 runtime dependencies. If a mirror is missing, run
  `vamp setup` or `blood pkg fetch` with network access and retry.
- Rehearsal creates no tag and publishes nothing. To
  [publish a reviewed tag](pkg-publish.md), use `vamp pkg publish`. Then
  [install it in a consumer](pkg-change.md#install-a-tagged-library) and
  verify that the resolved commit matches the rehearsal.
