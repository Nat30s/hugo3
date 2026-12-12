# Almanac

A Hugo theme for news and running-story sites: posts that carry their own timeline of updates, a searchable library of every story, and a calm, editorial look.

**Version: Almanac** Needs Hugo 0.128.0 or newer (the standard Hugo binary is enough). Tested on a sample of versions from 0.128.0 to 0.172.0.

## Credits and licence

Almanac is based on **Blank Magazine** by **Sherlock Lau**: <https://github.com/codesign2020/blank-magazine>

Blank Magazine is released under the MIT License, copyright (c) 2026 Sherlock Lau. The original copyright and permission notice are kept in `LICENSE`, as the licence requires. Almanac's own changes are offered under the same MIT License.

## What Almanac adds to Blank Magazine

- **Updates timeline** on a post, built from `## 29 Sep 2026 · Headline` headings.
- **Contents box** and update-box switches, controlled per post from front matter.
- **Library page**: search, category and tag filters, sortable columns, and page-size choices.
- **Text-only related posts** under each post.
- **Three home page styles** (Home 1, Home 2, Home 3), chosen with one setting.
- **Compact category and tag pages** with `DD.MM.YY` dates and standard Hugo pagination.
- **SEO basics and two analytics options**: social cards, structured data, sitemap and robots.txt, Google Analytics 4 or Cloudflare Web Analytics.
- **Single-line footer**, English interface text throughout, and links that work when the site is served from a sub-path such as GitHub Pages.

Left out on purpose: the Gallery and About pages of Blank Magazine.

## Install

1. Put the `almanac` folder in your site's `themes/` folder (or add it as a git submodule).
2. In `hugo.toml`, set `theme = "almanac"`.
3. Copy the settings you want from `exampleSite/hugo.toml`. It lists every option, with comments. Keep these sections as they are in the example: `[frontmatter]`, `[related]`, `[pagination]`, `[taxonomies]`, `[outputs]`, `[markup.tableOfContents]` and the `[menu]` entries.
4. Add `content/library.md` (see "Library page") if you want the Library.

To try the theme on its own, run this from the theme folder:

```
hugo server --source exampleSite --themesDir ../..
```

The theme folder must be named `almanac`.

## Front matter

```yaml
---
title: Metro extension gets final approval
description: One-line summary (shown in lists, cards and search results)
pubDate: 2026-09-29        # used as the post date
author: The Storyteller
category: Transport        # one category per post; creates /category/transport/
tags: [metro, transport, news]
cover: /images/x.jpg       # or a full https:// link; optional
featured: true             # show in the Featured area on the home page; optional
toc: true                  # show the Contents box; default is hidden
updates: false             # hide the Updates timeline box; default is shown
lastmod: 2026-10-02        # last update date (search engines, sitemap); optional
noindex: true              # keep this page out of search results, the sitemap and the feed; optional
canonical: https://...     # full address, for a post republished from elsewhere; optional
---
```

Images kept in the repo go in `static/images/` and are referenced as `/images/x.jpg`. This works for covers and inside the post text, and also when the site is served from a sub-path such as GitHub Pages.

`hugo new posts/my-post.md` creates a post with this front matter already filled in.

### Updates timeline and Contents box

Write each update as a `##` heading: the date, a middle dot (`·`), then the headline.

```markdown
Intro paragraph.

## 29 Sep 2026 · Board approves the extension

What happened...

## 20 Sep 2026 · Public hearing scheduled

What happened...
```

The Updates box lists these headings, with links to each. The Contents box (`toc: true`) lists all `##` and `###` headings. Both are placed in front of the first `##` heading.

## Home page styles

Choose one with `[params.home] style` in `hugo.toml` (any other value uses Home 1). Post pages, the Library and the rest of the site are the same for all three.

