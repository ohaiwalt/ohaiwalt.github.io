# ohaiwalt.com

A [Hugo](https://gohugo.io) site. The source is on the `source` branch.

## Write a post

```sh
hugo new content blog/my-post.md   # starts as a draft
hugo server --buildDrafts          # preview at http://localhost:1313
```

Remove `draft = true` when it is ready, then push to `source`. GitHub Actions builds the site and publishes it.

You can also write without installing anything: on GitHub, add a Markdown file to `content/blog/` on the `source` branch, starting with

```toml
+++
title = "My post"
date = 2026-01-31T09:00:00-05:00
+++
```

## Upkeep

There is no theme or package to update. The layouts are in `layouts/`, the styles are in `assets/css/main.css`, and the published site is always built with the Hugo version pinned in `.github/workflows/publish.yml`. A newer Hugo changes nothing until you change that number and its checksum.

## One-time GitHub setup

1. **Settings > Pages > Source**: choose **GitHub Actions**.
2. **Settings > Environments > github-pages**: allow deployments from the `source` branch.

The old `master` branch holds the last hand-published build and is no longer used.
