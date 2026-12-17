# runningit.se

Hugo site, theme `hugo-coder` (git submodule). Deployed to GitHub Pages by `.github/workflows/pages.yml` on push to `master`.

```sh
git submodule update --init
hugo server            # local preview
hugo new content/posts/my-post.md
```

Needs Hugo extended (version pinned in the workflow).
