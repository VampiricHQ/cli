# Start a Blood project

Choose an unused directory name made of lowercase words separated by underscores.
Run the command outside an existing workspace. You need an installed Blood
compiler on `PATH`. These projects have no Web, database or registry dependencies.

| Command | Starting point | Try it |
| --- | --- | --- |
| `vamp new greet --blood bin` | `main.blood` with an executable entry and a greeting test | `cd greet && vamp run` |
| `vamp new parser --blood lib` | `lib.blood` with a public function and a test | `cd parser && vamp test` |
| `vamp new toolkit --blood workspace` | `app/` calls `toolkit_lib.greet()` from `lib/` | `cd toolkit && vamp test && cd app && vamp run` |

## Review and create

```sh
vamp new toolkit --blood workspace --dry-run --json
vamp new toolkit --blood workspace
cd toolkit
vamp setup --offline
vamp ci
cd app
vamp run
```

The preview asks the installed compiler for its version and lists the proposed
files in `data.changes`. It leaves the project directory absent. Creation uses
the compiler's `blood new` templates in a private sibling directory, pins the
version in `package.blood` or `workspace.blood`, and runs `blood pkg lock`.
Commit the resulting `package.lock` even when the dependency list is empty.
The project appears under its final name only after frozen checks and example
tests pass and the files match the preview. A workspace shares one pin and lock.

To choose an installed version, set `BLOOD_TOOLCHAIN` for the command, for
example `BLOOD_TOOLCHAIN=0.0.28 vamp new greet --blood bin`. A package created
inside a standalone package inherits its pin. A conflicting selection fails.
Start a workspace outside any existing package. Vamp won't replace a project,
follow a destination symlink or reuse a stale `.vamp-new-NAME` staging directory.

The `--blood` option skips the Web prompts. Use `vamp new NAME` for the Web
wizard or `vamp new NAME --yes` for its unattended defaults. Mixing those
defaults or Web-specific options with `--blood` is a usage error.
