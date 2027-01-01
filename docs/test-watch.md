# Watch a focused test

Run the watcher from the package whose tests you want to repeat. Choose
the exact test name from `vamp test --list`, or supply a file path.

```sh
vamp test -k sample.selected --exact --watch
vamp test test/parser_tests.blood --watch --json
```

Vamp runs the request immediately and keeps its selection after an edit.
It waits for a quiet poll before starting the next run. A save during
compilation schedules a rerun. Ordinary test and compiler failures keep
the watcher running so you can fix the code and save again.

## Plain Blood projects

In a workspace, the watcher follows source edits across declared members,
including packages reached through wildcard patterns. Changing a sibling
library reruns the chosen tests in your original package. Editing
`workspace.blood`, a member manifest or the root `package.lock` also
triggers a fresh selection. A standalone package uses its own lockfile.

Vamp reopens the project from the original working directory and checks
the current compiler pin before the next run. It stops if the pin is
malformed, a member declares a conflicting pin or the selected package
disappears. Correct the manifest and start the watcher again.

## Web applications and output

Web applications keep the same source and asset inputs as `vamp dev`.
Restart their watchers after changing a lockfile or another member.
Watchers ignore build output in `tmp`, local databases and hidden files.

Progress goes to standard error. With `--json`, standard output contains
one final result. Press Ctrl-C between runs to return the latest result.
Interrupting an active run cancels it.
