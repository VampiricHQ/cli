# Review a Blood dependency offline

From a package or one of its subdirectories, inspect the current package, then
pick a dependency to follow. These examples use a project that depends on
`http`, which in turn depends on `html`.

```sh
vamp pkg info
vamp pkg info http --json
vamp pkg why html
vamp pkg why html --json
```

At a workspace root without its own package, supply a member or dependency
name to `vamp pkg info NAME`. Dotted names such as `sql.sqlite` are valid.
`vamp pkg why NAME` shows dependency paths across the workspace. A path marked
`(test only)` reaches the package through a test dependency.

Vamp uses the project’s selected compiler and asks Blood for a frozen, offline
report. It does not build the project, download missing packages or write a
lockfile. An uncached Git dependency can still be reviewed from the lock.
Use `vamp setup --dry-run` to inspect missing prerequisites.

## Automation

Read `data.pkg_review` on success. Both commands report the package name,
version, compiler in `blood`, source kind, Git commit when available, capabilities
and native binding permission. `info` reports direct dependencies in `deps` and
the compiler’s cache status in `cached`. `why` reports `chains` of package
`nodes` with a `test_only` flag. Empty lists can be omitted.

The CLI keeps the first 12 paths in Blood’s order. When there are more,
`data.pkg_review.paths_omitted` counts them. It rejects compiler reports over
1 MiB, paths over 32 nodes and review payloads over 64 KiB. Review data
excludes source URLs, cache paths and raw compiler messages.

Exit status 2 indicates invalid arguments or a missing package selection.
Exit status 1 covers a missing package (`VAMP_PKG_NOT_FOUND`), a rejected
query, an unsupported compiler or an invalid report. Check `errors[0].code`
and the accompanying hint before retrying.
