# Plan and verify a Blood app locally

Development builds can plan a deployment and check local artifacts without a
Cloud account. Choose a workspace member by its **package name**. All paths
are relative to the workspace root. Use the project's pinned Blood compiler
and restore its locked dependencies first. Run `vamp workspace` to see the
members. Generated Vampiric Web apps keep their [existing deployment
plan](../README.md#preview-a-deployment) without `--package` or `--mode`.

## Static sites

For a Blood Web exporter named `landing`, plan the build and then check the
directory produced by your usual export command.

```sh
vamp deploy --dry-run --project garden --package landing --mode static --assets target/site
vamp cloud verify --project garden --package landing --mode static --assets target/site --json
```

The plan reads frozen package metadata and shows the compiler command.
Verification checks an **existing export**. It does not run the exporter or
rebuild browser assets. A successful check requires a nonempty `index.html`.
It reports the public file count, bytes and SHA-256 of the sorted inventory.
The limits are 25,000 files, 2,048 directories and 200 MiB in total.

A Blood Web static export can contain `.bw-manifest`, `build-manifest.json`
and `_headers`. Vamp omits these three regular files at the export root
from the public inventory and leaves them on disk. Review host-specific
header rules separately. Keep credentials, source, databases and symlinks
outside public directories. Review all files before sharing an export.

## Review a Canvas export

Unpack the public files from a reviewed Canvas release into `dist/`, or
use the output from its local renderer. Keep the private Build JSON and
drafts outside this directory. From the parent directory, run

```sh
vamp cloud canvas --assets dist --origin https://garden.example --max-bytes 2000000 --json
vamp preview --port 8080
```

The first command reads files only. It works without a project, compiler,
network or login. The second serves `dist/` on loopback for visual review.
Use the actual site origin to check absolute links to your site. Vamp checks
root-relative and page-relative links, HTML resource paths, Canvas refresh
redirects, sharing images and stylesheet `url()` references. It skips other
origins and fragment targets.

Save `data.canvas.sha256` from a trusted review. It identifies the sorted
public file inventory in `vampiric.cloud/static-v1` format. The CMS snapshot
and the build receipt each have their own digest. Compare a later export
against the saved value, even if the total size is unchanged.

```sh
vamp cloud canvas --assets dist --origin https://garden.example --max-bytes 2000000 \
  --expect "$REVIEWED_SHA256" --draft-markers tmp/drafts.txt --json
```

Choose unique draft-only slugs or phrases. Store one literal per line in
the private marker file (1–32 markers, up to 4 KiB total). The check looks
for exact, case-sensitive matches in public paths and UTF-8 HTML, CSS, SVG,
XML, JSON and text files. It never prints markers or page contents.
Encoded variants, images and other binary content require manual review.
Only Cloud can verify CMS permissions, revision freshness and approval.

The total budget includes HTML and assets. The maximum is 200 MiB across
25,000 files and 2,048 directories. Inspected text files are limited to
16 MiB each. Use plain files with a nonempty root `index.html`. Keep script
bundles, symlinks and hidden files out of this profile. A failed review
exits 1. Invalid command options exit 2. Neither command uploads the site.

## Stateless HTTP services

For an HTTP package named `weather`, choose an unused port from 1024 through
65535 and supply a readiness path without a query string.

```sh
vamp deploy --dry-run --project garden --package weather --mode server \
  --port 8080 --ready /station/healthy --storage stateless --json

vamp cloud verify --project garden --package weather --mode server \
  --port 8080 --ready /station/healthy --storage stateless --json
```

Add `--assets public` to include a prepared client directory. The plan shows
the start command and its environment. A server must honor `BIND=127.0.0.1`
and `PORT`, respond to the specified GET with HTTP 200, and exit successfully
within five seconds of SIGTERM. During verification Vamp copies any requested
assets to the temporary working directory and sets `ASSET_ROOT` to their
relative path. A readiness check alone cannot verify browser behavior.

**Only verify code you trust.** Server verification builds a frozen release
for the local Linux host and runs it with your user permissions. The process
has a temporary working directory and a minimal environment. It has no
filesystem or network sandbox. The verifier checks that the executable and
staged assets are unchanged and removes the temporary copy on exit. The
compiler can still populate its own caches. Cross-target planning supports
`--target linux-x64` and `--target linux-arm64`.

`--storage stateless` is your declaration. The planner also checks runtime
dependency chains for known local database packages, including SQLite and
Hemocortex. It refuses `--storage persistent` and detected local storage.
It cannot infer how arbitrary code writes files. Use a host with durable
storage or a separate database service if the app needs persistence.

## Read the result

`vamp cloud deploy --dry-run` is another spelling of `vamp deploy --dry-run`.
The project slug and environment identify an intended destination only.
Planning accepts `preview`, `staging` and `production`. Verification runs
only for `preview`. Neither command uploads source or contacts Cloud.

With `--json` inspect `data.deployment` for the lock digest, build and output.
`workload` contains the selected member, framework and runtime requirements.
A successful local check sets `workload.verified` and reports a revision
digest over Blood source and the lockfile. The binary and asset digests are
separate. `built` is false for a checked static export. `cloud_contacted`,
`remote_verified` and `deployed` remain false.

## Follow a local Cloud check

[Sign in to a disposable loopback editor](../README.md#connect-a-local-cloud-editor).
Use its **numeric hosting project ID** and the same package on each command.

```sh
vamp cloud link --project 3 --package weather
vamp deploy --rehearse --edition 1 --package weather
```

Read the project, lock and artifact digests. To queue the editor's fixed
fixture, repeat the rehearsal with `--apply CODE` from that review. Follow
the returned check ID from another CLI process, for example check 7.

```sh
vamp cloud status --package weather --release 7 --wait --timeout 120 --json
vamp logs --package weather --limit 3
vamp logs --package weather --release 7 --tail --timeout 60
```

The CLI keeps the link in that member's `tmp/vamp/cloud-link.json`. It
checks the owner, editor origin, package and workspace lock on reuse.
`--release` selects exactly one of the last 12 checks. A missing check
returns `VAMP_CLOUD_RELEASE`. The editor's current selection and pending
check remain visible separately. Logs describe release checks. The editor
checks only its prepared editions. It never receives the local build from
`cloud verify`. Hosted transfers, traffic changes, promotion and domain
operations are unavailable.

### Wait for a result

Use `--wait` with an explicit release ID for a CI check. A plain status
lookup reports what happened and succeeds even if the selected check
failed. A wait exits 0 for a verified check. It exits 1 with
`VAMP_CLOUD_CHECK` for a failed, cancelled, superseded or parked check.
An unfinished check returns `VAMP_CLOUD_TIMEOUT` when the deadline passes.
The previous selection stays visible in `data.cloud.selected`. No check
is submitted, retried or cancelled by waiting.

`vamp logs` and `vamp cloud logs` accept the same options. Use `--limit`
from 1 through 12 to bound the displayed history. With `--tail`, Vamp polls
the editor once per second and prints changes to stderr. For one release
it stops at the same outcomes as `--wait`. Without a release ID it follows
the project until the observation window ends. Both commands default to
300 seconds and accept `--timeout` from 1 through 3600 seconds.

For automation, `--json` suppresses progress and returns one final
response. Inspect `data.cloud_follow` for the outcome, poll and reconnect
counts and the last observed changes, oldest first. These are snapshots
of check history. The service does not expose application or build log
streams. Changes between polls can be missed.

If the editor goes offline, Vamp retries the read within the original
deadline. Reopen it on the same port. The CLI checks the session, project
binding and package lock on every poll. A different session or changed
target stops the command. You can also exit and start a fresh wait for
the same ID. Run `vamp logout` to revoke the local session.

### Recover an earlier edition

Review the selected release and history first. Choose a previously verified
release, then review the proposed rollback before approving it.

```sh
vamp logs --package weather
vamp rollback --package weather --rehearse --release 4
```

Repeat the second command with `--apply CODE` from that review. Follow
the **new** check ID. The editor rechecks the approval against the current
selection. Rehearsal leaves public traffic and database state unchanged.
Use the separate database recovery workflow for data changes.
