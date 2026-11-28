# Hey TAG

Static, interactive UI mockup for Hey TAG. It is served directly by GitHub Pages; no package install or build step is required.

## Pages

- Home: `index.html`
- How it works: `HowItWorks.dc.html`
- Marketplace: `Store.dc.html`
- FAQ: `FAQ.dc.html`
- Login, signup, dashboard and agent detail pages are also included.

## Deploy with GitHub Pages

The `main` branch is deployed automatically by `.github/workflows/pages.yml`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. The workflow publishes the repository root, including `_runtime/` (preserved by `.nojekyll`) and `assets/`.

The runtime's sibling-page loader uses relative URLs so its components work at the repository's GitHub Pages project URL. Page and asset links are also relative.

## Preview locally

Serve this directory with any static web server, for example:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/`.
