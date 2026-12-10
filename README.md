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

## Adding a media item (article, interview, video)

1. On github.com, open `content/shared/media/ejemplo-entrevista/index.md` and copy its content.
2. Click **Add file → Create new file** and name it `content/shared/media/<short-name>/index.md`, for example `content/shared/media/2026-09-microchip-el-dia/index.md` (the `/` creates the folder).
3. Paste, fill in the title, date, summary, link and tag, and **delete the line `draft: true`**. Click **Commit changes**.
4. The first time only: in `config/_default/languages.yaml`, remove `# ` at the start of the three commented *Media / Medios / Médias* lines in each language so the menu shows the page.

Optional: add a picture named `featured.jpg` in the item's folder (use only your own photos or images you are allowed to reuse). For a YouTube interview, you can also write the item as a page instead of an external link: remove `external_link` and put `{{< youtube VIDEO_ID >}}` below the second `---`.

## Writing a reflection (short article)

Same steps as a media item, with the template `content/shared/reflections/ejemplo-reflexion/index.md`: copy it to `content/shared/reflections/<short-name>/index.md`, write your text under the second `---`, and delete `draft: true`. The first time, uncomment the three *Reflections / Reflexiones / Réflexions* menu lines in `config/_default/languages.yaml`.

## Visual editor (optional): Pages CMS

The file `.pages.yml` configures [Pages CMS](https://app.pagescms.org), a free editor with forms for media items, reflections and publications. Sign in there with your GitHub account, allow it to access this repository, and use the forms; each save is a commit, and the site rebuilds as usual. The other pages (home, portfolios, services) are better edited on GitHub with the pencil icon, because they contain blocks and tables. The two templates (`ejemplo-entrevista`, `ejemplo-reflexion`) appear in the editor as drafts: leave them as they are.

## Embedding a Genially presentation

In any Markdown page, add one line where the presentation should appear:

```
{{< genially id="CODE" title="Short description for screen readers" >}}
```

`CODE` is the end of the Genially view link (`https://view.genially.com/CODE`). The presentation must be published as public in Genially.

## Training portfolios

Each training has its own folder and is never mixed with the others:

- DPU (Diplomado en Pedagogía Universitaria): `content/*/teaching/dpu/` – evidence PDFs in `content/es/teaching/dpu/`
- DUA micro-credential: `content/*/teaching/dua/` – evidence PDFs in `content/es/teaching/dua/`
- IGIP/PCEII certification (in progress): `content/*/teaching/igip/` – evidence PDFs in `content/es/teaching/igip/` (co-authors' names replaced by "Docente A/B/C")

Course documents used by several portfolios (Práctica 1, case study, project) are in `static/docs/curso-iel222/` and are linked as `/docs/curso-iel222/<file>.pdf`.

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
