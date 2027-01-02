# Offline account mail

Run these commands inside a generated server or API application with the
offline mail hooks in `config/mail.blood`.

```sh
vamp mail test signup
vamp mail test reset --json
vamp mail inbox --json
```

`vamp mail test` asks the app to render one message to `alex@example.invalid`.
The links also use the reserved `.invalid` domain. No account is created,
no password is changed and no recovery ticket is issued. Test dispatch
does not enable the application's authentication provider or contact a
mail server. The existing `vamp mail preview Digest weekly` renders its
preview without recording a delivery.

## App hooks and compatibility

The generated `signup_notice` and `reset_notice` functions accept a Web
`MailTarget` and call the app's `AppMail` service. A provider can call these
hooks after accepting the associated event. The `OfflineMail` adapter only
handles fictional addresses. It delegates consent, visibility, recipient
matching and envelope validation to Web's recording provider. Its dispatch
path has only the standard I/O capability. To change the subject or bodies,
edit the hook and run `vamp test test/mail_tests.blood`.

For an older server or API app, compare `config/mail.blood` with a fresh
app from this CLI. Merge the `// vamp:offline-mail 1` section, the
`// vamp:local-mail 1` section and the `mail test` branch of `dispatch_mail`.
Merge the `MailSpool` capabilities and post-commit `MailSpool.flush()` in
`work_once` from `config/jobs.blood` and the `MailSpool` capabilities in
`perform_batch` and `run_workflow_batch` from `config/workflows.blood`. Preserve your app namespace,
existing mailer registrations and preview branch. Copy `test/mail_tests.blood`
with your app's namespace. Run the tests above. This change requires no
database migration.

## One local inbox for the running app and its workers

`vamp mail inbox` reads two private project-local sources and merges them
newest first, up to 20 messages:

1. `tmp/vamp-mail/inbox.json` — written atomically by `vamp mail test`.
2. `tmp/vamp-mail/spool/` — written directly by non-release app code and
   background workers.

The spool writer `local_mail_write` in `config/mail.blood` needs only
`std.sys.Fs` and `std.sys.Env`. It has no `std.sys.Net`
capability and never constructs an HTTP or mail client, so **it cannot send
external mail**. It accepts only sender and recipient addresses under the
reserved `.invalid` domain and envelopes that pass `vamp_web.validate_mail`.
Set `VAMP_LOCAL_MAIL=0` to disable spool writes; reading previously saved
messages with `vamp mail inbox` still works.

Concurrency and idempotency are built into the spool:

- Each process serializes writers with a separate lock file
  (`spool/.lock`) and replaces spool files atomically by writing a private
  `.part` file and renaming it. Readers never lock and only open regular
  `.json` files without following symlinks.
- A delivery file is named `<sha256(kind, key)>.json`. Repeating the same
  delivery key with identical content is a no-op; repeating it with
  different content is refused and never overwrites the original file.
- Writers prune the spool to at most 256 files. The CLI also rejects
  malformed, non-canonical, oversized, non-`.invalid`, world/group-readable
  or aliased `.json` records before returning anything, and ignores
  unrelated non-hash filenames and in-progress `.part` files.

Generated mailers (`vamp generate mailer NAME`) stage their accepted
`RecordingMail` letters in the in-memory `MailSpool` service inside the job
transaction. `work_once` flushes them to `tmp/vamp-mail/spool/` **only after**
`run_job_handler` commits and `finish_job` succeeds. Rolled-back, retried,
suppressed or already-recorded jobs stage nothing in the inbox. The spool
key includes the job ID, so replaying the same job after a lost
acknowledgement produces at most one inbox file.

To capture account-hook mail from your own local HTTP handlers, provide
`LocalInboxMail` for `AppMail` (with `std.sys.SystemFs` and
`std.sys.SystemEnv`) and call `signup_notice` or your own validated
`vamp_web.mail_envelope` through `AppMail.deliver`. Keys starting with
`signup` or `reset` are stored with those kinds; other keys use
`app.account`.

### Privacy in terminal and logs

`vamp mail inbox` (without `--json`) prints only the message count and event
kinds such as `signup`, `reset` and `app.digest`. It never prints subjects,
addresses, bodies or private links. Use `--json` deliberately when you want
to read a message body or copy a local activation/reset link. Keep JSON
inbox output out of CI logs and shared transcripts.

## Rehearse browser sign-up and reset

`vamp mail rehearse` proves the whole flow without touching the current
project or sending email. It can be run from an empty directory. Pass
`--local WEB` to use a specific `framework/web` package directory (with its
adjacent `server` directory); otherwise Vamp uses the matching distribution
or source workspace's `web` directory via `VAMP_WEB` or its install layout.

```sh
vamp mail rehearse --json
# Development build from a staged framework workspace:
vamp mail rehearse --local /path/to/framework/web --json
```

Requirements: Chromium and ChromeDriver on `PATH`, and the pinned Blood
compiler used by `vamp build` (`VAMP_BLOOD`). The command:

