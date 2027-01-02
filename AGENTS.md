# Repository rules for Vampiric CLI

## Blood only for scripting — data files are fine

The Vamp CLI is written, built, tested, packaged and maintained in **Blood**.

- **All scripting must be Blood (`.blood`).** All CLI code, generators, build logic, packaging, release tooling, tests and automation scripts must be Blood. Write new tools and scripts as Blood packages or `.blood` entry points run with `blood run`, and test them with `blood test`.
- **Do not add non-Blood scripting files to this repository.** This includes Python (`.py`, `.pyw`), Ruby (`.rb`, `.rake`, `.gemspec`), shell scripts (`.sh`, `.bash`, `.zsh`, `.fish`), JavaScript/TypeScript (`.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.tsx`), Perl/Lua/PHP scripts, and task-runner build files (`Makefile`, `Rakefile`, `Gemfile`). For one-off terminal commands use `blood`, `git` and `gh` directly at the terminal; anything scripted or committed for building, testing, packaging or releasing Vamp must be Blood.
- **YAML, Markdown and JSON files are totally fine.** Data and documentation formats — `*.yml`, `*.yaml`, `*.json` and `*.md` — store information and data, not scripts, and are welcome anywhere in the repository. Blood template sources (`templates/**/*.in`) and non-scripting assets/metadata (`LICENSE`, `*.patch`, `*.gitignore`, `package.lock`, images) are also fine.
- CI workflow YAML (`.github/workflows/*.yml`) must use Blood tools (`blood run`, `blood test`, `blood build`) and direct git/build commands — never invoke Python, Ruby or Node scripts to build or test Vamp.

`dev/tools/language_policy/main.blood` enforces this rule on tracked files. It runs in CI (`blood-toolchains.yml`) and can be run locally with Blood 0.0.30:

```sh
blood run dev/tools/language_policy/main.blood -- .
```

## Working on the CLI

- Read `README.md` and `docs/architecture.md` for build and test layout. The repository root holds the `vamp` package sources; CI stages them into a workspace built from `dev/framework/`, pinned Web sources (`dev/web-version.patch`) and the reviewed `vamp_image` pin.
- Follow `ROADMAP.md` for open items and `FEATURES.md` for completed, implemented features: when completing a roadmap feature, implement and test it thoroughly, remove the item from `ROADMAP.md` and add it to the matching section in `FEATURES.md` with its verification evidence, and open a pull request, merge it after checks pass, and publish a release. `ROADMAP.md` stays free of completed `[x]` items.
- Use Blood 0.0.30 for current development. Never commit secrets or tokens, and never force-push shared branches.
