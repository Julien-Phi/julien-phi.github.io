# Julien Philippe – personal website

Trilingual website (English, Spanish, French) built with [Hugo](https://gohugo.io/) and [Hugo Blox Kit](https://github.com/HugoBlox/kit), deployed on GitHub Pages at https://julien-phi.github.io/.

## Where things are

| What | File or folder |
| --- | --- |
| Profile, biography, education, experience, skills, languages (English, shared by all languages) | `data/authors/me.yaml` |
| Spanish and French translations of the profile | `data/es/authors/me.yaml`, `data/fr/authors/me.yaml` |
| Profile photo | `assets/media/authors/me.jpg` |
| Pages in each language (home, research, teaching, experience, services) | `content/en/`, `content/es/`, `content/fr/` |
| DPU portfolio (full text in Spanish, summaries in English and French) | `content/es/teaching/dpu/index.md`, `content/en/teaching/dpu/index.md`, `content/fr/teaching/dpu/index.md` |
| Publications (one folder per publication, shared by the three languages) | `content/shared/publications/` |
| Menus and language names | `config/_default/languages.yaml` |
| Site name, colours, contact, footer | `config/_default/params.yaml` |

A page has the same path in each language folder (for example `content/en/services.md` and `content/es/services.md`); Hugo links them so the language switcher goes from one to the other.

## Adding a publication

Copy one folder in `content/shared/publications/`, rename it, and edit `index.md` (title, authors with `me` for yourself, date, `publication_types`, `publication.name`, DOI). Set `featured: true` to show it on the home page.

## Preview on your computer

Requires Hugo extended 0.162, Go and Node.js with pnpm.

```bash
pnpm install
hugo server
```

Then open http://localhost:1313/.

## Publishing

Every push to the `main` branch builds and deploys the site with GitHub Actions (`.github/workflows/deploy.yml`). In the repository settings, **Pages → Source** must be set to **GitHub Actions**.

## Local changes to the theme

`layouts/_partials/functions/build_links.html` overrides the theme file of the same name to fix a build error ("assignment to entry in nil map") on publication pages. Remove it once the theme is updated and the site builds without it.

`layouts/_partials/hbx/blocks/focus-areas/block.html` is a copy of the theme's research-areas block with a two-column grid (the four research themes fit in 2 × 2 instead of 3 + 1).

`layouts/_partials/components/language-chooser.html` is a copy of the theme's language button whose accessible name now starts with the visible language name (WCAG 2.5.3 "Label in Name", flagged by the axe accessibility checker).

The template's weekly upgrade workflow (`.github/workflows/upgrade.yml`) was removed: it would open automatic pull requests that could overwrite the local theme fixes above. To upgrade Hugo Blox later, update `go.mod`, rebuild locally and check the three overrides still apply.
