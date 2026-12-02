# y-veys.github.io

Personal website, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme.

- Bio: `_pages/about.md`
- Projects: one file per project in `_projects/`
- Publications: `_bibliography/papers.bib`
- Social links: `_data/socials.yml`
- Photo: `assets/img/prof_pic.jpg`

Preview locally (Ruby from Homebrew, gems in `vendor/bundle`):

```bash
LANG=en_US.UTF-8 PATH=/opt/homebrew/opt/ruby/bin:/opt/homebrew/bin:$PATH bundle exec jekyll serve --port 4001
```

Deploys to GitHub Pages through `.github/workflows/deploy.yml` on every push to `main`.
