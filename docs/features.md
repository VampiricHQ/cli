# Generate one Web feature

Use a development build of Vamp in a full-stack Web app. To give every
new discussion area the same files, save this recipe as
`config/features/notify.json` in the app.

```json
{"version":1,"generators":["scaffold","policy","job","mailer"]}
```

Preview the batch and review the generated additions. Shared registries
show only the new fragments. JSON puts the file list in `data.changes`
and the preview text in `data.diff`.

```sh
vamp generate feature notify Comment body:str --dry-run
vamp generate feature notify Comment body:str
vamp test test/comments_tests.blood
vamp test
vamp db status
```

The scaffold supplies data, actions, routes, form, migration, fixtures and
tests. The other steps add a reader policy, a `NotifyComment` job and a
`CommentNotice` mailer. The first job or mailer in an app needs a queue.
Vamp adds its migration immediately before the resource migration, or
checks the app's existing queue and leaves ownership with its installer.

**Connect the app's behavior before migrating.** Choose the reader policy
and recipient, check authorization, enqueue from the transaction that
accepts the comment and provide a stable delivery key. Test the denial
and retry paths. Generated handlers are starting points. Applying this
recipe alone sends no messages and grants no access.

## Recipe rules

- Start with `scaffold` for a full editor or `resource` for data and actions
  without routes. Add any of `policy`, `helper`, `job` and `mailer` once each.
- Use lowercase letters and underscores for the recipe name, up to 64
  bytes. The JSON is limited to 4 KiB. It accepts no source paths, shell
  commands, plugin calls or nested recipes.
- Supply scalar fields as in `generate resource`. Use `--plural people`
  for an irregular plural. Version 1 uses the generated single ID.
- Recipes with a job or mailer reserve `vamp_jobs` and `vamp_job_effects`
  for the queue. Choose a different table with `--plural NAME`.
- The planner validates the whole batch before publishing. A conflict
  leaves the app alone. A matching rerun reports unchanged paths.

## Extend an existing feature

The feature receipt records the table name and fields. A later generator
can use them for a field migration, a related resource or a JSON controller.
For example, preview these changes one at a time.

```sh
vamp generate field Comment rank:i64=0 --dry-run
vamp generate resource Reaction comment:references --dry-run
vamp generate controller Comment --output json --dry-run
```

The public JSON projection restricts text fields to `title` and `body`.
Only a recipe starting with `scaffold` supplies the editor and reader
endpoints for these two extensions.

```sh
vamp generate behavior CommentHint --resource Comment --dry-run
vamp generate stream Comment --dry-run
```

If you apply them, run `vamp destroy behavior CommentHint` and
`vamp destroy stream Comment` before removing their scaffold.

## Undo and applied migrations

```sh
vamp destroy feature Comment --dry-run --json
vamp db status
vamp destroy feature Comment
```

The preview shows the inverse and a possible forward migration name.
Only the actual undo checks the development database. Vamp verifies
`.vamp/generators/feature-comment.json`, regenerates the expected outputs,
checks the remaining app and requires all owned migrations to be the newest
pending entries. Edits beside registered fragments survive. Editing a
whole generated file, adding a dependent generator or changing a registered
fragment can block undo. Review those changes before retrying.

You can revise or remove the recipe for future models. Undo uses the
original list of generators saved in the receipt. A rerun of
`generate feature` still compares the current recipe with the original
and refuses to replace an existing feature if the steps have changed.

For an applied table, stop new writes, preserve any records you need and add
a reviewed forward migration. Keep the original migration in the registry.
The suggested filename uses the next number after the latest registered
migration, even if other migrations followed this feature. Vamp never
executes the suggested retirement or drops a table on undo.

## Run the Nightwire exercise

From a staged CLI development workspace with Blood 0.0.30 and the local
Nightwire repository available, point the test at a built CLI and a trusted
source checkout.

```sh
export VAMP_CLI="$PWD/tmp/bin/vamp"
export VAMP_TEST_NIGHTWIRE_SOURCE=/path/to/nightwire
blood test --frozen --engine native test/feature_smoke_tests.blood test/nightwire_notification_smoke_tests.blood
```

The [fresh app test](../dev/framework/test/feature_smoke_tests.blood)
checks the generated code, undo and migration refusal. The
[Nightwire test](../dev/framework/test/nightwire_notification_smoke_tests.blood)
uses a disposable local clone. It extends Nightwire's hand-written
migration list, uses its real story form and worker with SQLite, and maps
the demo story's author to `alex@example.invalid`. The tested source is
[Nightwire at a0ff3e1](https://github.com/VampiricHQ/nightwire/tree/a0ff3e13740e51710cd959b0224790f66c0a17df).
The worker simulates a lost acknowledgement by parking the job after
the recording provider accepts the message. On retry, the next worker
checks the same delivery key. The exercise runs one worker at a time
and uses a private [offline inbox](offline-mail.md).
No SMTP account or changes to the original app are required.
