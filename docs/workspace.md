# Select workspace packages

Run `vamp workspace` from the workspace root or any member. It reads the
local Blood manifests without building packages or installing a compiler.

```sh
vamp workspace
vamp workspace --json
vamp workspace --member blood_highlight
vamp workspace --changed HEAD --json
```

With no selector, Vamp lists every member. Use `--member NAME` to see a
package and every local package that depends on it, directly or through
another member. Names come from `package.blood`. An executable entry is
optional. A standalone package forms a workspace of one.

Use `--changed BASE` to compare the checkout with a local Git revision.
Vamp looks at tracked edits and untracked files that Git does not ignore.
It excludes its own untracked `tmp/bin/NAME` and `tmp/bin/NAME.wasm`
outputs for members with an entry. Tracked edits always count.
The deepest matching member owns each changed path. In Blood Highlight,
changing `highlight.blood` selects the renderer, its CLI and the Obsidian
Wasm integration. Changing only `cli/main.blood` selects the CLI. A clean
checkout compared with `HEAD` selects nothing.

## Read the plan

The JSON response includes `data.workspace` with the following fields.

| Field | Meaning |
| --- | --- |
| `v` | Workspace report format, currently `1`. |
| `root`, `toolchain` | Absolute project directory and declared compiler pin. An empty pin means none was declared. |
| `members` | Packages ordered by relative path. Each includes `path`, `name`, `entry`, `dependencies`, `dependents`, `reason` and `skip_reason`. |
| `selected` | Selected package names in the same order. Selected members have a `reason`. Skipped members have an empty `reason` and a `skip_reason`. |
| `complete` | Whether Vamp could identify the local members and dependency edges. |
| `fallback` | Reason Vamp selected all known packages when it could not safely narrow the plan. |

For example, after editing only `cli/main.blood` in Blood Highlight,
`vamp workspace --changed HEAD` lists the CLI as changed and explains
that the Obsidian package and its dependencies are unchanged. On a clean
checkout it reports `no workspace changes` instead. Use `selected` for
automation so scripts do not need to match the wording of an explanation.

Membership supports explicit paths, `.`, one-level `/*` and recursive
`/**` patterns. Both ordinary and test dependencies contribute direct
edges. Blood and Git dependencies are external to this graph.

A missing Git revision, a changed workspace manifest or lockfile, an
unowned change or an incomplete graph widens selection to all packages.
Vamp rejects unsafe member paths, conflicting pins, invalid manifests
and ambiguous package names. Fix those inputs before using the plan.

## Run a selection

For plain Blood projects, use `--workspace` with `check`, `test` or
`build`. Add `--changed` to include only changes since `HEAD` and
their consumers. Use `--base REV` for a different revision. Each command
returns the selection in `data.workspace` alongside its own result.
A clean comparison does no work. A missing revision runs all members.

```sh
vamp check --workspace --lint
vamp test --workspace --changed --base HEAD --list
vamp test --member blood_highlight
vamp build --workspace --wasm-member blood_obsidian
```

On these tools, `--member NAME` selects one package by name. For a test
run Vamp uses Blood's direct test list for that package, excluding tests
that only reach it through another member. To see those consumers too,
inspect `vamp workspace --member NAME`.

Build checks the selected sources with frozen dependencies. Each executable
goes in the member's `tmp/bin/`. A library with no entry gets checked and
produces no executable. For the Blood Highlight example, the Obsidian entry
exports a Wasm library. Supply its name with `--wasm-member` and put
`wasm-ld` on PATH. The example produces `cli/tmp/bin/blood_highlight_cli`
and `integrations/obsidian/tmp/bin/blood_obsidian.wasm`. Each invocation
asks Blood to build the selected entries by default. Use application
commands from the Web app directory for Web builds.

## Preview and reuse native outputs

```sh
vamp build --workspace --reuse --dry-run --json
vamp build --workspace --reuse
vamp build --member orchard --reuse --dry-run
```

The preview leaves the checkout and cache alone. Read `data.reuse` for
each executable’s member, output, decision and reason. Compare up to 32
changed paths or toolchain inputs with the last successful build, plus
an omitted count. The first build has no previous input list.

The opt-in cache covers local Blood executables on Linux x64 with a
managed compiler and an empty external dependency lock. Use it for
projects built from Blood sources and their manifests alone. All
workspace Blood files, including sibling packages, contribute to the key.
The input check ignores ordinary full-line comments about native bindings
but still hashes those comments. Editing a comment invalidates reuse.
The key also includes the lockfile, entry, compiler pin, tool identities,
host target, build flags and compiler environment. A clean preview can
therefore report `restore` even after deleting the binary.

Vamp checks the selected sources with Blood on every real build. It
copies matching executables from a private cache outside the workspace,
checks the recorded file identity and reads the inputs again before
replacing the output. A missing receipt or altered cache file triggers a
build. Inputs changing during a build prevent publication. Wasm, external
dependencies, native bindings and inputs Vamp cannot verify use the
ordinary build path. Tasks, test results, migrations, deployments and
release packages never use this command’s cache.

## Reproduce the Blood Highlight workflow

After [building Vamp from source](../README.md#build-from-source), stay in
the staged framework directory with `VAMP_CLI` set. On Linux x64, use a
local [Blood Highlight checkout](https://github.com/VampiricHQ/blood_highlight/tree/9b8430d40db479d110993a35f609a3b0d4553f42),
Blood 0.0.24 and 0.0.28, system Clang with wasm32 support, `wasm-ld` and
`wasm-validate`. Point the test at the checkout and the compiler store.

```sh
VAMP_TEST_BLOOD_HIGHLIGHT=/path/to/blood_highlight \
VAMP_TEST_BLOOD_STORE="$HOME/.blood/toolchains" \
BLOOD_NO_VERDICT_CACHE=1 blood test --frozen --engine native test/workspace_highlight_smoke_tests.blood
```

The test clones the local HEAD and copies both compilers into a temporary
home. It edits the renderer, tests and builds both consumers, validates
the Wasm module and checks a Markdown round trip. A CLI-only edit narrows
the test set and leaves Wasm untouched. After restoring a deleted native
executable, the test changes the compiler pin and checks that both outputs
rebuild without changing the lock.
