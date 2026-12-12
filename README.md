# ISPN — Indian Students & Professional Network

Source of the ISPN portal, live at **https://ayushpatel.com/ispn/**.

Designed and developed by Ayush Patel. © Ayush Patel. All rights reserved —
see [LICENSE](LICENSE).

## How it is published

GitHub Pages serves this repository as a *project site*. The account's main
site (`ayush21298.github.io`) owns the `ayushpatel.com` domain, so this
repository is published at `ayushpatel.com/ispn/` automatically on every push
to `main`.

- The repository must stay named **`ispn`** — the name is the URL path, and the
  pages link to `/ispn/...` directly.
- Pages settings: *Deploy from a branch* → `main` → `/ (root)`.
- `robots.txt` lives in the main site repository (crawlers only read the one at
  the domain root). It lists this site's sitemap, `/ispn/sitemap.xml`, which is
  regenerated on every build.

## Layout

| Path | Contents |
|---|---|
| `index.html` | Landing page (`/ispn/`), including the Team section data in its front matter |
| `join/` | Registration preview (`/ispn/join/`) |
| `portal/` | Portal preview (`/ispn/portal/`), kept out of search and the sitemap |
| `assets/` | Stylesheets, scripts, icons, logos and team images |
| `_layouts/ispn.html` | The page shell: meta tags, fonts, header and footer |
| `_includes/ispn/` | Header, footer, icon sprite and the person / organisation cards |
| `_config.yml` | Site address (`url` + `baseurl`) and the sitemap plugin |

## Current state

The portal is a static preview with no backend: profiles and introduction
requests are kept in the visitor's browser storage, the sample profiles are
fictional, and role switching is open. The pages say so.

## Run it locally

With Docker (no local Ruby needed), from the repository root:

```sh
docker run --rm -it -v "$PWD":/site -w /site -p 4000:4000 ruby:3.3 \
  bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000/ispn/.
