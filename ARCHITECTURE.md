# Architecture: Barcelona Games (old site, redirect)

## Overview

Three files served by GitHub Pages. `index.html` and `404.html` are the same page: a meta refresh plus a short script that sends the visitor to https://barcelonagames.github.io/, keeping the rest of the path. There is no application code on `main`.

## Stack

| Layer | Choice | Notes |
|---|---|---|
| Frontend | One static HTML page (twice) | |
| Backend / API | None | |
| Data | None | |
| Hosting / deploy | GitHub Pages | Project site at `/barcelona-games/` |
| External services | None | |

## Layout

```
index.html   redirect page for the site root
404.html     the same page, served for any other old path
.nojekyll    tells GitHub Pages to serve files as they are
```

## Key flows

1. A visitor opens an old link under `/barcelona-games/`.
2. GitHub Pages serves `index.html`, or `404.html` if the path no longer exists.
3. The script replaces the location with `https://barcelonagames.github.io/` plus the path with `/barcelona-games/` removed. The meta refresh and a visible link are the fallbacks.

## Data model

None.

## Environments and deployment

GitHub Pages from `main`. No environment variables. Pages settings are not stored in the repo.

## Decisions worth knowing

- 2026-05-20: the site moved to https://barcelonagames.github.io/ and this repo was reduced to a redirect (commit 3b607dd).
- Before that commit the repo held build output only: a Next.js static export (`_next/`, page folders, images and videos) pushed by a deploy identity, first commit 2026-05-06. The source that produced it was never in this repo. Where that source lives is Unknown: confirm with owner.
- The old build is still in git history (last version at commit 227ff4b). That is why the repo is about 35 MB although `main` holds three small files.
