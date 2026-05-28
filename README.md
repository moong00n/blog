# Minimal Tech Blog (Jekyll + Markdown)

A tiny Jekyll blog that uses Markdown posts and deploys directly on GitHub Pages.

## Project structure

- `_config.yml`: site config
- `_layouts/`: page and post templates
- `_posts/`: Markdown blog posts
- `index.html`: homepage with auto-generated post list
- `styles.css`: site styles

## Write a new post

Create a file in `_posts/` using this format:

`YYYY-MM-DD-title.md`

Example: `_posts/2026-06-01-my-new-post.md`

Use front matter at the top:

```md
---
layout: post
title: "My New Post"
description: "One-line summary"
---

Your Markdown content here.
```

## Publish on GitHub Pages

1. Create a GitHub repo.
2. Push this folder to `main`.
3. In GitHub, open `Settings -> Pages`.
4. Under Build and deployment:
   - Source: `Deploy from a branch`
   - Branch: `main` and folder `/ (root)`
5. Save and wait for publish.

## Important config step

`_config.yml` is prefilled for:

- `url: "https://moona00n.github.io"`
- `baseurl: "/minimal-tech-blog"`

If your repository name is different, update only `baseurl`.

If the repo is your user site (`moona00n.github.io`), set:

- `baseurl: ""`
