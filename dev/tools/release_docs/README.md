# Check public guides against two Vamp builds

Use Blood 0.0.24 in this directory. Pass the installed or extracted release
executable first, the extracted candidate second, then the three **public**
site roots in the order below. Both binaries must be trusted. Keep the
private Cloud service checkout out of this check.

```sh
export VAMP_CLI="$HOME/tmp/candidate/bin/vamp"
blood test --frozen --engine native
blood run --frozen -- \
  "$HOME/.local/bin/vamp" "$VAMP_CLI" \
  "$HOME/Work/vampiric.dev" "$HOME/Work/hemocortex.com" \
  "$HOME/Work/public/vampiric.cloud"
```

The checker invokes only `version --json` and `commands --json` in an empty
working directory, with no normal PATH or credentials. It reads the current
files on disk, including uncommitted edits. It never executes website code,
runs the examples or contacts a service. Argument order establishes which
binary is released, even when a development binary reports an older version.

## What the check covers

- Vampiric Web and CLI guides in `vampiric.dev/site/pages/*.html`
- Studio walkthroughs in `hemocortex.com/site/app/pages/*.blood`
- Public instructions in `vampiric.cloud/app/pages/*.blood`

The scan compares literal `<code>` snippets and multiline shell blocks
against command paths, long options, usage, arguments and examples in the
two catalogs. It handles grouped shell commands, `&&`, backslash continuation
and `./bin/vamp`. It skips inline warnings about `VAMP_COMING_SOON` in older
releases. It does not parse arbitrary shell programs, infer runtime values,
verify extension inventories or check browser interactions.

Introduce candidate-only instructions with “unreleased”, “development
build”, “development-only” or “development preview” in the same section.
A new `<h2>` or `<section>` resets that scope. Account operations in Cloud
guides need explicit local editor context. The current CLI supports a
loopback editor, offline deployment plans and local rehearsals only.

## Reading the JSON report

| Exit | Meaning |
| --- | --- |
| 0 | All recognized examples are supported and development-only instructions are labeled. |
| 1 | Review `errors`. Each finding identifies the source file and line. |
| 2 | A binary, catalog, required page or input directory is missing or unusable. |

`requires_development` lists marked examples unavailable in the baseline.
A nonempty `option` identifies a flag missing from that build. `exact_examples`
counts literal matches to candidate help examples. `unreferenced` identifies
candidate commands absent from the Vampiric guide pages for editorial review.
It does not require every alias or internal command to appear in a tutorial.
Each `source_sha256` identifies the sorted file names and content digests
used in the check.

## Local check on 2027-01-01

Blood 0.0.24 passed six native checks on Linux x64. The
[published Linux archive](https://github.com/VampiricHQ/cli/releases/tag/v0.0.23)
passed its SHA-256 check. Its extracted 0.0.23 CLI exposed 138 commands.
The paired development candidate reported 0.0.21 and exposed 270. The
installed 0.0.22 baseline gave the same counts as 0.0.23 on these pages.

| Site | Checkout | Source digest prefix | References | In baseline | Marked development | Errors |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| vampiric.dev | e28cd96 with local edits | `8d01035426a7` | 385 | 328 | 56 | 1 |
| hemocortex.com | 97cb456 with local edits | `cd6c26c10bd4` | 27 | 13 | 14 | 0 |
| vampiric.cloud | e70f6d7 | `aa49cb43bbaa` | 3 | 3 | 0 | 0 |

The check exited 1. All three executables returned `VAMP_UNKNOWN_COMMAND` for
`vamp db`, listed in `vampiric.dev/site/pages/structure.html` on line 134.
Using `vamp db status` in a temporary copy made the same check pass with
415 references and no errors. The three site checkouts remained unchanged.
