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

- `content/cv.md` → `layouts/_default/cv.html` reads `subtitle` (split on
  " — " into two lines), `location`, `contacts`, `experiences` (`period` split
  on " – " into the date column), `projects`, `skills`, `education`,
  `languages`, `interests`. The markdown body is only the profile paragraph.
  `current` is not shown on the CV (it feeds the homepage). The theme's
  `show*`/`sharingLinks`/`showHero` front matter params do nothing on the CV
  and articles (own layouts) and were removed. Two columns from 880 px, one below with the blocks reordered by
  CSS `order` (profile before contacts, skills after the experiences).
  "Scarica PDF" is a `window.print()` button: the `@media print` block of
  `30-cv.css` (scoped with `:has(.cv)`) is the PDF layout, A4, black on white,
  page breaks between experiences. Check it with
  `chrome --headless=new --no-pdf-header-footer --print-to-pdf=cv.pdf <url>`.
  Bold (`**...**`) in `highlights` is kept to two or three results per job.
- `content/projects.md` → `layouts/_default/projects.html` reads `projects[]`
  and renders them as case rows in two groups by `kind` ("Al lavoro" first,
  then "Personali"). An entry with `featured: true` also appears on the
  homepage.

`projects[]` fields (both languages): `context`, `period`, `role`, `title`,
`problem`, `work`, `outcome`, `stack` (list), `featured`, `kind` (`work` or
`personal`), optional `link`/`linkText`/`status`. The schema is also commented
at the top of `content/projects.md`. Empty or missing `problem`, `outcome`,
`period` and `role` are left out of the row; `status` is free text shown as a
chip; the outcome label is `projects.outcome.work` ("Risultato") or
`projects.outcome.personal` ("Com'è andata"); a `link` not starting with `/`
opens in a new tab. The mobile meta row (`.pj-meta` > `.pj-meta-row`) wraps
without a "·" at the start of a line: each item carries its separator in a
left padding, the row is pulled left by the same amount and `.pj-meta` clips it
(`overflow-x: clip`). CV `period` values in Italian use lowercase months
("ago 2024 – oggi").

`{{< update-note date="YYYY-MM-DD" >}}text{{< /update-note >}}`
(`layouts/shortcodes/update-note.html`, styled in `assets/css/site/50-content.css`)
adds an update box at the top of an old article; the Tailscale article uses it.

Adding a field to these pages means editing the content file (both languages)
**and** the layout, otherwise it renders nothing and fails silently. This has
already happened: `interests` sat in `cv.md` for months while `cv.html` never
referenced it.

## Homepage composition

`params.toml` sets `[homepage] layout = "custom"`, which makes the theme's
`index.html` dispatch to `layouts/partials/home/custom.html`. The theme's other
`[homepage]` params (hero image, `showRecent`, `cardView`...) do nothing on that
path and were removed; the only other one left is `showRecentItems`, which
`home/recent-articles.html` reads.

All home partials are site originals, styled in `assets/css/site/20-home.css`
(`.home-*`). `custom.html` composes, in order:

- `home/hero.html`: place (CV `location` up to the first comma), title,
  subtitle, "Leggi il CV" and "Scrivimi", text links from the `[[social]]` menu,
  and the "~/attualmente" card, whose role, stack and languages come from the
  CV front matter (`current`, `languages`); only "focus" is an i18n string.
- `home/proof.html`: three numbers, i18n `homepage.proof.*`. Every number must
  already be in the CV.
- `home/featured-projects.html`: `projects[]` with `featured: true`, as
  `.card-case`; text is the first sentence of `work`, the result is `outcome`
  or, if empty, the rest of `work`.
- `home/recent-articles.html`: latest articles as a text list (no covers).
- `home/homelab.html`: one paragraph (`homepage.homelab`) with a link to /uses/.

The contact block is the site footer. `content/_index.md` does not exist and is
not read by the home: the copy is in the `homepage.*` i18n keys.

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
writing a new override. Icons not shipped by Blowfish go in
`assets/icons/` (e.g. `calendar.svg`) and work with `partial "icon.html"`.

