# Offline account mail

Run these commands inside a generated server or API application with the
offline mail hooks in `config/mail.blood`.

```sh
vamp mail test signup
vamp mail test reset --json
vamp mail inbox --json
```

Each test asks the app to render one message to `alex@example.invalid`.
The links also use the reserved `.invalid` domain. No account is created,
no password is changed and no recovery ticket is issued. Test dispatch
does not enable the application's authentication provider or contact a
mail server. The existing `vamp mail preview Digest weekly` renders its
preview without recording a delivery.

## App hooks and compatibility

The generated `signup_notice` and `reset_notice` functions accept a Web
`MailTarget` and call the app's `AppMail` service. A provider can call these
hooks after accepting the associated event. The offline test adapter only
handles fictional addresses. It delegates consent, visibility, recipient
matching and envelope validation to Web's recording provider. Its dispatch
path has only the standard I/O capability. To change the subject or bodies,
edit the hook and run `vamp test test/mail_tests.blood`.

For an older server or API app, compare `config/mail.blood` with a fresh
app from this CLI. Merge the `// vamp:offline-mail 1` section and the
`mail test` branch of `dispatch_mail`. Preserve your app namespace, existing
mailer registrations and preview branch. Copy `test/mail_tests.blood` with
your app's namespace. Run the tests above. This change requires no
database migration.

## Local storage

The app returns one versioned message with its event name and paired
plain-text and HTML bodies. The CLI checks the version, event, fictional
addresses and content before recording it. `vamp mail test signup --json`
returns the letter in `data.mail`. `vamp mail inbox --json` returns the latest 20 messages
in `data.inbox.messages`, newest first. Each entry has `version`, `kind`
and `letter`. Reading an inbox never builds the app.

The project-local inbox is `tmp/vamp-mail/inbox.json` in the ignored
temporary directory. The CLI serializes writers and atomically replaces
the private file. It refuses malformed or oversized messages and leaves
the old file in place when recording fails. Remove this file between
runs to clear test data. Avoid actual personal data and credentials when
customizing these templates.

The development inbox also accepts worker records whose kind is
`app.` followed by a lowercase identifier of up to 48 letters and
underscores, such as `app.comment`. The same address, size and validation
rules apply. The worker owns delivery and retry deduplication. The CLI
only reads these records. `vamp mail test` still accepts signup and reset.
The [Nightwire exercise](features.md#run-the-nightwire-exercise) uses a
private test inbox and a single worker.

## Maintainer checks

Use the CLI development workspace and Blood 0.0.24 with Web and Server
0.0.19. From its `framework` directory, after building the CLI, run

```sh
export VAMP_CLI="$PWD/tmp/bin/vamp"
blood test --frozen --engine native vamp/mail_tests.blood vamp/mail_inbox_tests.blood
blood test --frozen --engine native test/mail_inbox_smoke_tests.blood
```

The executable check creates an independent app, edits the app's sign-up
subject, runs the generated provider tests, then checks both messages in a
new CLI process. It also verifies that invalid input leaves the inbox
unchanged.
