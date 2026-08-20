# SAS_to_R

Documents supporting CC QHS use of R.

## Publishing a single Quarto HTML page

This repository is set up to work well with a single Quarto page named `index.qmd`
that is rendered to one public file: `/home/runner/work/SAS_to_R/SAS_to_R/docs/index.html`.
That means:

- the published page always keeps the same URL
- each update overwrites the same HTML file
- only the latest copy of the document is public

Once GitHub Pages is enabled for this repository, the public URL will be:

- `https://bruckmd.github.io/SAS_to_R/`

## Recommended workflow

### Option 1: keep the Quarto source private

If your `index.qmd` must stay behind the CC firewall, keep the source in your private
RStudio location and only copy the rendered HTML into this public repository.

1. Render `index.qmd` in RStudio.
2. Copy the rendered `index.html` into `/home/runner/work/SAS_to_R/SAS_to_R/docs/index.html`.
3. Commit and push the updated HTML file to this repository.
4. GitHub Pages will continue serving the same public URL.

This is the safest option if the source document contains internal-only material.

### Option 2: store `index.qmd` in this repository

If the Quarto source can be public, place `index.qmd` in the repository root and render
it from this folder. The included `_quarto.yml` sends the rendered output to `docs/`,
which is the folder GitHub Pages should publish.

In RStudio from this repository:

1. Open `/home/runner/work/SAS_to_R/SAS_to_R/index.qmd`.
2. Click **Render**.
3. Commit and push both the updated source and `/home/runner/work/SAS_to_R/SAS_to_R/docs/index.html`.

## Showing the update date

To keep a visible update date on the page, add this to the YAML header of `index.qmd`:

```yaml
date: last-modified
date-format: "MMMM D, YYYY"
```

That allows the same page URL to show the newest rendered date after each publish.

## GitHub Pages setup

In GitHub:

1. Open **Settings** for `bruckmd/SAS_to_R`.
2. Open **Pages**.
3. Under **Build and deployment**, choose:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`
   - **Folder**: `/docs`
4. Save.

After the first successful publish, GitHub should serve:

- `https://bruckmd.github.io/SAS_to_R/`

## Protecting the published file

Helpful ways to reduce accidental changes:

- Keep the public file in `docs/index.html` only.
- Use branch protection on `main` if you want review before public changes go live.
- If the source must remain private, publish only the rendered HTML and do not copy
  `index.qmd` into this repository.
- Keep a backup copy of the source `index.qmd` in your private CC environment.
- Use small commits with clear messages so you can easily roll back to an earlier page.

## Helpful tips

- Render locally in RStudio first so you can confirm the page before pushing it public.
- Because the site URL stays the same, browser refreshes may briefly show cached content;
  if needed, do a hard refresh after publishing.
- If Quarto creates support folders such as `index_files/`, commit them along with
  `docs/index.html` so the page renders correctly.
- The `.gitignore` in this repository ignores common local Quarto and RStudio working
  files, but not your published output in `docs/`.