1. Creates a fresh disposable SQLite server app in a private temporary
   directory and stages a local-only account provider and browser forms
   under `/mail-auth` only in that copy.
2. Runs real migrations and starts a loopback HTTP server (`serve`) on an
   ephemeral `127.0.0.1` port and a separate continuous worker
   (`jobs work <db> mail 0`) on the `mail` queue. Both child processes
   receive a minimal allowlist environment (`PATH`, a private scratch `HOME`,
   a private scratch `TMPDIR` and `VAMP_LOCAL_MAIL=1`) with no cloud codes,
   SMTP credentials, proxy variables or user settings.
3. Drives **Chromium with JavaScript disabled** through WebDriver:
   - Submits the browser sign-up form with a `.invalid` address and a local
     password. The **running server process** records the sign-up letter in
     the shared spool through `AppMail` / `LocalInboxMail`.
   - Opens the private activation link read from `vamp`'s inbox and submits
     the confirmation form in Chromium.
   - Signs in with the password in Chromium and sees the protected account page.
   - Submits the password-recovery form in Chromium. The server only enqueues
     a `mail` job. The **separate worker process** generates the one-time
     recovery code in SQLite (`randomblob`), derives its digest and letter
     through Web's `session_digest` and `recovery_notice`, writes the digest
     into `vamp_recoveries` inside the job transaction and stages the accepted
     letter in `MailSpool`, which
     `work_once` flushes into the same spool only after commit and
     `finish_job` succeed. The newest-first inbox places the worker's later
     reset message before the server's sign-up message.
   - Submits the recovery code and a new password through the browser form.
     Web's `redeem_account` consumes the code once, advances the account
     revision and revokes every device.
4. Verifies independently that:
   - A direct HTTP request carrying the **pre-reset session cookie** now
     returns 403 (server-side session revocation).
   - Replaying the same recovery code through the browser fails.
   - Signing in with the old password fails and signing in with the new
     password succeeds in the browser.
   - Server stdout/stderr, worker stdout/stderr and browser console logs
     contain none of the private activation link, ticket, recovery code,
     session handle, passwords, addresses or message bodies. Both processes
     exit 0 on SIGTERM.
5. Deletes the disposable app, database, spool and browser profile on exit.

With `--json`, `data.mail_rehearsal` reports `messages`, `server_messages`,
`worker_messages` and the verified boolean checks (`browser_signup`,
`browser_activation`, `browser_reset`, `relogin_new_password`,
`old_session_revoked`, `replay_refused`, `old_password_refused`,
`cli_inbox_process` (a separate `vamp mail inbox --json` process also reads
both producers' messages), `logs_clean`, and `external_mail_sent: false`). The rehearsal's own JSON
response omits `data.inbox`, so it never prints the links and codes it tested.
Failure diagnostics name only the fixed stage that failed or Vamp's redacted
compiler diagnostic and never echo raw compiler logs, addresses, form values,
tokens or letter bodies.

The local account provider is **only for offline development rehearsals**:
it stores salted, iterated SHA-256 password and ticket digests in a private
local directory file inside the disposable app (`0700` directories, `0600`
file) and account, session and recovery state in disposable SQLite, using
reserved `.invalid` addresses. It is not a production identity provider and
never touches a real application's account tables.

## Other local records

`vamp mail inbox --json` returns letters in `data.inbox.messages`, newest
first. Each entry has `version`, `kind` and `letter`. Reading an inbox never
builds the app. Legacy `vamp mail test` entries still require the fictional
recipient `alex@example.invalid`; live spool entries from local development
may use any `.invalid` recipient. The legacy inbox writer serializes writers
with `tmp/vamp-mail/lock` and atomically replaces `inbox.json`.

Remove `tmp/vamp-mail` to clear local inbox data. Avoid actual personal data
and credentials when customizing mail templates; the offline writer
intentionally refuses non-`.invalid` recipients.

## Maintainer checks

Use the CLI development workspace and the pinned Blood and Web versions from
[Build from source](../README.md#build-from-source). From its `framework`
directory, after building the CLI, run

```sh
export VAMP_CLI="$PWD/tmp/bin/vamp"
blood test --frozen --engine native vamp/mail_tests.blood vamp/mail_inbox_tests.blood
blood test --frozen --engine native test/mail_inbox_smoke_tests.blood
```

The executable inbox check creates an independent app, edits the app's
sign-up subject, runs the generated provider tests, then checks both
messages in a new CLI process. It also verifies that invalid input leaves
the inbox unchanged.

To run the browser and worker rehearsal from the staged `framework`
directory (with Chromium and ChromeDriver on `PATH`):

```sh
export VAMP_CLI="$PWD/tmp/bin/vamp"
export VAMP_TEST_MAIL_REHEARSE=1
blood test --frozen --engine native test/mail_rehearsal_smoke_tests.blood
# Or run the built CLI directly:
"$VAMP_CLI" mail rehearse --local "$PWD/web" --json
```