- **Home 1** (`style = 1`): one large featured story (the newest post with `featured: true`), then the latest posts with covers and tags. The featured story is repeated in the list. Default list length: 6.
- **Home 2** (`style = 2`): up to three featured posts as soft, rounded cards, then a compact Latest list (title, category, date) and a "View all posts" button.
- **Home 3** (`style = 3`): up to three featured posts as flat cards, then the same compact Latest list and button.

Homes 2 and 3 do not repeat the featured posts in the Latest list, and show 10 rows by default. `latestCount` changes the list length for any style. One, two or three featured posts each get their own card layout, and a featured post without a `cover` still gets a card.

## Library page

A searchable table of every post: search by title, category, tag or author; filter by category and tags (with "match all selected tags"); sort by title, category, date or author; choose 10, 25, 50 or all rows per page. It reads the site's `/index.json`, so it always matches your posts.

To switch it on, add two things to your site:

1. A page `content/library.md`:

   ```yaml
   ---
   title: Library
   description: Every post in one place. Search, filter and sort.
   layout: library
   ---
   ```

2. A menu entry in `hugo.toml`:

   ```toml
   [[menu.main]]
     name    = "Library"
     pageRef = "/library"
     weight  = 5
   ```

Posts without an `author` show the site's default author (`params.author`).

## Search

The search box in the header searches titles, categories, tags, authors, descriptions and the first 2,000 characters of each post. It reads `/index.json`. On a site with hundreds of posts this file gets large (about 2 KB per post, before compression). GitHub Pages and Cloudflare Pages compress it automatically.

## SEO and analytics

Most of this happens without any setting: page titles, meta descriptions, canonical links, social cards (Open Graph and Twitter), structured data (Article, WebSite, breadcrumbs), `robots.txt` with a Sitemap line, and a sitemap and RSS feed that list posts only. Three things are yours to set in `hugo.toml`:

```toml
[params.seo]
  defaultImage = "/images/social-default.jpg"   # social card image for posts without a cover
  articleType  = "NewsArticle"                  # or "Article" / "BlogPosting"

[params.verification]
  google = ""      # Search Console code (just the value)
  bing   = ""      # Bing Webmaster code

[params.analytics]
  provider        = "ga4"            # "" (off) | "ga4" | "cloudflare"
  ga4Id           = "G-XXXXXXXXXX"
  cloudflareToken = ""

[params.scripts]
  head = ""        # raw HTML for anything else, e.g. another search engine's verification tag
```

Analytics runs only on the live site (not on `hugo server` previews) and skips visitors who send Do Not Track.

Notes:

- Social platforms do not show SVG images. Use JPG or PNG for `cover` and `defaultImage`.
- Set the top-level `locale` with a region (for example `en-IN`) if you want `og:locale` in the page head. Hugo versions before 0.158 read `languageCode` instead of `locale`.
- A post with `noindex: true` also stays out of the sitemap and the RSS feed. It can still be found with the on-site search and Library.

## Favicon

The theme's default favicon is the ✦ mark. To use your own, put `favicon.ico`, `favicon.svg` or `favicon.png` in your site's `static/` folder.

## Deploying

The theme works from the site root or from a sub-path. Set `baseURL` in `hugo.toml` to your live address.

- **GitHub Pages:** in the build workflow, use Hugo 0.128.0 or newer, and build with `hugo --minify --baseURL "${{ steps.pages.outputs.base_url }}/"` (the official Hugo workflow does this).
- **Cloudflare Pages:** build command `hugo`, output folder `public`, and an environment variable `HUGO_VERSION` set to the version you want (0.128.0 or newer). For preview builds, `hugo --baseURL "$CF_PAGES_URL"` keeps links working.

CSS and JavaScript files get a fingerprint in their file name, so visitors always get the latest version after you update the theme.

## Customising

The colours, fonts and spacing are CSS variables at the top of `assets/css/style.css`. To change them without editing the theme, copy that file to `assets/css/style.css` in your own site; Hugo uses your copy first.

## Version history

- **Almanac_v1e**: first complete release: base theme, three home styles, Library, SEO and analytics.
