# Run Blood scripts across a workspace

In a plain Blood package, put `vamp.tasks.json` beside `package.blood`.
Keep the scripts in the same package. For example, declare these tasks in
a package called `app`.

```json
{
  "v": 1,
  "tasks": [
    { "name": "prepare", "script": "tools/prepare.blood" },
    { "name": "verify", "script": "tools/verify.blood", "depends": ["prepare"] }
  ]
}
```

A second member can require the same preparation by using
`"depends": ["app:prepare"]`. Each unqualified prerequisite belongs to
the package declaring it. These task edges are explicit. A package
dependency alone never runs a script.

```sh
vamp tasks
vamp tasks run verify --dry-run --json
vamp tasks run app:verify
vamp tasks run verify --parallel 2 --dry-run --json
vamp tasks run verify --parallel 2 --json
```

`verify` selects every task named verify. `app:verify` selects only the
task from app and its prerequisites. Review the scripts before executing
them. They run as your user and can change files. Listing and previewing
read files without starting the compiler or any script.

Run the same command in CI after `vamp setup --offline` when the pinned
compiler and dependencies are already available. Vamp invokes
`blood run --frozen` from the declaring member. It supplies the selected
toolchain and uses the same environment allowlist as other compiler
commands. It launches one task at a time by default. With `--parallel 2`,
up to two ready scripts share a batch. Choose this only when independent
scripts can run together.

## Read the result

`data.task_plan.steps` gives the execution order. Each step includes
a qualified ID, package directory, script path, prerequisites, batch
number and status. Tasks within a batch are ordered by ID. Each shared
prerequisite appears once. Before a batch starts, Vamp checks that each
script is still a regular file in its package. If a prerequisite removed
a script, that step fails and the other scripts in the batch stay
`planned`. Once a batch starts, Vamp waits for both tasks and reports
every failure in plan order. It exits 1 after a failed batch and leaves
later tasks `planned`. The report omits child output. To debug a script,
run `vamp run tools/verify.blood` from the declaring package.

The planner refuses an incomplete workspace, duplicate IDs, a missing
script, a missing prerequisite or a cycle in the selected graph. Use
regular files with direct paths and simple names. Each task file is
limited to 64 KiB, with up to 256 tasks across the workspace and 32
prerequisites per task. Each execution has a ten-minute timeout and
a 4 MiB output limit. No task result is cached.

Inside a Vampiric Web app, `vamp tasks` continues to list registered
application operations. Run those with [vamp runner](../README.md).
