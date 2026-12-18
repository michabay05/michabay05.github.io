# Personal site

Hugo + PaperMod (dark only). Deployed to GitHub Pages by `.github/workflows/hugo.yaml`.

## Everyday use

```bash
hugo server -D                        # preview at http://localhost:1313 (includes drafts)
hugo new content posts/my-post.md     # new post (starts as draft: true)
```

Post front matter:

```yaml
title: "Post title"
description: "Subtitle shown under the title in lists and on the post"
date: 2026-12-17
draft: false
```

Math: `$inline$`, `$$display$$`; write a literal dollar as `\$`.

## Where things live

| What | File |
|---|---|
| Site name, intro, menu, settings | `hugo.yaml` |
| Posts | `content/posts/` |
| Projects list | `content/projects.md` (front matter `projects:`) |
| About + contact links | `content/about.md` |
| Style tweaks | `assets/css/extended/custom.css` |
| Code highlighting (Monokai) | `assets/css/includes/chroma-styles.css` |

## First deploy

1. Fill in the placeholders (`Your Name`, `username`, intro, contact links).
2. Create a GitHub repo (`<username>.github.io` to serve at the root) and push.
3. Repo Settings → Pages → Source: **GitHub Actions**.

The theme is a git submodule; clone with `git clone --recurse-submodules`.
