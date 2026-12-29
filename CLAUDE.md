# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal academic website of **Prof. Tuo Zhao** (Georgia Tech, ISyE with a courtesy appointment in CSE; Principal Scientist at NVIDIA — the bio says NVIDIA, not NVIDIA Research). Static HTML/CSS/JS — no build system, bundler, package manager, or tests. Files are served as-is. The one exception is the blog under `/blog/`, which GitHub Pages builds with its own Jekyll on push (see Blog below); nothing builds locally.

The repo is the GitHub Pages source for `https://tourzhao.github.io/` (remote: `tourzhao/tourzhao.github.io`). **Pushing to `main` publishes the live site** — there is no staging environment or CI gate.

The local clone is shallow (two commits as of Oct. 2026), so the older commits cited below (`0f726ba`, `9da8b1c`, …) only resolve after `git fetch --unshallow`.

Preview locally by opening `index.html` directly, or:

```
python3 -m http.server 8000
```

That serves the homepage exactly as it goes live, but not the blog: its pages are Jekyll templates and show up as raw Liquid.

## Architecture

**`index.html` (~141 KB, ~1,400 lines) is the entire site.** Everything — bio banner, news, preprints, technical reports, publications, software, awards, current students, alumni, "About Alchemy", teaching, NSF projects, contact — lives in this one hand-edited file. Nearly all work in this repo means editing it.

Top to bottom: the `<head>` holds the inline `<style>` block; the Pac-Man banner script opens `<body>`; then come `#header-wrap` (site title only; its phone, social and search cells are empty), `#banner-wrap` (banner image, bio, buttons), `#main-wrap` with the sections in the order listed above, `#footer-wrap`, and the analytics snippets. Line numbers shift with every content edit, so find a section by its header text (e.g. `>Publications</font>`).

The multi-page structure the site once had (`News.html`, `Publications.html`, `Software.html`, `seminars.html`, `others.html`, the `III1717916/` NSF project pages) **no longer exists.** Those pages were consolidated into `index.html`; the overflow content they held is now behind the collapsible sections described below. Don't try to link to them or restore content from them.

Supporting files:

- `redirect.html` — meta-refresh stub pointing at `https://tourzhao.github.io/`, for the retired Weebly URL. Untracked, so it is not on the live site.
- `index_bak_YYYYMMDD.html` — dated backups (`20260314`, `20260809`), **gitignored** (`.gitignore` matches `index_bak*.html`). Not served.
- `posters/`, `Publications/`, `pictures/` — poster PDFs, publication PDFs, banner images. Not every file is linked: `index.html` uses 15 of the 24 posters, 7 of the 9 publication PDFs, and only `pictures/alchemist_2.png`. Grep `index.html` before treating a file as live or dead. `Seminars/` is gitignored.
- Root files linked directly from `index.html`: `Ads.pdf` (recruiting ad), `Yann_Response.pdf` and `Ali_Response.pdf` (quoted in "About Alchemy"), `TZ.jpg` (portrait).
- `Metaverse/` — a prebuilt React + three.js page, "Elsewhere — A little world to explore". Only the build output is here (hashed bundles in `Metaverse/assets/`) and its source is not in this repo, so replace the folder with a fresh build rather than editing the bundles. Nothing in `index.html` links to it, but it is committed, so GitHub Pages publishes it at `/Metaverse/`.
- `_config.yml`, `_layouts/`, `_includes/`, `_posts/`, `blog/` — the Jekyll blog (see Blog below).
- Local-only, gitignored: `Ads.docx` (Word source of `Ads.pdf`), `SH.jpg` (unused), `.main_style.css.swp` (stale 2019 vim swap file), `.claude/`.

### Weebly inheritance

The site was exported from Weebly, so `sites.css` (135 KB) is a vendored framework file and the markup uses `wsite-*` class names (`wsite-theme-light`, `wsite-multicol`, `wsite-button`). **Treat `sites.css` as vendored — don't edit or reformat it.** Site-specific overrides go in `main_style.css`; page-specific CSS goes in the inline `<style>` block in `index.html`'s `<head>`.

**Never load `main.js` or `jquery.js` again.** They are Weebly's old scripts (with jQuery 1.7.2), still in the repo but used by no page. `main.js` runs form code on every page load that `eval`s the `posted=` part of the URL and writes `text=` into the page as HTML, so while `index.html` loaded it, a crafted link could run any script on the site. The homepage never needed them: removing them changed nothing in its layout. All the JavaScript on the page is now the inline scripts plus analytics.

