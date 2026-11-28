# blog.tektelic.lv

Blog for [https://tektelic.lv](https://tektelic.lv), operated by 0g Baltics SIA. Static Jekyll site built natively by GitHub Pages (no workflow, no build step to maintain). Content language: `lv`.

The main site (https://tektelic.lv) is hosted elsewhere and is not part of this repository.

## Launch switch

`_config.yml` → `launched: false`

- `false` (current): every page has `<meta name="robots" content="noindex, nofollow">` and `robots.txt` says `Disallow: /`.
- `true`: pages become indexable, `robots.txt` allows crawling and advertises `sitemap.xml`.

Launching is a one-line change: set `launched: true` and commit. Do this only once publication is approved.

## Add an article

Create one Markdown file in `_posts/` named `YYYY-MM-DD-your-slug.md`. The file-name slug becomes the URL: `https://blog.tektelic.lv/your-slug/`.

```markdown
---
layout: post
title: "Article title (max ~60 characters for search results)"
description: "One or two sentences (max ~155 characters) used in the listing, meta description and social cards."
date: 2026-12-01 09:00:00 +0200
slug: your-slug
lang: lv
image: /assets/img/posts/your-slug.jpg   # optional, 1200x630 recommended; full URLs also work
image_alt: "Describe the image"          # optional
---

Article body in Markdown.

## A subheading

Text, lists, tables, images …
```

Notes:

- `date` in the future → the article is **not published** until that date is reached and the site is rebuilt (set `future: true` in `_config.yml` to override). Use this to schedule.
- Put images in `assets/img/posts/`.
- `layout: post` automatically adds the back link, canonical URL, Open Graph / Twitter tags, JSON-LD `BlogPosting`, and the call-to-action box linking to the contact page of the main site.
- The index, `sitemap.xml` and `feed.xml` (Atom) update automatically.
- Commit to `main`; GitHub Pages rebuilds in about a minute (see the *Actions* tab → "pages build and deployment").

## Customise

All site-wide text (menu, footer, call-to-action, labels) lives in `_config.yml`. Layouts are in `_layouts/` and `_includes/`; styling in `assets/css/style.css` (self-hosted Raleway font, no third-party requests).

## Local preview (optional)

```bash
gem install bundler jekyll
jekyll serve   # http://127.0.0.1:4000
```

## DNS

`blog` CNAME → `0gronan.github.io`. The `CNAME` file in this repo holds the custom domain; do not delete it.
