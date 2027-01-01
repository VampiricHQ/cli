# Publish a Blood library

Use `vamp pkg publish` from a clean Git checkout with a committed compiler
pin, license, lock, and standalone consumer test. Set a stable `X.Y.Z`
version in the root library's `package.blood`. The version must be newer
than the previous local release tag. Fetch the full release history first.

## Review the candidate

```sh
git remote get-url --push --all origin
vamp pkg publish --remote origin --consumer example/consumer_tests.blood --json
```

Use a trusted repository and test. The preview runs the
[consumer rehearsal](pkg-rehearse.md#exercise-a-clean-consumer), including
native code, then checks the named remote for the proposed tag. It creates
no tag. Select one push destination, using HTTPS, SSH or an absolute path to
a local Git repository. Use a credential helper or SSH agent for access.
Git prompts are disabled. Keep credentials out of the remote URL.

Check the file list, public API changes, dependency revisions and grants
in `data.rehearsal`. Confirm the package version, tag, exact commit and remote in
`data.publication`. Vamp reports the SHA-256 of the destination URL, without a
trailing newline, so the URL stays out of logs. Add `--caps Fs,Clock` only if
the consumer needs those permissions. Choose the grants before approval.

## Apply the approval

Repeat the reviewed command, replacing `DIGEST` with
`data.publication.approval` from that preview.

```sh
vamp pkg publish --remote origin --consumer example/consumer_tests.blood --apply DIGEST --json
```

Vamp repeats the rehearsal. A changed checkout, commit, version, comparison,
remote destination, consumer or grant set invalidates the approval before
Vamp runs any native consumer tests. A
matching approval creates a lightweight tag such as `v0.2.0` and pushes only
that tag. The push includes the commit and its reachable history. Make sure
this history is ready for the selected remote.

Vamp fetches the tag into a new bare repository, checks the commit, then
resolves the tag in a fresh consumer. Blood checks the frozen graph and runs
the selected test again. Verify `published` and `verified_tests` in
`data.publication`. Reapplying the same approval to an unchanged release
checks the existing tag again.

## Recover from a failed publication

- A stale approval or a tag pointing to another Git object returns status 3.
  Review a fresh preview or choose a new version. Vamp never replaces a tag.
- After an interrupted push, inspect the remote with
  `git ls-remote --tags origin refs/tags/v0.2.0`, substituting the reviewed tag.
  The local tag remains. Repeat the approved command to retry.
- A `VAMP_PKG_VERIFY` failure means the tag was published and the remote
  consumer check failed. Check the remote, compiler and cached Git mirrors.
  Retry the same approval if those inputs are repaired. For source changes,
  publish a new version.

See the [disposable publication test](../dev/framework/test/pkg_publish_smoke_tests.blood)
for a local bare remote and a library with a transitive Blood dependency.
