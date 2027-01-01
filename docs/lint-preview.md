# Preview Blood lint fixes

From a package or workspace, run either command.

```sh
vamp lint --fix --dry-run
vamp lint --fix --dry-run --limit 10 --json
```

Vamp uses the selected project's compiler and current member. It runs
`blood --json lint MEMBER --fix --dry-run --frozen` and leaves sources and
the lockfile unchanged. Both flags are required for a preview. A plain
`vamp lint` still reports the original findings.

For example, Blood can suggest removing `.clone()` from a `u64` value.
The preview identifies the rule, file, line and column and includes the
compiler's suggestion when available. Review and edit the source yourself,
then run `vamp lint` again.

| Exit | Meaning |
| --- | --- |
| 0 | Blood found no warnings or errors that would remain after the proposed fixes. |
| 1 | Warnings or errors would remain, or the compiler could not produce a preview. |
| 2 | Invalid Vamp options, including either preview flag on its own. |

In JSON, `data.lint_findings` counts all original findings, including
advice. `data.count` counts proposed fixes and `data.failed` counts
unresolved warnings or errors. The `data.changes` list contains preview
locations and suggestions. Unresolved rules appear in `errors`. Empty lists
of changes are omitted. Source snippets are excluded.

By default Vamp shows up to five fixes and five unresolved findings.
`--verbose` raises each limit to twenty. Use `--limit 1` through
`--limit 100` to choose another limit. `data.truncated` counts omitted
items. A compiler that rejects the preview flags returns
`VAMP_LINT_UNSUPPORTED`. Vamp never retries with `--fix` alone.