CSS: `head.html` bundles the scheme, the theme's compiled Tailwind, then
`assets/css/custom.css` (a comment only, kept because the theme looks for it), then every `assets/css/site/*.css` sorted by name,
one file per area:
`00-base.css` (tokens, fonts, type scale, shared classes, contrast remaps),
`10-header-footer.css`, `20-home.css`, `30-cv.css` (`.cv-*`, CV print
layout), `31-projects.css` (`.pj-*` projects page and `.contact-*` contact
page), `40-blog.css`, `50-content.css` (update note, 404 page, and the
`pointer: coarse` touch-target block, which must stay in the last file so it
beats the earlier per-area `min-height`s). A new file there is picked up without touching
any template. Write new CSS with the semantic variables and classes documented
at the top of `00-base.css` (`--bg`, `--surface`, `--ink`, `--ink-2`, `--accent`,
`.btn`, `.chip`, `.mono-meta`, `.card-case`...), not with Tailwind utilities:
Blowfish ships a precompiled Tailwind filtered on its own templates, so a
utility the theme does not use (`grid-cols-2`, `w-20`, `md:grid-cols-4`) does
not exist and silently does nothing. Site CSS is unlayered, so it beats the
theme's utilities (they are in `@layer utilities`) regardless of specificity.

Palette "Ruggine": `assets/css/schemes/ruggine.css` (`colorScheme = "ruggine"`)
gives the theme's `--color-*` scales warm neutrals and a rust accent; body
background and text come from `00-base.css` (FAF8F5 / 14110E). Fonts: IBM Plex
Sans (400, 400 italic, 600) and Plex Mono (400, 500), self-hosted in
`static/fonts/` (OFL), `@font-face` in `00-base.css`, Sans 400/600 preloaded in
`extend-head.html`. Nothing is heavier than 600 (`--font-weight-bold/extrabold`
are set to 600). Only those weights exist: Sans text uses 400 or 600 (500
would fall back to 400), mono 400 or 500, and no mono italic or bold (the
browser would synthesise them); the theme's prose links (500) and inline code
(600) are reset in `40-blog.css`.

Contrast convention (WCAG AA, 4.5:1), ratios in `00-base.css` and
`ruggine.css`: every semantic text token passes on `--bg`, `--surface` and
`--surface-2` in both themes. On the theme scales, light text may use
`primary-500` to `-900` and `neutral-500` to `-900`; dark text uses `neutral-400`
or lighter and `primary-400` or lighter. `00-base.css` remaps the theme's
exceptions: `.text-neutral-400` to `neutral-500` in light, `dark:text-neutral-500`
to `neutral-400`, `.text-primary-300` (heading anchors) to the accent in light,
the dark prose lead. The "Autore" label of the author box is enlarged by a rule
scoped to `.author`, not by redefining the `text-[0.6rem]` utility. The
Tailscale article alert gets its readable colours from the shortcode parameters
in the content (`cardColor`, `iconColor`, `textColor`), not from CSS.

Header and footer are site originals. `params.toml` sets `header.layout =
"basic"`, so baseof renders `partials/header/basic.html` (brand, `[[main]]` menu,
language link, theme switcher `#appearance-switcher`, "Scrivimi" button) inside a
`<header>` that `10-header-footer.css` makes sticky; `body` is no longer
`h-screen` (sticky would stop after one screen) and is capped at the 1080 px
container plus gutters. Below 880 px the menu is a `<details>` in
`header/components/mobile-menu.html` (works without JS). `translations.html`
is a single link to the other language, labelled with the destination
(`EN`/`IT`, or "English version" in the footer), falling back to the other
home page. `footer.html` has three columns: Contatti (Calendly popup), Sito
(`[[footer]]` menu + RSS), Altrove (`[[social]]` menu). Their strings are the
`chrome.*` i18n keys.

