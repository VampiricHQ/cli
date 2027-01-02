# Plan and verify a Blood app locally

Development builds can plan a deployment and check local artifacts without a
Cloud account. Choose a workspace member by its **package name**. All paths
are relative to the workspace root. Use the project's pinned Blood compiler
and restore its locked dependencies first. Run `vamp workspace` to see the
members. Generated Vampiric Web apps keep their [existing deployment
plan](../README.md#preview-a-deployment) without `--package` or `--mode`.

The [Cloud roadmap](../ROADMAP.md#in-development--vampiric-cloud) separates
Static site hosting for exports from Server hosting for running apps.
Either can use Embedded DB for read-only snapshots published from Hemocortex
Studio or Server backend for policy-controlled writes. Vampiric Storage will
hold web assets independently or link to either service family. Cloud will
manage all five services on DigitalOcean. Developers won’t need a server or
infrastructure account. Local verification leaves these resources unchanged.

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

Canvas is the visual builder in Voxel Sites, a Voxel North product.
The commands below retain the original `cloud canvas` spelling and inventory
format. Check `vamp commands --json` for support in your build.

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
The Voxel Sites editor verifies CMS permissions, revision freshness and approval.

The total budget includes HTML and assets. The maximum is 200 MiB across
25,000 files and 2,048 directories. Inspected text files are limited to
16 MiB each. Use plain files with a nonempty root `index.html`. Keep script
bundles, symlinks and hidden files out of this profile. A failed review
exits 1. Invalid command options exit 2. Neither command uploads the site.

## Publish a Canvas revision locally

Use a development build of Vamp and a **trusted loopback Voxel Sites editor**
with site MCP support. [Voxel Sites](https://voxelsites.com/) owns Canvas,
Site and Site + CMS. The `vamp cloud canvas` command names are retained
for existing scripts and compatible local editors. Applying a review
changes the site's local release; it doesn't upload a directory, write a
CMS draft or switch a public domain.

1. In the editor, open the site's **Settings → MCP agents**. Create an
   **Edit and publish** grant for that site. Supply the key privately as
   `VAMP_CANVAS_KEY` in the command environment. Keep it out of arguments,
   project files and logs. The hosting login and a linked CMS key cannot
   authorize a site release.
2. Check the site ID and editor port. Review the current design and its
   public content in Canvas. Ask the same editor for the candidate.

   ```sh
   vamp cloud canvas review --origin http://127.0.0.1:4181 --project 1 --json
   ```

3. Inspect `data.canvas_release`. Check `origin`, `project`, design
   `revision`, snapshot `digest` and destination `generation`. The editor builds
   the snapshot from the design and the CMS content visible for release.
   Its digest differs from the offline file inventory. The review records
   an audit entry and leaves the destination unchanged.
4. Save `data.canvas_release.approval` from that review as `APPROVAL`. Only
   after approving the candidate, run the following with the same site key.

   ```sh
   vamp cloud canvas publish --origin http://127.0.0.1:4181 --project 1 --apply "$APPROVAL" --json
   ```

On success, `published` is true and `release` identifies the confirmed
local snapshot. Check it under **Releases**. The reported `generation`
is the one reviewed before publication. Revoke the grant when finished.

### Handle a changed candidate or a lost response

Vamp checks the candidate again. The editor checks the grant, revision,
rendered content and destination during publication. A change to a
published article can invalidate the approval even when the design
revision stays the same. Review the new content before approving it.

| Diagnostic | What to do |
| --- | --- |
| `VAMP_CANVAS_DENIED` | Check the site ID, publisher permission and whether the key was revoked. |
| `VAMP_CANVAS_STALE` | Review again after a change to the site, publisher, snapshot or destination. |
| `VAMP_CANVAS_UNCONFIRMED` | Check Releases first. A missing acknowledgement can follow a successful publication. Retry the exact command with the original approval only if needed. |

Vamp never automatically repeats a write. On an explicit retry it sends
the original generation. The editor can confirm an identical active release
without switching twice. A different release requires fresh approval.

### Repeat the editor test

Start a fresh disposable Voxel Sites editor on numeric loopback with the sample site, its
linked CMS and no owner account. The test creates a fictional owner
and site grants, edits content and publishes two **local** releases.
Use a new journal for every run. Never point this test at a real project.

From the paired CLI test workspace, create a temporary directory on
the build filesystem and substitute the editor's actual port.

```sh
mkdir -p tmp/canvas-test
VAMP_CLI="$PWD/tmp/bin/vamp" TMPDIR="$PWD/tmp/canvas-test" \
  VAMP_TEST_CANVAS_ORIGIN=http://127.0.0.1:4181 \
  blood test --frozen --engine native test/canvas_release_smoke_tests.blood
```

Require one execution with no skips. Stop the editor and discard the
test journal and its sidecar directory together.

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

## Review services and quote offline

Use `vamp cloud review` to review Cloud's five managed services independently
before linking a remote project or signing in. It needs no Cloud login, no
provider account and no local app checkout; it never contacts Cloud and never
deploys, bills or verifies a remote target.

Select services with repeatable `--service PLAN`:

| Family | Plans | Write model |
| --- | --- | --- |
| Hosting (choose at most one) | `static`, `starter`, `production`, `performance` | `static` serves a verified build with no resident app process; server tiers run HTTP, SSR or API processes. |
| Database (choose at most one) | `embedded`, `backend` | `embedded` (Embedded DB) accepts writes only from Studio and serves published read-only revisions to apps. Client writes are refused. `backend` (Server backend) lets authorized app clients read and write under policy. |
| Storage (standalone or linked) | `storage` | Vampiric Storage works on its own for an external site or links to a hosting service. Internal build artifacts and database backups are not billed again as Storage. |

Each service can be reviewed on its own (`--service storage`,
`--service embedded`, `--service starter`) or combined across families
(`static` + `embedded`, `starter` + `backend` + `storage`, and so on). Choosing
two hosting plans or two database plans for the same review is refused with
`VAMP_CLOUD_SERVICE_CHOICE`.

Links (`--link KIND`, each at most once, scoped by `--environment
preview|staging|production`):

- `storage-pin` pins approved Storage asset versions into a selected hosting
  build with no runtime bearer. Works for static and server hosting.
- `storage-read` and `storage-write` grant a server app private read or scoped
  upload access to Storage. They require server hosting; static browser
  bundles cannot hold private bearer keys (`VAMP_CLOUD_STORAGE_LINK`).
- `db-read` links a selected hosting service to read a selected database
  (`published-read` revisions for Embedded DB; policy reads for Server backend).
- `db-write` links authorized app writes to Server backend under policy. It is
  refused for Embedded DB (`VAMP_CLOUD_EMBEDDED_WRITE`) because Embedded DB
  accepts writes only from Studio.

Every link row explains revocation. Revoking a Storage link stops future
requests and releases reserved capacity; stored files and accepted upload
receipts stay in the owner's library, and restoring a trashed file or rolling
back a release never reactivates the link. The report also separates
**release rollback** (switching the app back to a retained healthy release
build; database rows, schema and stored assets stay unchanged) from **data
recovery** (restoring database checkpoints or Storage object versions through
Cloud's separate reviewed recovery workflow).

### Read the reviewed quote

`data.cloud_services` contains `services` and `quote`. Prices and cost formulas
follow Cloud's published proposed catalog (`docs/business.md` and
`tools/hosting_costs/plans.blood` in Vampiric Cloud): proposed monthly USD at
the proposed primary placement **TOR1** (Toronto), with billing disabled.

- `quote.price_cents` is the customer price (**You pay**): the sum of selected
  list prices. List prices are never silently recalculated.
- `quote.digital_ocean_cents` is the DigitalOcean cost allocation: each plan's
  direct VM/volume cost plus its share of the common pool ($12 control/router +
  $5 Spaces + optional `--pool-extra-cents`, default 10 paid service units via
  `--pool-units N`). Pool rounding difference is disclosed separately in
  `pool_rounding_cents`.
- `quote.stripe_cents` is the estimated Stripe fee (card, Billing and Tax Basic)
  charged **once on the combined monthly invoice** at an illustrative CA$1.36
  per US$1. Per-service rows also show `standalone_stripe_cents` and
  `standalone_platform_cents` for a standalone subscription comparison.
- `quote.platform_cents` is **Cloud markup · Vampiric Platform & Operations**
  (`price - DigitalOcean - Stripe`). It funds support, security, recovery,
  development and overhead before any net profit. At low pool occupancy it can
  be negative; the shortfall is reported rather than clamped.

```text
You pay = DigitalOcean + estimated Stripe fees + Vampiric Platform & Operations
```

Cloud manages all servers, providers and infrastructure. Vamp never prompts
for a DigitalOcean account, token or server login, and rejects credential
arguments such as `--token` or `--do-token` without echoing their values.
Service and link behavior and catalog figures were cross-checked against a
pinned Cloud pilot server build (`20393348`) and its `hosting_costs`,
`storage_link`, `storage_write`, `app_router` and access policy suites. Live
hosted acceptance, public DNS and externally reachable production TLS remain
tracked separately below.

```sh
vamp cloud review --project assets --service storage --json
vamp cloud review --project garden --service static --service embedded --link db-read
vamp cloud review --project shop --service starter --service backend --service storage \
  --link storage-write --link db-write --pool-units 10 --json
```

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
of check history. Newer listeners also include bounded build and runtime
events. Changes beyond the returned window can be missed.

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

Compare the current selection with the target check before approving.
With `--json`, `data.cloud_review` gives the operation, target, selected check
and lock digest. A selected ID of zero means no check is selected. The target
is a check ID for rollback or retry and an edition number for verification.
If the selection differs from the one you expect, stop and inspect the history.

Repeat the second command with `--apply CODE` from that review. Follow
the **new** check ID. The editor rechecks the approval against the current
selection. Rehearsal leaves public traffic and database state unchanged.
Use the separate database recovery workflow for data changes.

## Review source provenance

After an operator registers a snapshot for your managed preview, use
`vamp cloud source status` to get its revision. Use
`vamp cloud source review --revision ID` to inspect repository and installation
IDs, the branch, the commit, the workspace lock and the archive digest.
Repeat in the same session with `vamp cloud source apply --revision ID
--approval CODE` using the review's approval. Add `--package NAME` when
linking a workspace member. `--json` reports the result in `data.cloud_source`.
The approval records the permitted source. Builds and releases still use
the pinned fixture workflow below.

## Operate a managed project

This development workflow requires an operator-provided Cloud installation
and a disposable project. The pilot supports two prebuilt stateless Field
Journal editions. It cannot build arbitrary repositories or provision a
public service. The account hostname below is reserved for this integration.
Use it only after your operator confirms the installation is available.

Open **Account → Connect Vamp CLI**. Set `VAMP_CLOUD_CODE` privately for one
invocation. Codes last five minutes and sessions last one hour. Account
revocation, expiry and logout stop further requests.

```sh
vamp login --origin https://app.vampiric.cloud
unset VAMP_CLOUD_CODE
vamp whoami --json
vamp cloud link --project 3
vamp cloud status --json
vamp deploy --edition 1 --json
```

The example uses single-package checkouts. In a workspace add
`--package field_journal` to each project command. Match the owner, project,
environment, current selection, lockfile, binary and client checksums in the
review. Use the returned `data.cloud.approval` only for that exact command.
Keep the review private. The package lock binds the local workspace to the
registered project. The worker independently checks the pinned release.

```sh
vamp deploy --edition 1 --apply "$APPROVAL" --json
vamp cloud status --release 7 --wait --timeout 120 --json
vamp logs --release 7 --stream build --limit 5
vamp logs --release 7 --stream runtime --tail --timeout 60
vamp restart --release 7
vamp rollback --release 4
```

Replace sample IDs with the returned check IDs. Exiting after submission
leaves the worker running. Reconnect with `status` using the exact ID. A
managed wait requires readiness. Inspect `data.cloud.selected`,
`process.serving`, `process.generation` and `process.ready` separately.
A failed candidate can leave the previous process serving. A restart
replaces the process for one release and may interrupt traffic. Use
`vamp deploy --retry ID` for failed verification or
`vamp restart --release ID --retry` for failed process startup. Each needs
its own review. Use `--apply CODE --wait` after that review.

Events describe checks and process transitions. Cloud keeps up to 256
events per stream and returns at most 12 per page. Use `--before EVENT_ID`
for older entries. Raw application output, runner diagnostics and
credentials stay out of the feed. App rollback requires a retained,
previously healthy release and leaves the database unchanged.

### Promote and retire

Have the operator prepare three separate projects with the same pinned
inputs. Use separate checkouts or review each `cloud link --replace`.
Only an unused destination can join the pipeline. The first promotion
fixes its upstream project and environment. These commands request reviews.

```sh
vamp cloud promote --release 7 --to-project 4 --environment staging
vamp cloud link --project 4 --replace
vamp cloud status --release 8 --wait
vamp cloud promote --release 8 --to-project 5 --environment production
```

After each promotion review, repeat that command with `--apply CODE`
before linking the destination. For production, also include
`--confirm-production`. Follow `data.cloud.destination_release` in the
destination. Promotion uses the retained binary and client without a rebuild.
Each project has its own process, private route and rollback history.

From a linked production checkout, review `vamp cloud domains add --domain
app.example.com`. Applying the review with production confirmation issues a
time-limited TXT challenge. The operator manages DNS, routing and certificates
separately. Use `cloud domains status` and `cloud domains verify` with the
same `--domain`. Verification requires fresh evidence of ownership and a
trusted HTTPS response matching the serving release.

Back in the preview checkout, review `vamp cloud stop --release 7` and apply
with `--wait`. Review `vamp cloud destroy --project 3` and apply only after
checking the project ID. Cloud requires confirmed instance removal. It
archives the project, revokes its grants and clears its runtime data. The
CLI removes that checkout's link. Promoted projects, release audit records
and the operator's shared pinned builds remain. End with `vamp logout`.
