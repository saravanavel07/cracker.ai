# Cracker AI — Data Science Plugin

A local-first, browser-based Data Science Plugin interface.

## Features

- CSV and JSON dataset upload
- Dataset profiler
- Missing-value and duplicate scan
- Numeric distribution visualization
- Local linear-regression demo
- Plugin manifest generator
- JSON report export
- Searchable data-science tools
- Animated developer console and live activity stream
- Responsive UI
- No backend required

## Requirements

### Runtime
- Any modern browser: Chrome, Edge, Firefox, or Safari
- No Python, Node.js, database, or API key is required to run the current version.

### Packages
The current application uses **zero runtime packages**. It is built with:
- HTML
- CSS
- Vanilla JavaScript
- Browser APIs such as FileReader, Blob, Canvas, and DOM APIs

So you can open `index.html` directly.

## Optional development setup

If you want a local development server and GitHub-friendly workflow, Node.js 20+ can be used with Vite.

Install:

```bash
npm install
```

Run:

```bash
npm run dev
```

Build:

```bash
npm run build
```

Preview:

```bash
npm run preview
```

## GitHub

Create a repository named `cracker-ai-data-science-plugin`, then:

```bash
git init
git add .
git commit -m "Initial Cracker AI Data Science Plugin"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cracker-ai-data-science-plugin.git
git push -u origin main
```

## GitHub Pages

Because the app is a static browser application, it can be hosted with GitHub Pages without a backend.

## Project structure

```text
cracker-ai-data-science-plugin/
├── index.html
├── package.json
├── .gitignore
├── LICENSE
└── README.md
```

## Privacy

Dataset processing in the current implementation happens in the browser. The application does not require a server or API key for its included features.
