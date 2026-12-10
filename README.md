# joanbarros.me

Personal site of Joan Barros, built with [Astro](https://astro.build) and
deployed to GitHub Pages at <https://joanbarros.me>.

## Editing content

- `src/data/profile.ts` holds the name, headline, intro, strengths,
  technologies, languages and links.
- `src/data/timeline.yaml` holds jobs and education. The home page timeline
  and the `/resume/` page both read from it. Dates are `YYYY-MM` or `YYYY`.
  Leave out `end` for a current role.
- `src/assets/me.jpg` is the portrait. It appears only on the `/about/` page.
- Logos live in `src/assets/timeline/`. Reference them from the YAML with a
  relative path such as `../assets/timeline/kore.png`.

## Writing a blog post

Add a Markdown file to `src/content/blog/`. The file name becomes the URL, so
`my-first-post.md` is published at `/blog/my-first-post/`. Each post starts
with this front matter:

```md
---
title: My first post
description: One sentence for the blog list, the feed and link previews.
date: 2026-12-10
draft: true # optional; drafts show in `npm run dev` only
---
```

Published posts appear on `/blog/`, in the latest posts on the home page, and
in the RSS feed at `/rss.xml`.

## Development

```sh
npm install
npm run dev      # local dev server at http://localhost:4321
npm run build    # type-check and build to dist/
npm run preview  # serve the built site
```

## Deployment

Every push to `master` runs `.github/workflows/deploy.yml`, which builds the
site and publishes it to GitHub Pages. The repository's Pages source must be
set to **GitHub Actions** (Settings → Pages → Build and deployment).
The custom domain comes from `public/CNAME`.
