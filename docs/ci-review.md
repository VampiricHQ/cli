# Review a change before merge

Run the review inside a Vampiric Web app with a local Git checkout. Use the
commit where your branch split from the target branch when you want to
review just the branch’s changes. In CI, make sure the checkout includes
that commit. Vamp never fetches the base.

```sh
vamp ci --review
vamp ci --review --base origin/main --asset-budget 200000 --json
vamp ci --review --base origin/main --asset-budget 200000 --system --parallel 2 --json
```

Without `--base`, the comparison starts at `HEAD`. A clean checkout at
`HEAD` has no local changes to list. Specify a base for committed changes.
Vamp resolves it to a commit once and compares the app’s working tree,
including staged edits, deletions and untracked files outside Git’s ignore
rules. A rename appears as a deletion and an addition. Missing Git history
stops the review with `VAMP_DIFF`.

The comparison never selects tests. Every valid review runs the usual
doctor, frozen check, lint, full tests and build in order. The first failed
stage stops the pipeline. A failing review exits 1 and invalid arguments
exit 2. Keep `vamp ci` as the full frozen release check. Plain Blood packages
and workspaces can continue to run that command without a Web app or Git.

## Read the report

The JSON result keeps the existing `data.ci` test counts, suites, completed
steps and `stopped_at`. The additional `data.ci.review` object includes
the requested `base`, resolved `revision` and these results.

| Field | What to check |
| --- | --- |
| `migrations` | Added, modified or deleted Blood files in `database/changes/` and the `database/migrations.blood` registry. Check the order and the effect on existing data. |
| `api` | Potential contract inputs in `app/actions/`, `app/data/`, `shared/`, `config/routes/`, `config/routes.blood` and `config/api_only.blood`. HTML handlers can share these files. Inspect `vamp api schema --json` to see the current JSON contract. |
| `accessibility` | Counts of checked and unchecked pages and findings. Only pages with issues appear in `pages`. A JSON-only app has no HTML pages to check. |
| `assets` | Directory, file count, bytes, largest file and optional budget. The total covers non-HTML files, measured on disk before compression. |
| `browser` | `not requested`, `not run`, `passed` or `failed`. On success `data.system` includes the scenario and restart count. |

The migration and API lists identify changed source files for human review.
They make no compatibility guarantee and never apply a database migration.
The asset and accessibility sections appear after the build succeeds and
their respective inspections complete.

## Reproduce a failure

Read `errors` and run the commands in `next` from the same app. Earlier
failures keep the normal CI diagnostics and test reruns. The review can
report multiple problems from one successful build.

- **Accessibility.** Run `vamp seo audit --json`. The review uses the same
  rendered HTML checks for language, viewport, landmarks, headings, labels,
  links, buttons and image alternatives. SEO-only warnings do not fail the
  review. Unchecked public routes do. Link a visible fixture from a public
  page to cover a dynamic route, then try `vamp seo audit /posts/42` with
  the fixture’s actual path. Local route checks use private copies of
  development data. The review never crawls a remote origin.
- **Assets.** A positive `--asset-budget` sets one inclusive byte limit.
  Without a limit Vamp reports the measurement only. Check the largest file,
  then repeat the same review with the same budget and base. The measurement
  covers `dist/` for static sites, `tmp/releases/mixed/public/` for mixed
  releases and `public/` for native apps.
  Embedded resources and transfer compression are outside this measurement.
- **Browser.** With `--system`, Vamp runs the local Chromium scenario against
  the frozen native executable. Both `vamp ci --system` and
  `vamp ci --review --system` use a separate frozen test executable for
  static and mixed builds. Use a matching ChromeDriver on PATH. Run
  `vamp test system --json` to reproduce it with its own temporary build,
  database and browser profile.
