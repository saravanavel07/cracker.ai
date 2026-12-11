<div align="center">
  <img src="assets/cracker-ai-logo.svg" alt="Cracker AI logo" width="104">
  <h1>Cracker AI</h1>
  <p><strong>A local-first data science workbench that runs in your browser.</strong></p>
  <p>Explore, clean, visualize, and experiment with CSV and JSON datasets — no backend or API key required.</p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Privacy-Browser--only-ff1493?style=for-the-badge" alt="Browser-only processing">
  <img src="https://img.shields.io/badge/License-MIT-8e145f?style=for-the-badge" alt="MIT License">
</p>

## What it does

Cracker AI is a lightweight, single-page data workbench. Load a dataset and inspect it locally with tools for:

- **Dataset profiling** — review rows, columns, inferred types, missing values, and unique values.
- **Data cleaning** — identify missing cells and duplicate rows.
- **Visual exploration** — view numeric distributions in the dashboard.
- **ML experiments** — try a simple in-browser linear regression demo.
- **Plugin generation** — create and download a plugin manifest as JSON.
- **Report export** — download a JSON summary of the current dataset.

The interface includes a live particle background, subtle animated grid and glow effects, pulsing status indicators, and animated chart bars. The plug mark above is the same original logo used in the app.

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,vite&perline=4" alt="HTML, CSS, JavaScript, and Vite" height="88">
</p>

| Technology | Usage |
| --- | --- |
| HTML5 | Application structure |
| CSS3 | Responsive dashboard, styling, and animations |
| Vanilla JavaScript | Data tools and interactive behavior |
| Vite | Local development server and production build |
| Browser File APIs | Local CSV/JSON file loading and downloads |

## Run locally

The app is static and can be opened directly by opening `index.html` in a browser. For the Vite development server:

```bash
git clone https://github.com/saravanavel07/cracker.ai.git
cd cracker.ai
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

## Available scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run preview  # Preview the production build locally
```

## Privacy

Dataset processing happens in your browser. The app does not require a server, database, or API key, and uploaded data is not sent to a backend.

## License

Released under the [MIT License](LICENSE).
