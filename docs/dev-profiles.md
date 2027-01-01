# Run Web and jobs together

In a trusted Web app, choose the services you need for local development.

| Profile | Services |
| --- | --- |
| `web` | Web server and the built-in source and asset watcher |
| `jobs` | Web, watcher and a continuous worker for one queue |
| `full` | Web, watcher, worker and a scheduler |

The watcher, `vamp db prepare` and `vamp jobs` compile the same app entry
with Blood's `--dev --opt 0` settings. This saves optimization time during
local development. Explicit builds, frozen CI and releases keep their own
compiler settings.

For a Hemocortex app, prepare its development database first. Then preview
the plan and run the app.

```sh
vamp dev --with-db --profile full --dry-run --json
vamp dev --with-db --profile full --port 0
```

The preview checks the profile, provider and declared settings. It does
not reserve ports, check a running schema, compile, start services or change
files. The live command uses an existing project listener when one is
available. Otherwise it starts one for the session. To use an existing
loopback listener explicitly, replace `--with-db` with
`--database hc://127.0.0.1:4949`, using your listener's port. A worker and
Web need a shared listener for Hemocortex. They cannot share an embedded
`.hcx` writer.

For a prepared SQLite app, omit `--with-db`. To work on the mail queue,
use the following command.

```sh
vamp dev --profile jobs --queue mail
```

Workers default to the `default` queue. A `full` session runs `jobs tick`
at startup and every 30 seconds while the supervisor is idle. A tick can
enqueue jobs for **all** configured queues. The worker only consumes the
selected queue. Run an additional `vamp jobs work` with the same database
and another queue if needed. Use a development database where processing
jobs and their side effects is intentional.

## Readiness and shutdown

The CLI names missing keys from `config/credentials.json` and checks the
worker's opt-in `VAMP_APP_SETTINGS` list. Only the worker receives those
app settings. The profile report excludes values and private Studio links.
Keep `VAMP_PROFILE` set to `development` or leave it unset.

Wait for the Web URL. The CLI checks the server's port report, runs
`jobs list` against the selected database for worker profiles, checks
that the worker stays running through startup, and waits for the first
scheduled tick in `full`. The readiness output includes the local mail
command and, for a listener, a Studio command that attaches to that exact
address. Run these from the project in another terminal.

With `--json`, readiness and progress go to stderr. Stdout contains one
final response. Look for `data.dev_profile` on a successful preview or
shutdown. A ready event can repeat after a restart. With `--port 0`, a
replacement Web server can have a new port.

The watcher handles asset and source changes in the same session. A failed
build leaves the previous processes serving. A successful rebuild replaces
the app processes. Between rebuilds, an unexpected Web or worker exit gets
one independent restart. A failing scheduler check gets one retry. Persistent
failures identify the affected service and end the session.

Press Ctrl-C to stop. The CLI drains the worker and server and closes a
database listener it started. Existing listeners stay up. Plain `vamp dev`
and `vamp dev --with-db` keep their original single-server behavior.
