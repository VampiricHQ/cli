# Build a static site with Vampiric

Use Blood 0.0.24. In the [0.0.19 source build](README.md#build-from-source),
run `vamp new journal` and press Enter four times for the
[static blog starter](#build-from-hemocortex) with Hemocortex, automatic
enhancement and daisyUI. Use `vamp new journal --yes` for the same result in
a script. The home page and individual stories need no scripts. The archive
loads a single small script for the details button. To add a reading goal
compiled to Wasm, use `--static --hemocortex --islands`. To omit both
controls, choose `--static --hemocortex --no-wasm`.

The [0.0.18 installer](README.md#install-for-your-user) still defaults to
the standalone browser client. Select it in 0.0.19 with
`--static --hemocortex --wasm`. For fixed
pages written in Blood, choose **Pages in code** or run

```sh
vamp new field_notes --static
cd field_notes
vamp build
```

Deploy **only `dist/`** to the root of a static host such as Cloudflare Pages.
The starter writes `index.html` and `about/index.html`, a fingerprinted stylesheet
and an asset manifest. The exported pages work without a database or app process.
Use `vamp build --release` to require a frozen lockfile. `vamp ci` also builds the
site with a frozen lockfile after its checks and tests.

## Preview the exported files

With Vamp CLI 0.0.18, run `vamp preview` from the project
folder after a build. Open <http://127.0.0.1:8000/> and follow a link to a
nested page. Vamp serves only `dist/` on loopback, including exported blog
articles and assets. It starts no application or database.

Use `vamp preview --port 8080` to change ports. Rebuild in another terminal
and refresh to see changes. Press Ctrl+C to stop.

## Rebuild after a content edit

The CLI includes a renderer built from the same Blood templates as the static
blog starter. On a fresh checkout, `vamp build --release` can use it immediately for
the automatic, HTML or original WASM starter with daisyUI. It checks the project name,
source paths and bytes, migrations, framework runtime, manifests and lockfile
against the release. You can change the database, local JSON, media and compiled
CSS without changing that code. A new project still locks dependencies, checks
the application and runs its boot tests during `vamp new`.

For a custom standalone site, `vamp build --release` compiles the Blood exporter
once per set of inputs. A fresh checkout can reuse it from the same private
cache when the relative Blood filenames and contents, framework code, manifests,
lockfile, entry point and toolchain match. Changing a view or dependency selects
a different executable. Plain `vamp build` keeps using the development compiler.

Every build runs in the current project, reads its content and media, renders
every page and checks the output before replacing it. Deleting a post or
returning it to draft takes effect on the next build. A manually edited
`dist/` still stops publication.

In the 0.0.18 starter, the feed and database exporters build the
shared navigation and layout once per export. Each page still gets its own
escaped title, metadata and body. They create new article files exclusively
in the build directory and check each write and close before promotion.
The stage is disposable. It skips a separate disk sync for each new page.
When an existing page is replaced in place, the exporter keeps the atomic
write and the previous file mode. See the
[full export measurements](https://github.com/VampiricHQ/web/tree/main/bench/blood_web)
for the fixture and verification steps.

The unchanged WASM version of the static blog includes its precompiled browser module.
The CLI runs `wasm-validate` and checks the module's imports and exports
before publication. Editing the browser code or choosing a custom compiler
uses the local WASM toolchain. A matching local build can reuse its checked
module. Registered browser behaviors keep the full check and compilation.

Set `VAMP_STATIC_CACHE=0` to bypass reuse for a build. The cache lives under
`$XDG_CACHE_HOME/vamp/exporters` or `~/.cache/vamp/exporters`. It contains
local build artifacts and stays outside `dist/`. Keep it private. With no
builds running you can remove that directory to reclaim space. Shared
workspaces, linked inputs and unsupported dependency layouts fall back to
the compiler.

When native compilation is required, Vamp keeps Blood's release mode and
frozen lockfile. It uses `--opt 0` for an exporter it will discard after
one build and `--opt 1` when it can keep the executable for later runs.
This reduces the time spent in Clang. A large site may take longer to render
with less optimization. Server binaries and browser modules keep their own
build settings. Disabling the Vamp cache leaves Blood's own caches available.

## Build from a local JSON feed

The static blog starter can read a file, an embedded database or a live
Hemocortex Studio connection. For example, save this array
as `content/posts.json` in the project.

```json
[
  {"slug":"violets","title":"Early violets","body":"The first flowers appeared today.","published":true,"tags":["garden","early-spring"]},
  {"slug":"maple","title":"Maple notes","body":"Awaiting photos.","published":false}
]
```

```sh
vamp build --release --feed content/posts.json
```

Provide the entries oldest first. The home page and archive display the
newest published stories first. Give every entry an explicit Boolean
`published` field. Published stories need a unique URL slug, title and body.
The reader skips drafts before validating story fields or reading media.
The feed is a project-relative file of up to 32 MiB. Keep it outside
`dist/` and the build stage. Choose either `--feed` or `--database` per run.
The feed reader never opens or modifies your database.

An optional `summary` string supplies the text below a linked title on the
home page and archive. The article uses it for the search description and
keeps the full `body` on the page. Use one line of up to 320 Unicode code
points. Omit the field or leave it empty to skip the list text and use the
body for the description. Duplicate summary keys, control characters and
line breaks in a published summary stop the build.

The optional `tags` array accepts up to eight distinct strings. Each tag
must contain 1–32 lowercase ASCII letters, digits or hyphens, with no
leading or trailing hyphen. Tags appear in their supplied order beneath
each linked title and on the story page, separated by ` · ` inside
`<small class="post-tags">`. Omit `tags` or use `[]` to keep the
untagged layout. An invalid published tag stops the build.

For a cover, set `cover` to the lowercase SHA-256 digest of the image,
`alt` to its description and `mime` to `image/png` (default), `image/jpeg`,
`image/webp` or `image/avif`. Place the file in `public/media/` with its digest as the
filename and the corresponding `.png`, `.jpg`, `.webp` or `.avif` extension. An optional
`gallery` array uses objects with `id`, `alt` and optional `mime` fields.
The same 512 KiB limit and content checks apply to each image as in Studio.
The export contains only the referenced public files.

The generated `// vamp:feed json site.feed.main` marker selects a dedicated
`APP.site.feed.main` entry point. A feed build can compile the shared views
without compiling the database engine, migrations or seeds.
Custom directory exporters can handle both inputs in `APP.site.main` by declaring
`// vamp:feed json` in `config/static.blood` and reading the explicit
absolute path from `VAMP_FEED` at render time. Older projects without the
marker reject `--feed` so they cannot silently publish the wrong source.

## Edit pages and reuse them on the server

In `app/pages/pages.blood`, add a `SitePage` to `site_pages`, then customize
`render_site_page`. Both the exporter and `config/routes.blood` call this view.
Use `/` for home and lowercase paths such as `/guide/start` for directory indexes.
Segments may contain letters, digits, underscores and hyphens. Omit trailing
slashes. The framework reserves `/assets`, `/up` and `/ready`.

The starter ships precompiled Tailwind CSS, daisyUI and page styles in
`public/assets/vamp.css`. For lasting changes, edit `app/assets/vamp.css`
and regenerate the public stylesheet with your Tailwind workflow. The static
build fingerprints the files declared in `app/assets/manifest.json`.

Run `vamp test test/boot_tests.blood` and `vamp build` after changing a view.
For a local preview through the app, run `vamp db prepare` and `vamp server`.
To turn the project into a server application, remove `config/static.blood`
and run `vamp build`. The page definitions, routes, tests and asset files stay
in place. Server builds can then use `--release --target linux-x64`.

## Choose a frontend

Both `--static` and `--static --hemocortex` use automatic enhancement in
0.0.19. Pick one of these options at creation time.
Either starter accepts `--style tailwind` for Tailwind alone or
`--style daisyui` for the default Tailwind and daisyUI stylesheet.

| Option | What readers get |
| --- | --- |
| No flag | Plain fixed pages or a Hemocortex blog with a toggle on the archive. Each page loads only what its controls use. |
| `--islands` | Fixed-page filters and a compact summary, or a reading goal on the Hemocortex archive |
| `--no-wasm` | Prerendered pages with no browser scripts |
| `--preact` | The same pages with a text-size button from `public/frontend/application.js` and a local copy of Preact |
| `--wasm` | The pages load a compiled Blood rule through `clients/browser/start.js` |

To try the Blood rule on fixed pages, install the
[Wasm build tools](README.md#package-the-blood-client) and run

```sh
vamp new guide --static --wasm --style tailwind
cd guide
vamp doctor --browser
blood test clients/browser
vamp build --release
```

Serve `dist/` at the root of an HTTP site. Both Wasm starters publish
`/assets/vamp-browser.js` and a fingerprinted `.wasm` file. The loader
sets `data-vamp-wasm="ready"` on `<html>` and emits `vamp:ready` on
`window`. In the browser console after loading, try

```js
window.VampBrowser.titleStatus("First frost") // 0
window.VampBrowser.titleStatus("   ")         // 1
window.VampBrowser.titleStatus("é".repeat(513)) // 4, over 1,024 UTF-8 bytes
```

Edit the rule in `clients/browser/main.blood`. If the loader cannot start
the module it sets `data-vamp-wasm="unavailable"`. Readers can still use
the page when the module fails or scripting is disabled.

## Bring an existing Blood renderer

A project with the usual `package.blood` entry `NAME.main` can supply a
second entry called `NAME.site.main` in `config/static.blood`. The CLI
uses the presence of that file to select static builds. It runs the local
exporter from the project root with one argument.

- The fixed-page starter receives the fingerprinted stylesheet URL and writes
  a JSON array of `path` and `markup` strings to stdout. The complete report
  must fit within 4 MiB. The CLI validates each path and writes the pages.
- For a larger site, put the exact line `// vamp:static directory` in the
  exporter file. The argument then names an empty staging directory. Write
  all public files there, including `index.html` and assets. The exporter
  owns asset generation in this mode. Return exit code zero when done.

For example, use this directory exporter in a package named `landing` with
the `html` dependency and access to `.Env`, `.Stdio` and `.Fs`.

```blood
namespace landing.site

// vamp:static directory
pub fn main() -> u8 needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError } {
    let args = std.os.args()
    if args.len() != 1 { return 2 }
    let page = html"<main><h1>Landing</h1></main>"
    provide { std.sys.SystemFs } {
        std.sys.write_text("${args[0]}/index.html", page.as_str())?
    }
    0
}
```

Both modes validate the staged files before publishing. Keep the site within
25,000 files, 2,048 directories and 200 MiB total. Use ordinary files with
ASCII letters, digits, underscores, hyphens and dots in their names. Hidden
entries and symlinks are rejected. A successful rebuild swaps in the complete
new directory, dropping stale pages. When the contents are unchanged the CLI
leaves `dist/` untouched.

## Build from Hemocortex

With access to the pinned Hemocortex Git packages, generate the
database-backed starter. It includes a private `storage/databases/development.hcx` with
one published story and one draft. New clones can recreate the data with
`vamp db prepare` and `vamp db seed`.

```sh
vamp new myblog --static --hemocortex --no-wasm
cd myblog
vamp build --release
vamp db studio
```

In Hemocortex Studio, edit the **posts** table. Keep a unique lowercase slug such as `first-frost`
and check **published**. Upload a PNG, JPEG, WebP or still AVIF up to 512 KiB in
**Assets**, choose it in **cover_id**, then set **cover_alt**.
For an ordered gallery after the
article, add one **post_images** row per picture. Set **post_id** to the
article ID, choose **asset_id**, enter **alt** text and assign **position**.
Links sort by position then ID. Each image appears once per article.
The cover takes precedence, then the first link supplies the alt text.
Upload filenames stay private. The original bytes of each shared
image are published once, so review embedded metadata before publishing.

Run `vamp add image` before building to generate responsive candidates for
published covers and gallery images. Stills require ImageMagick 7. Still AVIF
sources keep their format and need `avifdec` and `avifenc` on the build host.
Other sources produce WebP. The Blood processor preserves animated WebP timing,
loop count and transparency. Display dimensions account for orientation.
See the [image limits](https://github.com/VampiricHQ/vamp_image/tree/v0.0.7#build-contract).

In another terminal, pass the
printed database address to your exporter. For example, if it reported
port 4949, run

```sh
vamp build --release --database hc://127.0.0.1:4949
```

This builds `/`, `/posts/`, one `/posts/slug/` page per published article,
`/assets/vamp.css` and the referenced images under `/media/`. Rebuild
after each change. To include the [browser module](#choose-a-frontend),
create the blog with `--static --hemocortex --wasm`.
The blog renders during the build. Preview `dist/` at the root of a static
host. The request-time routes in `vamp server` are separate.
Run `vamp test test/publication_tests.blood`
to check escaping and draft visibility.

The exporter reads lightweight article headings first. It loads the bodies
in batches sized by text length, reads gallery links in display order and
validates a single image at a time. All queries share a read-only snapshot.
Withdrawing a post drops its page and any images no longer referenced by
published posts from the next build. Redeploy the complete directory to
withdraw those files from the public site.

To add galleries to an existing cover-only starter, generate a new sibling
blog as a reference. Add the forward migration from
`database/changes/003_create_post_images.blood` and register it after the first
two entries in `database/migrations.blood`. Use the next free migration number
if 003 is taken. Merge the publication model, view and tests into your app,
keeping its namespace and local edits. Run `vamp db prepare` against your
existing database, then `vamp test` and `vamp build --release`.
`vamp web update` updates framework libraries and leaves app templates alone.

For an offline build, stop Studio and run `vamp build --release`. The blog
uses its private development file by default. To select another existing
database run `vamp build --release --database tmp/edition.hcx` with its
actual path. The CLI resolves
file paths from the app root and rejects symlink paths and files under
`dist/` or `tmp/vamp-static/`. Only the static renderer receives the source,
as the `VAMP_DATABASE` environment variable. This works in both exporter
modes. The environment of the parent shell alone never selects a database.

The application chooses a compatible database provider and reads
`std.sys.Env.var("VAMP_DATABASE")`. The blog starter already does this in
`config/static.blood`. Change its query in `app/data/publication.blood`
and its HTML and CSS in `app/pages/publication.blood`. For other data-driven routes use
`vamp_web.static_pages` with the directory exporter. Filter out drafts,
select only public fields and render untrusted text with typed HTML.
Keep private attachments and database files outside the output. The CLI
rejects `.hcx`, `.hcx.head` and files starting with a Hemocortex journal
signature. The exporter remains responsible for the content of HTML, JSON,
images and other assets. Publish only `dist/`. Rebuild after each change.

Keep source files outside `dist/`. The CLI checks `tmp/static.sha256` before
replacing a previous build. If the receipt is missing or files in `dist/`
were edited, move the directory aside and rebuild. A failed renderer leaves
the last published site in place.

## Opt in to page reuse

For a directory exporter that can enumerate every input, add
`// vamp:rebuild v1` on its own line alongside `// vamp:static directory`
in `config/static.blood`. Query the current public set on every build.
Stage each current asset, populate a `vamp_web.PublicationPlan` with
zero initial HTML sizes and give `vamp_web.rebuild_publication` one
`Option<vamp_web.PageInputs>` per page in that same order. The render
closure receives the page index only on a miss. Use an explicit stable
value for an unused field. Pass `.None` for dependencies that cannot be
tracked, which forces a complete render.

The exporter writes `publication.json` and `rebuild.json` beside the
fresh site tree. The CLI verifies the actual renderer binary, the selected
Blood version and the previous output receipt before offering reuse.
The private `tmp/static-report.json` records input fingerprints and
per-page decisions under `rebuild.pages`. Never deploy that report.
Unmarked directory exporters keep their full-render behavior. An edited
release still blocks replacement even if the rebuild cache is damaged.
The native exporter cache and the decision to skip an HTML render are
independent.
