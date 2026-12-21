# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
hugo server          # http://localhost:1313, published content only
hugo server -D       # includes draft: true articles
hugo --gc --minify   # production build; the exact command CI runs
```

`resources/_gen/` is a cache and is not tracked: `--gc` may delete anything in
it, and Hugo regenerates it on the next build. It used to hold nine committed
images, which `--gc` then showed as deleted files in `git status`.

`-D` is drafts; `-d` is `--destination`. To build without touching `public/`, use
`hugo -d <dir>`.

There is no test suite, no linter and no `package.json`. Validation is build-only:
a clean `hugo --gc --minify` is the check, and it currently prints no `WARN`
lines: treat any warning as a regression.

Blowfish is pinned to v2.106.0, the last 2.x release, which supports Hugo
0.158-0.165 (CI and local use 0.161). Blowfish 3.x needs Hugo 0.169 or later, so
moving to it means raising `HUGO_VERSION` in `.github/workflows/deploy.yml` and
the local Hugo first. Each Blowfish tag declares its Hugo range in
`themes/blowfish/config.toml` (`[module.hugoVersion]`).

The theme injects the `footer.dark_appearance`/`light_appearance` translations
into single-quoted JavaScript strings, so an apostrophe breaks the build
(`MINIFY: failed to transform "js/appearance.js"`). The theme's Italian strings
have one; `i18n/it.yaml` overrides them without.

## Bilingual content

Italian is the default language and serves from `/`; English serves from `/en/`.
The convention is suffix-based: `index.md` is Italian, `index.en.md` is English.
Root pages follow the same rule (`cv.md` / `cv.en.md`). Any content change needs
both files, including new i18n keys.

Canonical URLs are lowercase (`/article/tailscale/`) even though content
directories are capitalized (`content/Article/Tailscale/`). Hugo also emits
capitalized aliases, so a link using the old casing redirects rather than 404s —
still prefer the canonical lowercase form in new links. English internal links
need the `/en/` prefix; front matter cannot use `ref` shortcodes, so those paths
are hardcoded.

## Pages driven by structured front matter

`/cv/` and `/projects/` take almost all their content from front-matter arrays,
not from the markdown body:

- `content/cv.md` → `layouts/_default/cv.html` reads `contacts`, `current`,
  `experiences`, `projects`, `skills`, `education`, `languages`, `interests`.
  The markdown body is only the profile paragraph.
- `content/projects.md` → `layouts/_default/projects.html` reads `projects[]`.
  An entry with `featured: true` also appears on the homepage.

Adding a field to these pages means editing the content file (both languages)
**and** the layout, otherwise it renders nothing and fails silently. This has
already happened: `interests` sat in `cv.md` for months while `cv.html` never
referenced it.

## Homepage composition

`params.toml` sets `[homepage] layout = "custom"`, which makes the theme's
`index.html` dispatch to `layouts/partials/home/custom.html`. The other
`[homepage]` params are **not** applied automatically on that path — `custom.html`
has to invoke the partials itself. `showRecent` and `showRecentItems` were set to
`true`/`3` and silently ignored for exactly this reason.

`custom.html` composes, in order: `home/hero.html`, `aboutme.html`,
`recent-articles/main.html`, `home/featured-projects.html`.

`home/hero.html` renders `{{ .Content }}` inside the hero, so creating
`content/_index.md` would put prose over the hero image. That file deliberately
does not exist: the "what I do" copy lives in the i18n key
`homepage.whatIDoIntro` and renders below the hero instead.

## i18n

`i18n/it.yaml` and `i18n/en.yaml` carry the section chrome for the homepage, CV
and projects pages, and also some body copy. Keys must be added to both files or
the other language renders the raw key name.

## The dateFormat trap

`dateFormat` in `config/_default/languages.*.toml` is a **Go time layout**, not a
strftime string. A localized month name written as a literal is copied verbatim
by Go: `"2 gennaio 2006"` made every Italian date render as `<day> gennaio <year>`,
so the whole blog appeared stuck in January. Use a CLDR token (`:date_long`,
`:date_medium`) — Hugo localizes month names from the language's locale. Both
languages currently use `:date_long`.

## Anything in content/ becomes a public page

A markdown file dropped in `content/` without front matter is built and listed in
the sitemap. `content/AGENTS.md` was live at `https://fcaglioti.cc/agents/` and
submitted to search engines for this reason. Keep documentation out of `content/`.
Files with `draft: true` are excluded from production builds
(`buildDrafts = false`). A draft page that a menu entry points to (`pageRef`) still
gets its menu item in production, with an empty link: publish the page before
adding it to a menu, or add both in the same commit.

## Theme overrides and CSS

`themes/blowfish` is a git submodule. Files under `layouts/` shadow
`themes/blowfish/layouts/` at the same relative path; check the theme copy before
writing a new override. Site CSS lives in `assets/css/custom.css` and is global,
so the `.cv-*`, `.project-*` and `.contact-*` class families can be reused from
any layout rather than duplicated. Icons not shipped by Blowfish go in
`assets/icons/` (e.g. `calendar.svg`) and work with `partial "icon.html"`.

