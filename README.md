# Looni Lab website

Source for [looni-lab.github.io](https://looni-lab.github.io), built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template. GitHub Pages serves the `gh-pages` branch, which holds the built site.

To publish a change: commit it to `main`, then run `bin/deploy` (builds the site and pushes `_site` to `gh-pages`). To build on every push instead, add `ci/deploy.yml` as `.github/workflows/deploy.yml` (this needs a GitHub login with the `workflow` permission).

## Adding things

| To add | Edit |
| --- | --- |
| A person, or move someone to alumni | `_data/people.yml` |
| A project (with a video or image) | `_data/projects.yml`; media in `assets/video/projects/` (mp4) and `assets/img/projects/` (960x600 jpg) |
| A project on the home page grid | set `theater: <position>` on the project in `_data/projects.yml` |
| A paper | `_bibliography/papers.bib` (preview images in `assets/img/publication_preview/`) |
| A blog post, demo or release | a file in `_posts/` named `YYYY-MM-DD-title.md`; set `redirect:` to link out to a post on your site, or write the post in the file |
| A news item | a file in `_news/` named `YYYY-MM-DD-n.md` |

Keep videos short (5 to 12 seconds), muted, H.264 mp4 at 960x600, under about 400 KB. They play only while on screen.

## Building locally

Needs Ruby 3.3 and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Template

Layouts come from the `al_folio_core` gem. Lab-specific pieces: `_includes/lab_*.liquid`, `_sass/_looni.scss`, `assets/css/main.scss` (lab colors), and the pages in `_pages/`. The al-folio license is in `LICENSE`.