Stylesheet roles: `main_style.css` (theme overrides, and the 900px page width at `main_style.css:17`), `sites.css` (vendored base), `css.css` (loads the "Actor" Google Font), `fancybox.css` and `jquery.fancybox.css` (leftovers of the lightbox in `main.js`; nothing loads them). `main_style.css` also points at 18 Weebly theme images under `theme/` (banners, buttons, inputs); that folder does not exist, so those backgrounds never load. Four of them (`landing-bnr-top.png`, `landing-bnr-mid.png`, `landing-bnr-mid-03.png`, `button_highlight_blue.png`) match elements on the page, so every page load logs four harmless 404s.

Analytics are inline at the bottom of `index.html`: Google Analytics (`UA-30301817-1`) and StatCounter (project `11145196`). The GA ID is a Universal Analytics property, and Google stopped processing UA data in July 2023, so that snippet no longer records anything. The StatCounter snippet appends its script to `<head>` on purpose: next to a `<body>` script its counter image becomes visible and pushes the page down. The blog has its own StatCounter project (`13384188`, in `_includes/statcounter.html`), so homepage and blog visits are counted separately.

### Pac-Man banner intro

A click-to-play easter egg. The script at the top of `<body>` puts a pulsing `.pac-cta` badge on the banner; clicking it (or anywhere on the image) tiles the banner with pellets that Pac-Man eats row by row, each one uncovering its tile of the image, with a synthesized chomp per pellet. Its CSS (`#pac-overlay`, `#pac-man`, `.pac-cta*`) is in the inline `<style>` block. Nothing runs on page load, and the page renders the same with JS off. Escape ends a run, and `?nopac=1` turns the feature off entirely, which is handy for screenshots. The script finds the banner through `.wsite-header` and measures it at run time without referencing the image file, so swapping the banner image needs no script change; renaming `.wsite-header` silently disables it.

### Collapsible "Show more" sections

Three sections — News, Preprints, Publications — show recent entries and hide the long tail. Each uses the same hand-rolled pattern, with **no shared helper**, so a change to one must be replicated in the other two:

1. A `<div id="{news,preprints,pubs}-older" class="collapsible-content">` wrapping the older `<li>` entries.
2. A `.toggle-btn` anchor with an inline `onclick` that toggles `.open` on both the div and the button and swaps the label between "Show more" / "Show less".
3. An IIFE right after the button using an `IntersectionObserver` to auto-collapse the section once the button scrolls above the viewport.

The IDs are load-bearing — the inline `onclick` and observer both look them up by `getElementById`. When adding a section, copy all three parts and rename consistently.

**The wrapper div sits *inside* the `<ul>`,** between a `</li>` and the next `<li>` (search for `id="news-older"`, `id="preprints-older"`, `id="pubs-older"`). This is invalid HTML that browsers tolerate, and it's what makes the collapse animate as one block. Preserve it; "fixing" the nesting breaks the layout.

**`.collapsible-content.open` is capped at `max-height: 20000px`** (`index.html:33`). A CSS height transition can't animate to `auto`, hence the magic number. The Publications list has 94 hidden entries, which expand to ~6500px at desktop width, ~13100px on a 390px phone and ~15900px at 320px (the old 12000px cap clipped phones; the 5000px cap before it clipped desktop too). If the bottom of an expanded section appears clipped, raise the cap rather than restructuring. When measuring in the preview pane, set `transition: none` on the wrapper first: the pane may not advance CSS transitions, so a read taken mid-transition shows `max-height: 0px`.

## Content conventions

Sections are `<div class="paragraph">` blocks opened by a header of the form:

```html
<br><font><font size="4"><strong><font color="#808080">Section Name</font> </strong></font></font>
```

Entries are `<li>` items separated by the literal pattern `<br></li><li>` — a `<br>` *before* the closing tag, which supplies the inter-item spacing. Match it exactly; a plain `</li><li>` renders too tight.

The **first `<li>` of each `<ul>`** wraps its content in `<span class="txt-normal">` (or the equivalent inline `style="font-size: 1em; line-height: 1.5;"`). This establishes the font context Weebly's CSS otherwise inherits wrongly for the whole list, so keep it on the first item when prepending a new entry. Do *not* add `txt-normal` around inner links or bold keywords — doing so leaks a green link color (fixed repeatedly in commits `0f726ba`, `9a82f3f`, `56e5619`).

Publication entries follow: bold title in `<font color="#2a2a2a">`, author list with `Tuo Zhao` in `<font color="black">`, venue in `<strong><em>`, year, then a bracketed `[arXiv]` / `[PDF]` / `[Link]` / `[Software]` link. Author markers: `<sup>&#8225;</sup>` (‡) advisees, `<sup>*</sup>` equal contribution, `<sup>#</sup>` alphabetical order — the legend in each section header must stay consistent with the markers used. Technical Reports, a short list between Preprints and Publications with no collapsible part, uses the same entry format.

