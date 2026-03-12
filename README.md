# SLDS2 Starter Kit — Guided Config

A template repository for building prototypes and guided configuration UIs with [Salesforce Lightning Design System (SLDS) 2](https://www.lightningdesignsystem.com/). Uses Nunjucks for templates, Gulp for builds, and includes sample views and styles to get started quickly.

## Use this template

1. Click **Use this template** → **Create a new repository** on GitHub.
2. Clone your new repo and install dependencies (see [Getting started](#getting-started) below).

> **Note:** To allow others to use this repo as a template, enable **Template repository** in **Settings** → **General** on GitHub.

## Prerequisites

- **Node.js** ^12.0.0
- **npm** ^6.0.0

## Getting started

```bash
# Install dependencies
npm install

# Build assets and run dev server (with live reload)
npm run dev
```

Then open the URL shown in the terminal (e.g. `http://localhost:3000`).

### Other scripts

| Command | Description |
|--------|-------------|
| `npm run dev` | Build and watch; serves site with live reload |
| `npm run prestart` | Build then start server (for production-style run) |
| `npm run test` | Run Gulp (build) |
| `npm run lint:js` | Run ESLint |
| `npm run lint:css` | Run Stylelint on `src/styles/**/*.scss` |

## Project structure

| Path | Purpose |
|------|--------|
| `src/views/` | Nunjucks HTML templates and page data |
| `src/styles/` | SCSS (SLDS + custom); compiled to `dist/styles/` |
| `src/assets/` | Static assets (e.g. icons); copied to `dist/assets/` |
| `src/scripts/` | JavaScript (if any) |
| `dist/` | Built output (generated; not committed) |

## Customization

- **Views:** Edit or add templates in `src/views/`; use `_template.html` as the base layout.
- **Styles:** Add or modify SCSS in `src/styles/` (e.g. `gc.scss`, `slds2_agentic.scss`); they are built with the SLDS pipeline.
- **Data:** Use JSON in `src/views/data/` and reference it in Nunjucks for dynamic content.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. Please open an issue or pull request for bugs and improvements.

## License

BSD-3-Clause. See [LICENSE](LICENSE).
