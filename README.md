# DBLab · Soongsil University — Website

Website of DBLab (Prof. Dong-Joo Park), School of Computer Science and
Engineering, Soongsil University. Static site, English at `/…` and Korean at `/ko/…`,
served at <https://db.ssu.ac.kr> from the lab server (see [Deploy](#deploy)).

Built with [Astro 5](https://astro.build), [Tailwind CSS 4](https://tailwindcss.com),
and [DaisyUI 5](https://daisyui.com). The only client-side script is the small
light/dark toggle in `src/layouts/Base.astro`; the site starts in the light
theme and remembers a visitor's choice.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # into dist/
```

## Deploy

Pushing to `main` does **not** update the live site. db.ssu.ac.kr is served by
Caddy on the lab server from `/srv/www/db`, so a deploy is a build plus a copy.
You need SSH access to the lab server (ask the lab admin); the commands below
assume a host alias `dblab` in your `~/.ssh/config`.

```bash
git pull                  # start from the latest main: the copy replaces the whole site
npm ci                    # after a pull that changed package-lock.json
npm run build             # astro build + scripts/postbuild.mjs (do not skip postbuild)
ssh dblab 'cp -a /srv/www/db ~/site_backup_db_$(date +%Y%m%d)'   # backup
rsync -a --delete dist/ dblab:/srv/www/db/
```

Then open the changed pages on <https://db.ssu.ac.kr>. To roll back, copy the
backup folder into `/srv/www/db/` the same way.

- The server folder belongs to the login account, so deploying needs no `sudo`.
- Caching (set in `/etc/caddy/Caddyfile`, which needs `sudo`): pages are sent
  with `Cache-Control: no-cache`, so visitors see updates right away; files in
  `/_astro/` have hashed names and are cached for a year. A trailing slash
  (`/publications/`) redirects to `/publications`.
- `.github/workflows/deploy.yml` still publishes to GitHub Pages on every push,
  but `ssu-database-lab.github.io/dblab-website` only redirects to db.ssu.ac.kr,
  so that run has no visible effect.

## Where to edit

| What | File |
| --- | --- |
| Page text (headings, intro, footer address) | `src/i18n/en.ts` and `src/i18n/ko.ts` |
| Professor | `src/data/members.json` (`professor`), courses in `src/data/courses.json` |
| Students, alumni | `src/data/members.json` (`current`), `src/data/alumni.json` |
| Research areas, figures | `src/data/research.ts`, `public/assets/research/` |
| Datasets & code, projects | `src/data/software.json`, `src/data/projects.json` |
| Papers | `src/data/publications.bib` (see the comment at its top) |
| Patents | `src/data/patents.json` |
| Gallery | events in `src/data/gallery.json`; photos in `src/assets/gallery/<event id>/` |
| News on the home page | `src/data/news.json` (newest six are shown) |
| Colors, fonts, glass style | `src/styles/site.css` (DaisyUI theme, `.glass`) |

Gallery photos are found automatically: put `.jpg`, `.png`, or `.webp` files
(lowercase extensions) in a folder named after the event `id`, e.g.
`src/assets/gallery/kcc2025/`. Smaller copies for phones are generated at build
time. Events without photos show empty slots.

`en.ts` and `ko.ts` must have the same keys. The editor marks a missing key in
`ko.ts`, and `npm run build` stops with `i18n: ko.ts lacks …` if they differ.
Data files carry both languages in `_en` / `_kr` fields; papers are listed once,
under their original titles.

To add a paper, copy its BibTeX from DBLP or Google Scholar into
`publications.bib`. LaTeX in the export (`{\"u}`, `Sang{-}Won`, `\&`, `--`) is
converted for display by `src/bib.ts`.

## Layout

```text
src/
├── pages/
│   ├── [...lang]/   one file per page; each builds /page and /ko/page
│   └── 404.astro
├── i18n/            en.ts, ko.ts (UI text), index.ts (helpers, nav, langPaths)
├── data/            content (publications.bib, JSON, research.ts)
├── assets/gallery/  gallery photos, one folder per event
├── layouts/         Base.astro: head, header, footer
├── bib.ts           BibTeX reader for publications.bib
├── format.ts        author lists, dates
└── styles/          site.css
```

Old URLs (`/people`, `/alumni`, `/news`, `/software`, `/join`, and the old
member detail pages) redirect to their new pages; see `astro.config.mjs`.
`scripts/postbuild.mjs` copies `X.html` to `X/index.html` where a route and a
directory share a name, so every host serves them.

The previous design (2026-07 to 2026-11) is kept in `_obsolete/site_v1/`.
