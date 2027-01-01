# Verify an ecosystem release

Use a Linux x64 machine with Blood 0.0.24, Git, tar, Clang and the
[paired source workspace](../README.md#build-from-source). Use trusted
checkouts. Run these checks from the temporary `framework/` directory.
Keep the extracted CLI with its own Web, Server and Studio files. Record
the Git revisions as well as the CLI version. Development builds can
report the same version as an earlier distribution.

## Run the application tutorials

Place [Nightwire](https://github.com/VampiricHQ/nightwire),
[Coven](https://github.com/VampiricHQ/coven) and
[Fangmates](https://github.com/VampiricHQ/fangmates) in sibling directories
named `nightwire`, `coven` and `fangmates`. Restore the packages in their
locks first if the local Blood store is empty. Record the revisions with
`git rev-parse HEAD` in each checkout.

```sh
export VAMP_TEST_EXAMPLES="$HOME/Work"
BLOOD_OFFLINE=1 BLOOD_NO_VERDICT_CACHE=1 blood test --frozen --engine native test/release_tutorial_tests.blood
```

The [runner](../dev/framework/test/release_tutorial_tests.blood) exports
each committed tree into a new directory and checks that its lock is
unchanged after the tests. Uncommitted files stay out of the exercise.
All three cases must pass with **zero skips**. Without the environment
variable the opt-in checks skip. For one app, run
`blood test --frozen --engine native test/tutorial_tests.blood` in its
checkout. The three apps below use vendored Web and Server 0.0.19 and
Hemocortex 0.0.1. The 0.0.21 development CLI refuses that older Web pair.
Keep the tutorial on its own compiler and dependency pins.

### Nightwire

In [Nightwire's walkthrough](https://github.com/VampiricHQ/nightwire/blob/a0ff3e13740e51710cd959b0224790f66c0a17df/README.md),
choose Sol and open the Moon story in two tabs. Submit both upvotes.
Top stories should show a single vote. Keep the same browser profile,
restart with the same file and check the ranking again.

### Coven

In [Coven's walkthrough](https://github.com/VampiricHQ/coven/blob/e27bdff55df4c882ca67cc19aecde0d4937f6af3/README.md),
switch to Sol. The feed should be empty, and post 42 should return 404.
Accept Mira's invitation. Check that **Meet at moonrise** appears once
and that its live view loads. Restart both HTTP workers and reload the
feed with the same cookie. Sol should retain access.

### Fangmates

In [Fangmates' walkthrough](https://github.com/VampiricHQ/fangmates/blob/42156b9aa09f63bd864c57fac75b0bab11e9d8f6/README.md),
have Mira like Sol. There should be no match until Sol likes Mira back.
Send a note, switch back to Mira and reopen the conversation after a
restart. There should be exactly one match and one copy of the note.

For each app, use separate fresh data for the embedded file and the
standalone loopback server. In standalone mode stop the app first, then
the database. Restart the database before the app. Keep the original
file, ports and browser profile for that run.

On 2027-01-01 all three exported trees passed on Linux x64. Nightwire
`a0ff3e1` and Fangmates `42156b9` each passed two native cases. Coven
`e27bdff` exercised both modes in one native case.

## Check the public guides

Use the [release documentation checker](../dev/tools/release_docs/README.md)
with two explicit executable paths and the three public site roots.
Review every `errors` entry. The tool reports missing commands, unsupported
flags, unlabeled development examples and unavailable hosted operations.
It reads literal code examples and never runs the site's instructions.
A failing report blocks a clean documentation result even if every
application test passes.
