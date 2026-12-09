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

### Description and summary (the "deck")

Set both in every post's front matter. If you skip them, Hugo uses a truncated chunk of the first ~70 words everywhere.

| Field | Where it shows up |
|---|---|
| `description` | Link previews on LinkedIn, Slack, Bluesky, etc. (`og:description`), search results, and as a subtitle under the headline on the post page |
| `summary` | The teaser on the home page and the posts list |

```toml
description = "One-sentence deck, under ~160 characters."
summary = "Teaser for the home page. Can match the description or be a bit longer."
```

Tip: add `description = ''` and `summary = ''` to `archetypes/default.md` so every new post starts with blank fields as a reminder.

### Link preview image

The site-wide default is `static/images/card.jpg` (set with `images` under `[params]` in `hugo.toml`). A post with a `[cover]` image uses that instead.

- Make cards at **2400 × 1260** (2× the standard 1200 × 630) and export JPEG at quality ~90, so they survive LinkedIn's re-compression.
- Keep key content near the center; some apps crop to a square.
- After changing a preview image or description, re-check the URL in [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) to clear its cached copy.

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

## Images

### Per-post images (preferred): page bundles

Make the post a folder with an `index.md`, and put its images alongside it:

```
content/posts/drafts/my-post/
├── index.md
├── newsroom.jpg
└── chart.png
```

Create one with:

```bash
hugo new content posts/drafts/my-post/index.md
```

To publish, move the **whole folder** from `drafts/` up to `content/posts/`.

Reference images by filename:

```markdown
![Students testing a transcription tool in the newsroom](newsroom.jpg)
```

With a caption (PaperMod's `figure` shortcode):

```markdown
{{< figure src="newsroom.jpg" alt="Students testing a transcription tool" caption="Photo: Tyler Dukes" align="center" >}}
```

### Cover image

Shown at the top of the post and on list pages. Put the `[cover]` block **last** in the front matter:

```toml
+++
title = "My post"
date = '2026-12-09'
draft = true

[cover]
  image = "newsroom.jpg"
  alt = "Students testing a transcription tool in the newsroom"
  caption = "Photo: Tyler Dukes"
  relative = true
+++
```

`relative = true` means the image is in the post's own folder.

### Site-wide images

Logos, the default link-preview card, etc. go in `static/images/` and are referenced with a leading slash: `/images/logo.png`. Hugo copies these as-is (no resizing).

### Before committing images

- **Resize first:** ~2000 px wide, JPEG or WebP. Everything committed stays in git history forever.
- **Always write alt text** that describes what's in the image.
- **Filenames:** lowercase, hyphens, no spaces (`newsroom-demo.jpg`). GitHub's servers are case-sensitive even though macOS isn't, so `Photo.JPG` ≠ `photo.jpg` in production.

More: [Hugo page bundles](https://gohugo.io/content-management/page-bundles/) · [PaperMod features](https://github.com/adityatelange/hugo-PaperMod/wiki/Features)

## Things to remember

- **Everything committed is public**, including file history. Only commit posts you're ready to publish.
- **Check `git status` before `git add .`** to make sure nothing unexpected is staged.
- **Don't commit `public/`.** It's in `.gitignore`. If it ever shows up in `git status`, something is wrong.
- **Never edit files inside `themes/PaperMod/`.** Changes there get lost on theme updates. To override a theme template, copy it to the same path under the root `layouts/` folder and edit the copy. Custom CSS goes in `assets/css/extended/`.
- **Site settings** (title, menus, PaperMod options) live in `hugo.toml`.

## PaperMod settings

Most PaperMod options work at two levels:

- **Site-wide default:** set under `[params]` in `hugo.toml`.
- **Per post or page:** set in the file's front matter, which overrides the default.

### Handy front matter options

| Option | What it does |
|---|---|
| `showtoc = true` | Table of contents built from the post's `##` / `###` headings. Best for long posts. |
| `tocopen = true` | Start the table of contents expanded. |
| `hidemeta = true` | Hide date, reading time and author under the title. |
| `ShowReadingTime` | Show estimated reading time. |
| `ShowWordCount` | Show word count. |
| `ShowBreadCrumbs` | Breadcrumb links above the title. |
| `ShowPostNavLinks` | "Older / newer post" links at the bottom of a post. |
| `ShowCodeCopyButtons` | Copy button on code blocks. |
| `disableShare = true` | Hide share buttons on this page. |
| `description = "..."` | Subtitle under the title; also used by search engines and link previews. |
| `author = "..."` | Byline (useful for guest or student posts). |
| `weight = 1` | Pin a post to the top of lists (lower = higher). |
| `canonicalURL = "..."` | Point to the original when cross-posting something published elsewhere. |
| `robotsNoIndex = true` | Keep the page out of search engines. |
| `[cover]` `image`, `alt`, `caption` | Cover image for the post. Always fill in `alt`. |

### Standalone pages (Contact, About, etc.)

Put them at the top level of `content/` (e.g. `content/contact.md`), not in `posts/`, and turn off the blog-style extras:

```toml
+++
title = "Contact"
draft = false
hidemeta = true
ShowBreadCrumbs = false
ShowReadingTime = false
ShowPostNavLinks = false
+++
```

Add the page to the `[menu]` section in `hugo.toml` so it shows up in the navigation.

### Site-wide only (in `hugo.toml` under `[params]`)

- `defaultTheme = "auto"`: follow the reader's light/dark setting.
- `ShowFullTextinRSS = true`: full posts in the RSS feed.
- `DateFormat = "January 2, 2006"`: written using Go's reference date, not `MM/DD/YYYY`.
- `homeInfoParams` and `socialIcons`: intro text and icon links at the top of the home page.
- `images = ["images/card.png"]`: default link-preview image (file goes in `static/images/`).

**TOML gotcha:** plain `key = value` settings must stay at the top of `hugo.toml`, above the first `[section]` header. Anything below a header belongs to that section.

To add a field to every new post automatically, put it in `archetypes/default.md`.

**Full list of options:** [PaperMod wiki: Variables](https://github.com/adityatelange/hugo-PaperMod/wiki/Variables) and [Features](https://github.com/adityatelange/hugo-PaperMod/wiki/Features).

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
