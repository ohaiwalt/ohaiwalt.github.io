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

The build stops with a message if a post has no date, or if it links to a page or image on this site that doesn't exist. The live site stays as it was until that's fixed.

## Upkeep

There is no theme or package to update. The layouts are in `layouts/`, the styles are in `assets/css/main.css`, and the published site is always built with the Hugo version pinned in `.github/workflows/publish.yml`. A newer Hugo changes nothing until you change that number and its checksum. Every quarter, Dependabot may open one pull request to update the GitHub Actions steps; merge it when its build passes.

## One-time GitHub setup

1. **Settings > Pages > Source**: choose **GitHub Actions**. Check that the custom domain on that page is still `ohaiwalt.com`, because publishing this way ignores `static/CNAME`.
2. **Settings > Environments > github-pages**: allow deployments from the `source` branch.
3. **Settings > General > Default branch**: switch to `source`.

The old `master` branch holds the last hand-published build and is no longer used.
