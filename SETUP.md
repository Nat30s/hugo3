# Almanac site - setup notes

This folder is a complete Hugo site: the Almanac theme (in `themes/almanac`), six sample posts, the Library page and a ready `hugo.toml`.

## Upload

Upload everything in this folder to the root of your GitHub repository (so that `hugo.toml`, `content/`, `static/` and `themes/` sit at the top level).

## Cloudflare Pages settings

- Framework preset: Hugo (or "None")
- Build command: `hugo`
- Build output directory: `public`
- Environment variable: `HUGO_VERSION` = `0.172.0` (Almanac needs 0.128.0 or newer; Cloudflare's default is older)

## Things to change in `hugo.toml`

- `baseURL`: your live address, for example `https://your-project.pages.dev/` or your own domain. Links work without it, but search engines and social cards need it.
- `title` and `[params]` (description, author, and optionally twitter, instagram, email).
- `[params.analytics]` and `[params.verification]`, if you want them (leave empty to switch off).

## Adding posts

Add a file in `content/posts/`, for example `content/posts/my-story.md`. Copy the front matter from any sample post. The Home page, Categories, Tags, Library, search, sitemap and feed all update by themselves when Cloudflare rebuilds.

`content/library.md` is created once and never needs editing.

## Removing the samples

Delete the six files in `content/posts/` and the matching `.svg` files in `static/images/`.

More detail: `themes/almanac/README.md`.
