# omar-araboghli.github.io

Personal site at <https://omar-araboghli.github.io/> — built with [Hugo](https://gohugo.io)
(extended) and the [hugo-profile](https://github.com/gurusabarish/hugo-profile) theme,
deployed to GitHub Pages.

Content lives in:
- `hugo.yaml` — almost everything visible on the homepage (hero / about /
  experience / education / projects / contact). Search for `TODO:` to find
  every placeholder.
- `content/blogs/*.md` — blog posts (Markdown).
- `static/files/resume.pdf` — drop your CV here; the hero "Resume" button
  links to it.
- `static/images/` — `me.png`, `hero.svg`, and `projects/*` (replace the
  placeholders).

---

## How to run locally

One-time setup:

```bash
brew install hugo go
```

Then from this directory:

```bash
hugo server -D
```

- Open <http://localhost:1313>.
- `-D` includes drafts.
- Edits to `hugo.yaml`, `content/`, `static/` hot-reload in the browser.

Production build (the same one CI runs) — outputs to `public/`:

```bash
hugo --minify
```

To pull theme updates:

```bash
hugo mod get -u github.com/gurusabarish/hugo-profile
hugo mod tidy
```

---

## How to deploy changes

Deployment is automatic. `.github/workflows/hugo.yaml` builds with
`hugo --minify` and publishes via `actions/deploy-pages` on every push to
`main`.

```bash
git add -A
git commit -m "Update <thing>"
git push
```

Then watch the **Actions** tab on GitHub — the workflow's "deploy" step prints
the live URL. First deploy needs a one-time setting on GitHub:
**Settings → Pages → Source = GitHub Actions**.

To trigger a deploy without pushing code (e.g. after editing a GitHub Pages
setting), open the workflow in **Actions → Deploy Hugo site to Pages → Run
workflow**.

### Git identity for this repo

This repo uses a **local** git identity to keep work credentials out of
personal commits:

```bash
git config --local user.name  "Omar Arab Oghli"
git config --local user.email "omar.araboghli@outlook.com"
```

Verify before pushing: `git log -1 --pretty=full` should show the personal
identity, not the global one.

---

## How to change the domain name later

Whatever you do, **do not** rename the repo without changing the URL — the
repo name `omar-araboghli.github.io` is what makes this a "user site" served
at the root.

### Option A — keep `omar-araboghli.github.io` (no change)

Nothing to do. The current `hugo.yaml` has
`baseURL: "https://omar-araboghli.github.io/"`. The CI workflow also passes
`--baseURL ${{ steps.pages.outputs.base_url }}/` at build time, so it would
self-correct even if you forgot.

### Option B — use a custom domain (e.g. `omar.dev`)

1. Buy the domain at any registrar.
2. **DNS — at your registrar**, add records pointing to GitHub Pages:
   - **Apex domain** (`omar.dev`): four `A` records pointing at
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
     and four `AAAA` records (`2606:50c0:8000::153`, `…8001::153`, `…8002::153`,
     `…8003::153`).
   - **Or `www.omar.dev`**: a single `CNAME` record pointing at
     `omar-araboghli.github.io`.
3. **GitHub** — repo **Settings → Pages → Custom domain** → enter your domain
   and save. GitHub writes a `CNAME` file into the deployed site and fetches
   a Let's Encrypt cert. Tick **Enforce HTTPS** once it's available (can take
   a few minutes after DNS propagates).
4. **Hugo** — set `baseURL` in `hugo.yaml` to the new domain
   (e.g. `https://omar.dev/`). Commit and push.
5. **Persist the `CNAME` file** so future deploys don't blow it away. The
   simplest way: add `static/CNAME` containing the bare domain (no scheme,
   no trailing slash):

   ```bash
   echo "omar.dev" > static/CNAME
   git add static/CNAME hugo.yaml
   git commit -m "Switch to custom domain omar.dev"
   git push
   ```

   Hugo copies `static/CNAME` → `public/CNAME` on every build.

### Option C — switch to a different `<new-name>.github.io` user site

This means moving to a different GitHub account. Easiest path:

1. Create the new repo `<new-name>/<new-name>.github.io` on GitHub.
2. Update `baseURL` in `hugo.yaml` to `https://<new-name>.github.io/`.
3. Update the Hugo module path (only matters if you publish the project as
   a Go module; otherwise leave it):

   ```bash
   hugo mod init github.com/<new-name>/<new-name>.github.io
   ```
4. Add the new git remote and push:

   ```bash
   git remote set-url origin git@github.com:<new-name>/<new-name>.github.io.git
   git push -u origin main
   ```
5. On the new repo: **Settings → Pages → Source = GitHub Actions**.

---

## Where each piece of content lives

| What you want to change | File |
|---|---|
| Name, tagline, bio, skills | `hugo.yaml` → `params.hero` / `params.about` |
| Work experience entries | `hugo.yaml` → `params.experience.items` |
| Education entries | `hugo.yaml` → `params.education.items` |
| Projects / portfolio grid | `hugo.yaml` → `params.projects.items` |
| Contact email + button | `hugo.yaml` → `params.contact` |
| Social links (hero & footer) | `params.hero.socialLinks`, `params.footer.socialNetworks` |
| New blog post | `hugo new content blogs/your-slug.md` |
| Resume PDF (linked from hero "Resume" button) | `static/files/resume.pdf` |
| Profile / hero images | `static/images/me.png`, `static/images/hero.svg` |
| Project images | `static/images/projects/*` |

## Customising HTML / CSS

Hugo's lookup order picks the project root over the theme. To override:

- **HTML / Layouts** — copy a partial from the theme module into `layouts/`
  at the same relative path, then edit. To get the theme files locally for
  reference: `hugo mod vendor` (creates `_vendor/`).
- **CSS / SCSS** — drop overrides into `assets/scss/` (theme exposes a custom
  SCSS hook).
- **Colours / fonts** — change `params.theme`, `params.font`, and the
  commented `params.color` block in `hugo.yaml` first; most knobs live there
  before you ever need to touch SCSS.
