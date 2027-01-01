# Verify a Hemocortex client

Use `vamp db client verify` from an app root to check a registration and the schema exposed to that app. Use `vamp db schema migrate` from a trusted operator environment to review permanent schema additions. Both commands require a development build of Vamp and a compatible backend.

## Verify a registration

In Studio, register the exact **API clients** origin, including scheme and port. Use the project and client IDs shown under **Connect an app**. For example, if the app runs on port 3000 and the backend on port 4181, run

```sh
vamp db client verify --origin http://127.0.0.1:4181 --project 2 \
  --client 1 --app-origin http://localhost:3000 --json
```

To check settings already loaded by the app, pass `--from-env` in place of all four flags. The command reads `HEMOCORTEX_URL` ending in `/api/v1/2` for project 2, `HEMOCORTEX_CLIENT_ID` and `HEMOCORTEX_APP_ORIGIN`. Supply HTTPS origins or loopback HTTP. For a private certificate authority, pass `--ca PATH` with an HTTPS backend. A different port or a change from `localhost` to `127.0.0.1` needs a different registration.

Vamp checks both the connection and the app schema with the public client ID and origin. It sends no app session, dashboard cookie or schema key. Read `data.verification` after a successful JSON command. It includes the public registration, a SHA-256 fingerprint of the ordered app schema, counts and the definition check result. A successful registration alone does not test access to private records.

## Check generated types

Choose the command matching the app. For an initial JavaScript, Next.js or Rails setup, use `vamp db connect --from-env --setup javascript --dry-run` with the appropriate setup name, review the paths and repeat without `--dry-run`.

| App | Command | Default file checked |
| --- | --- | --- |
| Blood | `vamp db client verify --from-env --sdk blood --check rows.blood` | Pass a path explicitly |
| JavaScript using `@vampiric/hemocortex` | `vamp db client verify --from-env --sdk javascript` | `hemocortex-schema.d.ts` |
| Next.js App Router | `vamp db client verify --from-env --sdk nextjs` | `lib/hemocortex-schema.d.ts` or `src/lib/hemocortex-schema.d.ts` |
| Rails using `hemocortex-rails` | `vamp db client verify --from-env --sdk rails` | `app/models/hemocortex_schema.rb` |

A different location accepts `--check PATH`. To generate definitions, use `--output PATH` with a new relative filename in an existing directory. Vamp creates an owner-only file. It leaves existing files alone. A difference returns `VAMP_TYPES_DRIFT`. Save a separate candidate and review the diff before replacing the app's definitions. Generated source compares exactly except for one final newline.

Blood is the default SDK. Without a file option, it verifies the registration and reports the schema fingerprint. In a Blood library named `hemocortex_types`, run

```sh
vamp db client verify --from-env --output rows.blood
vamp db client verify --from-env --check rows.blood
vamp check
```

Each visible table gets a JSON row type such as `Row_notes`. Exposed columns become optional fields such as `Fields_notes.field_done`. The prefix keeps Blood keywords usable as column names. For an ordered schema v1 snapshot instead, use `--output schema.json` and later `--check schema.json`. Snapshot checks ignore whitespace and JSON object key order. The app projection excludes closed tables and hidden fields.

## Exercise private notes

```sh
vamp db client verify --sandbox --json
```

This command starts its own loopback `hc_studio` with a fresh temporary database and automatic approval for fictional test users. Install the matching development companion beside Vamp or set `VAMP_HC_STUDIO` to its absolute path. The companion must support `--sandbox-ready`. The command accepts no existing backend or app settings. It confirms the sandbox marker, reads public posts, creates a private note and checks that the owner can read it. A guest and a second user must receive 404, and the second user's list must be empty. Both users sign out and lose access. Only the results appear in the report.

The [client integration tests](../dev/framework/test/client_verification_smoke_tests.blood) repeat the registration, drift, private data and logout checks against standalone Studio and a disposable **local Cloud editor** with owner-approved users. The generated Blood package decodes the real note. This exercise does not verify a hosted production account. See the [Hemocortex client guide](https://github.com/VampiricHQ/hemocortex/blob/main/docs/app-clients.md) for the separate npm and Rails SDK examples.

## Review an additive migration

Start with a trusted, full schema v1 export in `hemocortex.json`. Set `HEMOCORTEX_URL` to the destination backend's project endpoint or supply `--origin URL --project ID`. An app release ID does not identify a database. Keep schema keys out of source control, arguments, app variables and logs. Supply these values through the operator's secret manager.

| Destination | `VAMP_SCHEMA_KEY` | `VAMP_SCHEMA_READ_KEY` |
| --- | --- | --- |
| Standalone Studio | Temporary local schema key | Omit to reuse that key |
| Cloud editor | Project schema deployment key | Separate schema reader for the same project |

The reader override is specific to `migrate`. A standalone [schema pull](../README.md#pull-a-schema-and-check-for-drift) still uses `VAMP_SCHEMA_KEY` for the reader. Keep the operator environment and backend URL under your control. Both grants are sent to that backend in separate requests.

[Capture and drill a backup](../README.md#manage-offline-hemocortex-backups) before approving changes. For offline Studio backups, stop Studio and close the database first. Restart it and obtain fresh credentials before reviewing the live schema.

```sh
vamp db schema check --file hemocortex.json
vamp db schema migrate --from-env --output additions.json --json
```

Read `data.migration_review` privately. Definitions can include hidden names. The command compares against the live destination, stages only missing tables and columns, asks the service to review them and rechecks the destination. Incompatible types and capacity conflicts stop the review. Existing extra definitions and their order stay in place. A plain preview without `--output` returns `current` when there is nothing to add.

After reviewing the destination, permanent additions and backup, copy the exact `approval` digest into a separate command. Keep the same source file, destination and grants.

```sh
vamp db schema migrate --from-env --apply DIGEST --receipt applied.json --json
vamp db schema migrate --from-env --json
```

Apply repeats the live review and checks the source bytes, project, previous schema and server approval. It regenerates the plan from the source. Editing the exported `additions.json` has no effect on apply. An expired or changed review needs a fresh preview. A successful apply pulls the result again. The optional receipt records definitions, before and after hashes and the confirmed state. Choose a new path for every receipt.

After a lost response, pull the destination and compare it with the intended schema before deciding whether to retry. A code rollback leaves schema changes in place. Restore into a **new directory**, verify the original schema and test the affected records in isolation. The [migration and recovery tests](../dev/framework/test/schema_migrate_smoke_tests.blood) exercise this sequence with a private note and leave the migrated database intact.

Schema v1 covers table bodies and optional columns of type text, integer or boolean. It carries no rows, keys or indexes. Migrations here perform no deletes, renames, type conversions or access changes. Review API access separately in Studio before exposing new definitions.

## Run the disposable checks

In the [paired source workspace](../README.md#build-from-source), set `VAMP_CLI`, `VAMP_TEST_SCHEMA_STUDIO` and `VAMP_TEST_HC_MAINTAIN` to the absolute paths of the development executables. For the Cloud case, point `VAMP_TEST_CLIENT_CLOUD_ORIGIN` at a freshly prepared loopback editor with an unclaimed test account. The test creates its first owner, app registration, notes and grants. Discard that database after the run. Unconfigured integrations skip.

```sh
blood test --engine native --frozen vamp/db_verify_tests.blood vamp/schema_migrate_tests.blood
blood test --engine native --frozen test/client_verification_smoke_tests.blood test/schema_migrate_smoke_tests.blood
```