Contrast convention (WCAG AA, 4.5:1): in the light theme text uses
`primary-800` or darker; `primary-500/600/700` are for borders, fills and
icons only (`custom.css` remaps `.text-primary-500/600/700` and the prose link
colour for the light theme). In the dark theme secondary text uses
`neutral-400` (lightened in `custom.css` to 138,155,163) or lighter, never
`neutral-500`. Clickable icons in the header get `hit-target` (padding plus an
equal negative margin) to reach 24x24 px without moving the layout.
`layouts/partials/header/components/mobile-menu.html` is a copy of the theme
file with only that class added on the theme switcher.

Two overrides are whole copies of theme files and must be re-synced when the
theme is updated:

- `layouts/partials/head.html`: identical to the theme's except that the home
  page title comes from `params.homeTitle` in `languages.*.toml`; that
  `zoom.min.umd.js` is loaded with `defer` (`appearance.js` stays blocking on
  purpose); and the `social-meta.html` call that replaces the theme's
  `_internal/opengraph.html` and `twitter_cards.html` calls and the
  `defaultSocialImage` fallback block. Re-copy the theme file and reapply only
  those changes.
- `layouts/partials/footer.html`: identical to the theme's except that the
  `mediumZoom()` call runs on `DOMContentLoaded`, since the zoom library is
  deferred. Re-copy and reapply only that change.
- `layouts/partials/schema.html`: replaces the theme's structured data. The
  theme tagged every non-home page as an `Article`; here there is one `Person`
  (`#person`, data in `[person]` in `params.toml`: role, employer, skills,
  `sameAs` profiles) that the home page (`WebSite`), the CV (`ProfilePage`),
  articles (`BlogPosting`) and other pages (`WebPage`) point to.

## Images

Never commit large originals as-is. The homepage background
(`assets/img/homepage_background.jpg`) is 1800 px, JPEG q50, EXIF stripped: keep
that when replacing it (`sips -Z 1800 -s formatOptions 50`, then remove the
APP1/APP13 segments). Featured images (`featured*`, `cover*`, `thumbnail*`
beside an article's `index.md`) are served as WebP by copies of the theme's
`hero/basic.html` and `article-link/{card,card-related,simple,_shortcode}.html`
(thumbnails have `alt=""`, they are decorative). `_default/_markup/render-image.html`
is the theme hook with `./` stripped from paths, which otherwise never match the
page resource and lose width/height/srcset.

Social images (og:image, twitter:image) come from `partials/social-meta.html`:
1200x630 JPEG generated by Hugo from the page's featured image, or for pages
without one a card made of the homepage background plus `img/hero_image.png`.
There is no `defaultSocialImage` param any more. The front matter `socialImage`
is not read by anything.

`layouts/partials/extend-head-uncached.html` adds `hreflang="x-default"`
pointing to the Italian version. The Italian locale is `it-IT` so `og:locale` is
`it_IT`; English stays `en` on purpose, since `en-US` would narrow hreflang
targeting to the US.

## Calendly

The event URL is `calendlyUrl` in `params.toml`. Nothing from Calendly is in the
initial page: `extend-head.html` defines `loadCalendly()`, which injects
`widget.css`/`widget.js` on demand. The floating "Book a call" badge is created
after the window load (idle) on every page except the home page, where Calendly
is never downloaded, and any page that sets `window.hideCalendlyBadge = true`.
The contact page does, because it has its own button: its `onclick` calls
`openCalendlyPopup(url)`, which loads the widget on the first click and opens the
popup when it is ready (falling back to opening the URL in a new tab if the load
fails). The badge uses dark text (`#0f172a`) on `#b6c0cc` for a 9:1 contrast.
An inline embed was tried and dropped: on the free plan its colors cannot be
changed, so it is a white block on the dark theme.

## Descriptions and RSS

The meta description is `summary` if set, otherwise `description`. Pages whose
`description` is shown as a short subtitle (contact, uses) set a longer
`summary` for search engines. Aim for 120-155 characters.

`summaryLength = 0` in `hugo.toml`, so `.Summary` is empty unless set in front
matter. `layouts/_default/rss.xml` therefore uses `.Description | default
.Summary` for items, and the home feed lists articles only.

## Deploy

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds and
force-pushes `public/` to the `deploy` branch; Cloudflare Workers serves from
there. **A commit pushed to `main` publishes the site.** Prefer a branch for work
that is not meant to go live. Right after a successful run Cloudflare can take
about a minute to serve the new version: new pages may briefly return 404.

## Article conventions

See "Convenzioni per gli articoli" in `README.md` — no emoji, both language
versions, `draft: true` until ready, informal first person with the mistakes left
in. The tone of existing articles is deliberate; changes to articles should be
corrections and additions, not rewrites of voice.