News items lead with a bold date (`<strong><font color="#2a2a2a">Feb. 2026</font></strong>:`) in `Mon. YYYY` form, newest first.

External links consistently carry `target="_blank" rel="noopener noreferrer"`.

**Use straight ASCII quotes in HTML attributes.** Curly quotes (`href=”…”`) silently produce dead links (two news links once broke this way). This is the most likely failure mode when pasting content from a document or chat.

### Where to add new content

Prepend to the visible portion of the relevant `<ul>` (above the `-older` wrapper div), and move the oldest visible entry down into the wrapper to keep the visible count steady. Publications is the exception: its fold is by year, not count — 2024 and later stay visible, 2023 and earlier sit inside `pubs-older` — so a new paper is simply prepended and nothing moves down. Check the year of any entry placed near the fold. When a preprint is accepted, move its `<li>` from Preprints to Publications and add the venue and year — see commit `9da8b1c` for the shape of that edit.

Group listings distinguish current members ("Alchemists in My Group", with `Ph.D. Student` / `Ph.D. Candidate` and a `(2022.8--Present)` date range) from "FLASH Alumni" (closed date range plus a `Current Position:` line). Graduating a student means moving the entry between these two lists.

Both lists use a two-column flex layout so that every continuation line (`Current Position:`, a prior degree, `Former Visiting Student`) aligns with the text after that entry's `--`:

```html
<li><span class="member"><span class="member-name">LINK&nbsp;--&nbsp;</span><span class="member-detail">Ph.D. …, Georgia Tech (…)<br>Current Position: …</span></span>
```

The `--` and its surrounding `&nbsp;` belong **inside** `.member-name`, and every continuation line is a `<br>` **inside** `.member-detail` — the alignment comes from the column edge, so don't add per-entry `margin-left` or `&nbsp;` padding to indent a line. `.member` falls back to `display: block` under 700px (CSS in the inline `<style>` block) so narrow screens don't get a squeezed detail column.

**These two lists are the exception to the `<br></li><li>` separator rule** — they use a plain `</li><li>`. Because `.member` is a block-level flex box, a trailing `<br>` lands *after* that box and renders as a full blank line under every entry. Entry spacing here comes from `div.paragraph li { margin: 3px 0 0 }` instead, which reproduces the same rhythm as the other lists.

They are also **the exception to the first-`<li>` `txt-normal` rule** — never wrap `.member` in a `<span class="txt-normal">`. A `<span>` is inline, so an inline element wrapping the block-level flex box is invalid HTML: WebKit splits the inline, leaving the bullet alone on its own line with the entry pushed below it, while Blink happens to tolerate it (so it will not show up in Chrome testing). `txt-normal` is a no-op in these lists anyway — `div.paragraph` already computes to the same 14px/21px. Every `<li>` in both lists must open with exactly `<li><span class="member">`.

## Blog

