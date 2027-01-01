# Run a Blood program

Inside an executable package, `vamp run` runs the entry declared in
`package.blood`. In a workspace, change into the member you want to run.
You can also give a path to a standalone Blood file, even outside a project.

```sh
vamp run
vamp run -- --help
vamp run tools/report.blood -- today "two words"
```

The first `--` separates Vamp options from program arguments. Everything
after it reaches the program, including `--json`, `--help` and any later
`--`. For a registered Web app operation, use `vamp runner`.

Package entries run from their package directory. Vamp resolves file paths
from the directory where you invoke it. A workspace or package pin takes
precedence over `BLOOD_TOOLCHAIN`. For scripts, Vamp checks the project
containing the file. With no pin it uses the selected Blood launcher and
shell setting. Vamp disables automatic compiler downloads and invokes
`blood run --frozen`. Use `vamp setup` to restore a checkout first.

## Input, output and status

In the terminal, Vamp connects the program directly to standard input,
output and error. You can pipe data through it. Vamp returns the exit
status from Blood and adds no progress lines or success message.

For machine-readable output, put `--json` before the separator.

```sh
vamp run --json -- --help
vamp run tools/report.blood --json -- today
```

Read `data.child_status`, `data.run.stdout` and `data.run.stderr` from the
JSON response. Blood compiler messages also appear in the captured streams.
A nonzero exit sets `ok` to false and adds `VAMP_RUN_EXIT` to `errors`.
If Vamp rejects the command before starting Blood, check `errors` for the
reason. There is no child status in that case.

JSON mode runs with standard input closed. Vamp captures up to 4 MiB and
replaces invalid UTF-8 with the replacement character. Omit `--json`
when piping input or streaming binary or larger output.
Captured streams can include sensitive data printed by your program.
