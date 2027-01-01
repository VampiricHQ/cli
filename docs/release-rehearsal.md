# Rehearse an app release

From a Vampiric Web app with its pinned Blood compiler and dependencies
installed, run the local checks before selecting a release for deployment.

```sh
vamp release rehearse
vamp release rehearse --project garden --environment staging --json
```

For a static publication that supports a JSON feed, use
`vamp release rehearse --feed content/posts.json`. Otherwise prepare the
publication's local development database first. Mixed publications use
the local SQLite development database. Stop writers before taking a copy.

Rehearsal runs the app's own code. Use a trusted project. The command
does not sign in to Cloud, upload artifacts, switch traffic or apply
migrations to the live database. A project slug and an environment
(`preview`, `staging` or `production`) label the report for the deployment
you plan to make.

## What a passing rehearsal verifies

| Mode | Local checks |
| --- | --- |
| Static | Export with the frozen lock into a private directory. Check every output against the export receipt and require a nonempty home page. Leave the existing `dist/` alone. |
| Native | Use the [native release](../README.md#package-a-native-release) for this Linux host. Copy the entire payload to a fresh directory, verify its hashes, migrate an empty database and check the applied migration order. Start the moved server on a port assigned by the OS, require HTTP 200 from `/ready`, send SIGTERM and require a clean exit. |
| Mixed | Package a snapshot and server together using a temporary copy of the SQLite database. Validate the pair with Web, move it and start the server. Check that HTTP GET `/` returns the exact exported home page. Require a clean exit on SIGTERM. Leave `tmp/releases/mixed` in place. |

The moved server starts without Blood or Vamp on its search path.
Declared credential names get placeholder values. A passing rehearsal
does not establish that real credentials, external services, production
data or a different target architecture will work. Only the native
application's primary database migration registry is exercised. Mixed
builds use an already prepared snapshot.

## Read and reuse the evidence

In a successful JSON response, read `data.release_rehearsal`.

- `plan` uses the same fields as the [deployment preview](../README.md#preview-a-deployment).
  Check the project, environment, target, app version, build arguments,
  compiler pin and `lock_sha256`. The report identifies a local build.
  `cloud_contacted`, `remote_verified` and `deployed` remain false.
- `revision` fingerprints the relative paths and contents of workspace
  Blood sources and the root lock. `git_head` records the Git commit when
  available. A working copy can differ from that commit. Rehearse again
  after source, content, asset or configuration changes.
- `vamp` identifies the CLI build. `settings` lists credential names.
  `database` identifies the runtime database type. `migrations` lists
  the applied primary migrations in order. Static and mixed releases
  perform no schema change and report an empty migration list.
- `plan.output` names the verified artifact folder relative to the app.
  Each item under `artifacts` includes the path within that folder, byte
  count and SHA-256. The overall `digest` also covers directory names.
  `probe` and `shutdown` record the HTTP path and clean exit for a
  server. Static reports leave these empty and false.

For self-hosting, keep the report alongside the release and compare the
artifact hashes at the destination before activation. A Cloud deployment
review can use the same project, environment, revision, lock and artifact
checksums. The hosted service still owns authorization and verification.

## Test the release without build tools

For a Linux x64 API, run `vamp build --release --json` and use the
`data.release.image` settings from that build. The following check ran
with Blood 0.0.24 and Web 0.0.21 on a fresh SQLite app named `solo`.

1. Copy the release directory to an empty location. Compare the SHA-256
   of `bin/solo` with its entry in `release.json`. Keep the source tree,
   Vamp and Blood outside the container.
2. Run the pinned Ubuntu image with a read-only root, no external
   network and the user ID from the receipt. Mount the release read-only
   at `/app` and an empty directory writable by that user at `/data`.
3. From `/app`, run the receipt's migration command in a disposable
   container, then start the server in a fresh container with the same
   mounts. For this app the commands were

   ```sh
   /app/bin/solo db migrate --database /data/production.sqlite3
   /app/bin/solo server --port 3000 --database /data/production.sqlite3
   ```

4. From a second container sharing only the server's network namespace,
   request `http://127.0.0.1:3000/ready` and require HTTP 200. Send SIGTERM
   to the server, check for exit 0 and run `/app/bin/solo db status
   --database /data/production.sqlite3` in a fresh container. Confirm
   that the database still exists before removing the disposable data.

This checks the packaged application on its declared runtime. A Cloud
worker, project authorization and live traffic require separate checks.

## If verification fails

Keep the active release and database in place. Review the build or
migration error, or check startup and the readiness endpoint for
`VAMP_RELEASE_READY`. A server that misses the shutdown deadline fails
with `VAMP_RELEASE_SHUTDOWN`. Review edited output directories before
moving them aside. Retry the same command after fixing the cause.

Reverting a binary does not reverse data changes. Before production
migration, check whether the previous release can use the new schema
and prepare an independently tested recovery point.
