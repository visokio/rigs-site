# Visokio Rigs

The source of the one-page site for Visokio's rigs: cloud rigs (open-weight AI models on GPUs rented by the minute in your own cloud account) and local rigs (the same models on a Mac). Published with GitHub Pages at https://visokio.github.io/rigs-site/.

- **The page** is `index.html`, in the layout `_layouts/default.html`; the changelog at its foot is `_data/changelog.yml`, newest first. Images are in `assets/img/`.
- **Preview locally:** `jekyll serve --baseurl /rigs-site`, then open http://127.0.0.1:4000/rigs-site/ (Jekyll 3.10, as GitHub Pages uses; no plugins or Gemfile needed).
- **Deploy:** every push to `main` builds and publishes the site through `.github/workflows/pages.yml`. In the repository's Settings, under Pages, the source must be set to "GitHub Actions".
- **Changes are reviewed before publishing.** Propose a change as a pull request; a person at Visokio reviews and merges it.