Files in `layouts/` are of three kinds. Site originals with no theme file to
sync: `404.html` (at the root of `layouts/`: the theme's is `layouts/404.html`, which beats a `_default/404.html`), `_default/{contact,uses,projects,cv,term,terms}.html`, `partials/{
extend-head,extend-head-uncached,social-meta,social-image,social-card}.html`,
`partials/home/*.html`, `partials/social/internal.html`,
`partials/footer.html`, `partials/header/basic.html`,
`partials/header/components/{mobile-menu,translations}.html` and
`partials/related.html` (the last five are rewritten, they share only the path
with the theme), and `_partials/_funcs/get-page-images.html`, which replaces a
template embedded in Hugo (not in the theme; Hugo 0.161 looks for it under
`layouts/_partials/`, not `layouts/partials/`) and returns an empty `slice`:
the internal `opengraph.html`/`twitter_cards.html` call `.Permalink` on the
featured image through it, which published the original. og:image and
twitter:image come from `social-meta.html` anyway.
`partials/schema.html` is also a replacement, not a copy: the theme tagged every
non-home page as an `Article`; here there is one `Person` (`#person`, data in
`[person]` in `params.toml`) that the home page (`WebSite`), the CV
(`ProfilePage`, named "<Title> · <site title>" like the `<title>`), articles
(`BlogPosting`, whose `image` is an `ImageObject` with the generated 1200x630 cover from
`social-image.html`) and other pages (`WebPage`) point to.

The rest are copies of the theme file with a small change (most start with a
comment that says so). Re-copy them from the theme when it is updated and
reapply only the change:

- `partials/head.html`: home title from `params.homeTitle`; `zoom.min.umd.js`
  loaded with `defer` (`appearance.js` stays blocking on purpose; `footer.html`
  calls `mediumZoom()` on `DOMContentLoaded`); `social-meta.html`
  replaces the theme's opengraph/twitter_cards calls and the `defaultSocialImage`
  fallback; `assets/css/site/*.css` appended to the bundle.
- `partials/hero/basic.html`: featured images resized to WebP, `alt=""`; it
  shadows the theme file that the theme's own list/term/single templates call
  when `showHero` is on (it is off), so keep it. `partials/article-link/{card,_shortcode}.html` are copies
  with the featured-image lookup switched off (`{{ if false }}`): articles have no
  featured image any more, so no WebP variant of one is published.
- `_default/_markup/render-image.html`: `./` stripped from paths before the
  resource lookup; `srcset` uses the real width of each variant and never lists
  one wider than the original.
- `_default/rss.xml`: item and feed changes (see "Descriptions and RSS");
  `<media:content>` is the 1200x630 JPEG from `social-image.html`.
- `assets/js/appearance.js` (not a layout: `head.html` loads it with
  `resources.Get`, which prefers the site's file): the
  `prefers-color-scheme` "change" listener returns early when localStorage
  `appearance` is set. The theme's listener ignored the saved choice, so
  "Scarica PDF" on the CV in light mode (the print dialog flips the media
  query) left the page dark. Mermaid, switcher and labels are unchanged.

## Images

Never commit large originals as-is: resize (`sips -Z 1800 -s formatOptions 50`
for a photo) and remove the APP1/APP13 segments. The old homepage background
(`homepage_background.jpg`) is gone: nothing used it once the social cards
were generated. Articles no longer use featured images: the files
`featured*` beside an article's `index.md` are leftovers that no template reads
(`showHero = false`, cards never look one up). `_default/_markup/render-image.html`
is the theme hook with `./` stripped from paths, which otherwise never match the
page resource and lose width/height/srcset.

Social images are generated, not drawn. `partials/social-card.html` draws a
1200x630 JPEG (q82, 30-45 KB) with `images.Text` on `assets/img/social-bg.png`
(Ruggine dark ground with the accent bar): "fcaglioti.cc", a title wrapped by
hand (images.Text does not wrap), an optional smaller line under it, the red
panda and a byline (default "<author> · software engineer backend"). Font:
`assets/fonts/IBMPlexSans-SemiBold.ttf` if it exists, otherwise Hugo's default
font. `partials/social-image.html` is the article cover (the article title; ""
for any other page) and feeds `social-meta.html`, the `BlogPosting` schema and
`<media:content>` in `_default/rss.xml`; the cover is not shown in the article
itself. Every other page gets its card in `social-meta.html`: the page title;
on the home the author name, the `homepage.title`/`titleAccent` line and the
city from the CV `location`; on the CV the title, the same line and the name.
Never reference the originals.
`social-meta.html` rewrites `og:title` and `twitter:title` as "Title · site
title" on the CV only (`eq .Layout "cv"`, IT and EN); everywhere else they keep
the theme's plain title, because Umami uses `og:title` for its events and the
statistics would change. There is no `defaultSocialImage` param any more.

Originals of page bundles (the leftover featured images) are not published:
`content/Article/_index.md` and `_index.en.md` have `cascade: build:
publishResources: false`, which applies to every article bundle, plus the
`get-page-images` override described above.
Inline images used by `render-image.html` (`data-zoom-src`, `srcset`) stay
published, because those are the ones the page links. When adding an image to
a bundle that no template links, check `public/` for it.

`layouts/partials/extend-head-uncached.html` adds `hreflang="x-default"`
pointing to the Italian version. The Italian locale is `it-IT` so `og:locale` is
`it_IT`; English stays `en` on purpose, since `en-US` would narrow hreflang
targeting to the US.

## Calendly

The event URL is `calendlyUrl` in `params.toml`. Nothing from Calendly is in the
initial page and there is no floating badge: `extend-head.html` defines
`loadCalendly()`, which injects `widget.css`/`widget.js` on demand, and
`openCalendlyPopup()`. Two buttons use it, "Prenota 30 minuti" in the footer
and the one on the contact page: each is an `<a href>` to the Calendly page
(`target=_blank`, so it works without JavaScript) whose `onclick` calls
`openCalendlyPopup(this.href, event)`. That prevents the navigation, loads
the widget and opens the popup; an `opening` flag ignores further clicks until
the popup is open (or the load failed), so a double click opens one popup;
Cmd/Ctrl/Shift+click is deliberately not handled. If the load fails it sets `location.href` to the
URL (a navigation, so no popup blocker). `loadCalendly()` resolves only when both
CSS and JS have loaded and, after an error, removes the nodes so a retry does not
duplicate them.
An inline embed was tried and dropped: on the free plan its colors cannot be
changed, so it is a white block on the dark theme.

## Descriptions and RSS

The meta description is `summary` if set, otherwise `description`. Pages whose
`description` is shown as a short subtitle (uses) set a longer `summary` for
search engines. The contact pages have no `description` (the subtitle "Come
raggiungermi" only repeated "Contatti"), only `summary`, which is also their
og:description. Aim for 120-155 characters.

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

## Blog layout

`layouts/article/{list,single}.html` are site originals for the Article section
(not copies of the theme's; the theme's `_default/{list,single}.html` still serve
everything else). The list is text only (`partials/article-link/simple.html`: date
in mono, title, description, reading time, three tags; it is also what the
homepage recent list and the tag pages render). The article page has breadcrumb,
H1, standfirst (`description`), mono meta row, reading-width body, "In questo
articolo" TOC on the side from 1000 px (a folded `<details>` above the text below),
then `partials/article/author-box.html` (panda, one line, CV and contact buttons,
LinkedIn / email / copy link; the copy button is `hidden` until a tiny inline
script shows it) and `partials/article-pagination.html` (previous/next). Related
articles are off (`showRelatedContent = false`: two unrelated articles would only
be noise); `partials/related.html` is a sober list ready for when there are more.
From 1000 px the article (`.post.has-toc`) is the grid and `.post-grid` is
`display: contents`, so the side TOC starts level with the breadcrumb. An inline
script after the TOC marks the section being read (`.active` and
`aria-current="location"` on the links of both TOCs: the last heading above 35%
of the viewport, recomputed by an IntersectionObserver); without JS the TOC is a
plain list. Code blocks use the palette, not the theme's GitHub colours: Chroma
classes are restyled at the end of `40-blog.css` (ground `--surface-2`,
keywords `--accent`, functions and classes `--ok`, strings and numbers the
code-only `--code-str`, comments `--ink-2`; ratios in the comment there);
inline code is `--ink` on `--surface-2`, mono 400.
Tag and category pages (`_default/term.html`, `_default/terms.html`) are site
originals in the blog style: `term.html` is the `post-row` list,
`terms.html` the terms with their count. `capitalizeListTitles = false` in
`hugo.toml` keeps tags as written in front matter ("saas", not "Saas"); the
taxonomy titles ("Tag", "Categorie", "Serie" and the English ones) come from
`content/{tags,categories,series}/_index*.md`.
Strings: `blog.*` in i18n. Styles: `assets/css/site/40-blog.css`. The alert
shortcode in the Tailscale article uses its default look, restyled in
`40-blog.css` (Hugo strips `var()` from the shortcode's colour parameters).

## 404 and Uses pages

`layouts/404.html` (strings `notFound.*`, styles `.nf-*` in
`50-content.css`) and `layouts/_default/uses.html` are site originals. Uses
reuses the article reading layout (`.post-head`, `.post-body` of
`40-blog.css`) without breadcrumb, TOC or author box. The skip link and the
scroll-to-top button come from the theme's `baseof.html`; `10-header-footer.css`
restyles the skip link (accent background, readable arrow) and hides the
button from the tab order until it is shown.

## Checks done on the finished redesign

Layout and a11y were checked at 1440/768/430/390/360 px, IT and EN, light and
dark: no horizontal scroll, one h1 per page and no skipped levels, visible focus
on every control, 44 px touch targets on coarse pointers, AA contrast measured
with `getComputedStyle` on every text node. To repeat the contrast check, walk
the text nodes, resolve the effective background by blending the ancestors'
`background-color`, and compare with 4.5:1 (3:1 for text of 24 px or bold 18.66 px).
