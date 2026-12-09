# Media Horizons Lab website

Source for **https://mediahorizons.github.io/**, the site and blog of the Media Horizons Lab at the University of Florida College of Journalism and Communications.

Built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme. Deployed to GitHub Pages with GitHub Actions.

---

## How it works

- Every push to `main` triggers `.github/workflows/hugo.yaml`, which builds the site and deploys it to GitHub Pages.
- Nothing in `public/` is committed. GitHub builds the site fresh on every deploy.
- The workflow pins its own Hugo version. Your local Hugo version can differ, so if something renders differently in production, check the `HUGO_VERSION` in the workflow file first.

## First-time setup on a new machine

The theme is a git submodule, so clone with `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/mediahorizons/mediahorizons.github.io.git
cd mediahorizons.github.io
```

If you already cloned without it, `themes/PaperMod` will be empty. Fix it with:

```bash
git submodule update --init --recursive
```

Install Hugo (extended edition) with `brew install hugo`.

## Writing a post

Drafts live in `content/posts/drafts/`. **That folder is in `.gitignore`**, so nothing in it is ever committed or pushed to the public repo. Back up drafts some other way if you care about them.

Create a new draft:

```bash
hugo new content posts/drafts/my-post-slug.md
```

New posts start with `draft = true` (from `archetypes/default.md`).

## Previewing locally

```bash
hugo server -D
```

- Open http://localhost:1313/.
- `-D` includes drafts. Without it, you see what the live site will show.
- The server reloads as you save.
- Drafts appear at `/posts/drafts/<slug>/` locally. That URL changes when the post is published.

Before publishing, run once **without** `-D` to check the post appears as expected:

```bash
hugo server
```

## Publishing a post

1. **Move** the file out of the drafts folder. Don't copy it.
   ```bash
   mv content/posts/drafts/my-post-slug.md content/posts/
   ```
   (Or just drag it in Finder.)
2. In the front matter, set `draft = false`. Check the `date` too. Hugo won't publish posts dated in the future by default.
3. Preview with `hugo server` (no `-D`).
4. Commit and push:
   ```bash
   git add content/posts/my-post-slug.md
   git commit -m "Publish: my post title"
   git push
   ```
5. Watch the **Actions** tab on GitHub. The site updates when the run turns green, usually in a minute or two.

## Things to remember

- **Everything committed is public**, including file history. Only commit posts you're ready to publish.
- **Check `git status` before `git add .`** to make sure nothing unexpected is staged.
- **Don't commit `public/`.** It's in `.gitignore`. If it ever shows up in `git status`, something is wrong.
- **Never edit files inside `themes/PaperMod/`.** Changes there get lost on theme updates. To override a theme template, copy it to the same path under the root `layouts/` folder and edit the copy. Custom CSS goes in `assets/css/extended/`.
- **Site settings** (title, menus, PaperMod options) live in `hugo.toml`.

## Updating the theme

```bash
git submodule update --remote --merge themes/PaperMod
hugo server            # check nothing broke
git add themes/PaperMod
git commit -m "Update PaperMod theme"
git push
```

## Upgrading Hugo

Keep your local Hugo and the workflow's Hugo on the **same version** so local previews match the live site.

1. Upgrade locally and note the new version:
   ```bash
   brew upgrade hugo
   hugo version
   ```
2. Preview to make sure nothing broke:
   ```bash
   hugo server -D
   ```
3. Set `HUGO_VERSION` in `.github/workflows/hugo.yaml` to the same number (e.g. `0.172.0`, without the `v`).
4. Commit and push:
   ```bash
   git add .github/workflows/hugo.yaml
   git commit -m "Upgrade Hugo to 0.172.0"
   git push
   ```
5. Confirm the **Actions** run passes. The "Log tool versions" step shows which Hugo version it used.

Check the [Hugo release notes](https://github.com/gohugoio/hugo/releases) for breaking changes before big jumps. If you update PaperMod at the same time, do one at a time so you know which change broke things.

The other pinned versions (`DART_SASS_VERSION`, `GO_VERSION`, `NODE_VERSION`) rarely matter for this site and can be left alone.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Action fails at checkout | Submodule problem. Check that `.gitmodules` lists only `themes/PaperMod`. |
| Site builds but is unstyled | `baseURL` or theme not loading. Check that `theme = 'PaperMod'` is in `hugo.toml` and the submodule is committed. |
| Post missing on live site | Still `draft = true`, dated in the future, or still in the drafts folder. |
| Works locally, not in production | Hugo version mismatch between your machine and the workflow. |
| Deploy step fails with a permissions error | **Settings → Pages → Source** must be set to **GitHub Actions**. |

## References

- Hugo docs: https://gohugo.io/documentation/
- Deploy to GitHub Pages: https://gohugo.io/host-and-deploy/deploy-to-github-pages/
- PaperMod wiki: https://github.com/adityatelange/hugo-PaperMod/wiki