`/blog/` is a Jekyll blog named **Parallax** — "A human brain and an AI brain, observing the world together." (`title` and `description` in `_config.yml`; it is the English counterpart of the owner's Zhihu column 双脑观察). The name heads the post list and the RSS feed and appears in browser tabs; the homepage button and the blog's nav link still say "Blog". GitHub Pages builds it on every push. Nothing builds it locally: there is no Jekyll or Hugo on this machine, the system Ruby 2.6 is too old, and the sandbox can't reach rubygems. Jekyll only processes files that open with YAML front matter, so the rest of the site, `index.html` included, is still copied unchanged. A failed build leaves the previous deploy live.

- `_config.yml` — title, permalink `/blog/:year/:month/:day/:title/`, `jekyll-feed` at `/blog/feed.xml`, `jekyll-redirect-from`, the giscus IDs, and `exclude: CLAUDE.md` (GitHub Pages renders stray Markdown files as pages). Nothing on the page links to the feed, on purpose: a browser shows `feed.xml` as raw markup, which puzzled the owner. Feed readers still find it through `{% feed_meta %}` in the layout's `<head>`, so keep that tag.
- `_layouts/blog.html` is the page shell (header, footer, MathJax, StatCounter); `_layouts/post.html` adds the title, date, previous/next links and comments; `_includes/mathjax.html`, `_includes/giscus.html` and `_includes/statcounter.html` hold those three scripts (MathJax carries an `integrity` hash, so changing its version needs a new hash); `blog/index.html` lists the posts; `blog/blog.css` styles all of it in the homepage's fonts and colors.
- A post is `_posts/YYYY-MM-DD-ascii-slug.md` (keep the slug ASCII; it becomes the URL) with front matter `title`, an optional `description` (shown on the index and in the meta tag; without it both fall back to the first paragraph), `lang: zh-CN` for a Chinese post (page language and giscus language), and optional `comments: false` or `noindex: true`.
- Post titles are printed with `| smartify`, not `| escape` (post heading, previous/next links, browser tab, index list), so their quotes and apostrophes come out curly like the body text kramdown produces. Don't chain `escape` in front of it: it turns `"` into `&quot;` first and the quotes stay straight. Write titles with plain straight quotes in front matter.
- Illustrations go in `blog/images/` as web-sized JPEGs (about 1600px wide), placed as a raw `<figure><img …><figcaption>…</figcaption></figure>` block on its own lines; kramdown passes it through untouched, so type curly apostrophes in a caption directly. `blog.css` styles `figure` and `figcaption`. Give each `<img>` its `width`, `height` and an `alt`, and `loading="lazy"` except for a cover at the top. If the cover comes before any text, the post needs a `description`: its excerpt is then just the figure, and the index summary and meta tag would come out empty.

**Math is written `$$...$$`, both inline (inside a sentence) and as a display block (on its own lines, blank lines around).** kramdown turns these into `\(...\)` / `\[...\]` for MathJax 3 with AMS numbering, so `\label`/`\eqref` work. Single `$...$` is deliberately not math: kramdown would still parse Markdown inside it (`_`, `*`, `\\`), so convert a draft's `$...$` to `$$...$$` when making a post. Liquid also runs on posts, so a literal `{{` or `{%` must be wrapped in `{% raw %}…{% endraw %}`.

`blog/blog.css` overrides MathJax's inline `min-width` on numbered display equations; without it a tagged equation widens the whole page on a phone instead of scrolling in its own box.

Comments use giscus, stored in the repo's GitHub Discussions under the "Announcements" category (so only the owner and giscus can open discussions). giscus creates one discussion per post on its first comment, keyed by the page's path (`data-mapping="pathname"`), so changing a post's URL — its date, slug or the `permalink` setting — detaches the comments it already has. To check the setup without a browser, `https://giscus.app/api/discussions?repo=tourzhao/tourzhao.github.io&term=<path without leading slash>&category=Announcements&number=0&strict=true&first=1` answers "Discussion not found" for an uncommented post and "giscus is not installed" if the app is gone. Clearing `giscus.repo_id` in `_config.yml` hides the comment box. Test for an empty value with `!= ""` after `| default: "" | strip`, never `!= blank`: GitHub Pages' Liquid has no `blank?` on strings, so `!= blank` is always true (the first push rendered an empty comment box this way). That needs Discussions enabled on the repo and the giscus app installed on it — both done by the owner on GitHub — and then the IDs from giscus.app.

Don't add front matter to `index.html` or any other existing HTML (Liquid would start processing it), and never add `.nojekyll`: it turns Jekyll off, and the blog with it.

To check a blog change before it goes live, render the page by hand (substitute the Liquid, write the HTML kramdown would emit) into a scratch folder and serve that; the real check is the live page after the push. A post's date is its first publication anywhere: the first post, `_posts/2026-10-25-or-and-ai.md`, is dated to its Simplified Chinese original on Zhihu and ends with a note linking to it. It went live first at `/blog/2026/12/21/or-and-ai/`, which now redirects through `redirect_from:` in its front matter (`jekyll-redirect-from`, a GitHub Pages plugin) — do the same whenever a published post's URL changes. The owner drafted it as `blog/OR_and_AI.md` with a `####Title` first line, so expect drafts to arrive in `blog/` and move them into `_posts/` with the title in front matter (a stray `.md` left in `blog/` would be published as a bare page). The homepage links to the blog from a "Blog" button in the banner, after Google Scholar, Twitter and 知乎; its `href="blog/"` is relative and opens in the same tab. Those four buttons fit on one line only because the inline `<style>` block strips the Weebly button padding (meant for the missing `theme/` images) and spaces them with `margin-left` instead — a fifth button would wrap on a phone.

## Commit conventions

Single-purpose commits with an imperative summary naming the affected content, e.g. `Add 5 ICML 2026 papers, reorder publications: ICML before ACL`, `Update alumni positions: Tianyi Liu (Meta), Ethan Wang (Anthropic)`, `Fix news chronological order: Feb 2026 before Jan 2026`. Since a push goes live immediately, only commit or push when asked.
