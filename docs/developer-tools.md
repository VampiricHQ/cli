# Work on a plain Blood project

Use a development build of Vamp with Blood 0.0.24 installed. The
[executable example](../dev/framework/test/developer_tools_smoke_tests.blood)
exercises CI, editor selection, offline help and a compiler reproducer.
No Web app, account or database is required.

## Reproduce a CI failure

Start in a new directory named `badge`. Save this as `package.blood`.

```blood
Package {
    name: "badge"
    version: "0.1.0"
    toolchain: "0.0.24"
}
```

Create `test/badge_tests.blood` with a deliberately failing test.

```blood
namespace badge

test "red flag" { assert false }
```

Run `vamp ci --json`. Exit 1 is expected. The first item in `errors`
identifies package `badge`, member `.`, Blood `0.0.24`, the test file and
the declaration at line 3, column 1. Use the `rerun` array as individual
arguments in the failing package. Preserve spaces and quotes in each
argument. For a reproducible generated case, Vamp returns the replay token
instead of a name filter.

```sh
vamp test --exact -k 'badge.red flag'
vamp editor 'badge.red flag'
vamp editor 'badge.red flag' --write
```

The first command repeats the failure. The second checks the exact test
against the pinned compiler's test list and prints a run configuration.
The last saves it to the workspace's `.run/` directory. Open that workspace
with [JB Blood](https://github.com/VampiricHQ/jb-blood), select **Vamp badge.red flag**
and run it. Configure the IDE to use the project compiler. Editing a saved
configuration prevents Vamp from replacing it. A name-based IDE run selects
the test. Use the terminal replay arguments to reproduce a particular seed.

Change `false` to `true` and rerun both selections. Run `vamp ci` to
check the whole package.

## Find a dependency offline

Add this field inside the package declaration.

```blood
    deps: [Dep { name: "html", source: .Blood }]
```

Run `blood pkg lock` once with the pinned compiler and its package store
available. The following lookups work offline.

```sh
vamp docs --guide list --search testing
vamp docs --guide testing --search exact
vamp docs --api html --search Attr
vamp show html.Attr --docs
```

An API search shows up to 20 public entries from the compiler's first
2,000 signatures. A guide search shows up to ten matching lines. In
`data.topics`, `version` identifies the compiler. A missing package or an
empty result fails the lookup. Review dependencies with `vamp pkg info`.

## Extract a compiler reproducer

Save this deliberately invalid file as `cause.blood` inside the package.

```blood
namespace badge
pub fn number() -> u64 { "oops" }
```

```sh
vamp reproduce cause.blood --json
vamp reproduce cause.blood --output ../issue
cd ../issue
blood check . --frozen
```

Vamp compares the first compiler error in the project and in a standalone
package with just that file. Both checks must identify the same error code
and position. The last command should report `type_mismatch`. The output
directory must be new and outside the workspace. Vamp copies the **entire**
selected source file, up to 64 KiB. Remove unrelated code, credentials and
private data before sharing. Nothing is submitted automatically.

## Use the installed command registry

Run `vamp completions bash`, `vamp completions zsh` or
`vamp completions fish` and review the generated script. Save it in
your shell's completion directory, or source the Bash script in the
current session with `source <(vamp completions bash)`. For Zsh, name
the file `_vamp` on your `fpath` and run `compinit`. For Fish use
`~/.config/fish/completions/vamp.fish`. Regenerate after changing builds.

The scripts suggest command paths from `vamp commands --json`. Editors
and agents can use `vamp help test --json` or call the read-only MCP tool
`command_schema` with `{"query":"test"}` on `vamp docs serve`. Both expose
the same arguments, examples and flags describing command behavior.
The docs server only reads installed metadata. Project lookups require
an explicit local CLI command.
