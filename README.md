# Cracker AI

Cracker AI is a local-first, browser-based data science plugin designed for quick dataset exploration, cleaning, visualization, and lightweight machine learning experimentation. It runs directly in the browser, so you can upload a CSV or JSON file and start analyzing without needing a backend, database, or API key.

This project is built as a simple, interactive dashboard that feels like a desktop-style data workbench while staying fast, portable, and open source.

## Why this project is useful

Many data tools require a heavy stack: Python, Jupyter, cloud services, or custom backends. Cracker AI takes a simpler approach:

- no server required
- no data leaves the browser
- instant inspection of uploaded datasets
- built-in tools for profiling, cleaning, and visualization
- local experimentation for ML-style workflows
- plugin manifest generation for extension ideas

## Key features

- CSV and JSON upload support
- dataset profiling with column summaries
- missing value and duplicate detection
- numeric distribution visualization
- basic local linear regression demo
- plugin manifest creation
- JSON report export
- searchable data science tools
- animated dashboard UI with live activity indicators
- responsive layout for desktop and smaller screens

## Project overview

Cracker AI is a single-page application powered by HTML, CSS, and JavaScript. The app includes a dashboard layout, tool panel, live console, activity stream, and lightweight data-analysis logic. It is intentionally minimal and easy to understand for developers who want to extend it.

## Step-by-step getting started

### Step 1: Clone the repository

```bash
git clone https://github.com/saravanavel07/cracker.ai.git
cd cracker.ai
```

### Step 2: Choose how you want to run it

You have two beginner-friendly options.

#### Option A: Run directly in the browser

This is the easiest path because the app is static.

1. Open the project folder.
2. Double-click `index.html` in your file manager.
3. The app should load in your default browser.

This runs without a build step and requires no package installation.

#### Option B: Run with a local dev server

If you want a smoother development workflow and Vite-based preview support:

```bash
npm install
npm run dev
```

Then open the local URL printed in the terminal, usually something like:

```text
http://localhost:5173
```

### Step 3: Upload a dataset

Use one of these actions in the dashboard:

- click Upload Dataset
- choose a `.csv` or `.json` file
- or use the built-in Demo button to load sample data immediately

Once the file loads, the dashboard updates with:

- row count
- column count
- missing cells
- dataset summary

### Step 4: Explore the available tools

The app includes tools such as:

- Dataset Profiler
- Data Cleaner
- Visual Explorer
- ML Lab
- Plugin Generator
- Export Report

You can use the search box in the top bar to filter tools by keyword.

### Step 5: Run profiling and analysis

The profiler scans the imported data and provides metadata like:

- column names
- inferred data types
- missing counts
- unique values

The cleaner checks for:

- missing cells
- duplicate rows
- data anomalies that need review

### Step 6: Visualize the data

Use the Visual Explorer to create a numeric distribution summary. The UI shows chart bars and data relationships based on the uploaded dataset.

### Step 7: Try the ML lab

The app includes a simple local linear regression experiment using a small sample dataset. It demonstrates how prediction logic can be built in-browser without a backend.

### Step 8: Create and export a plugin

The plugin feature allows you to create a plugin manifest with:

- plugin name
- version
- description
- metadata for export as JSON

This is useful for experimentation and for building an extension concept around the project.

## Available scripts

If you use the Vite setup, these are the main commands:

```bash
npm install
npm run dev
npm run build
npm run preview
```

### Script meanings

- `npm run dev` — starts the local development server
- `npm run build` — creates a production build
- `npm run preview` — previews the built site locally

## Project structure

```text
cracker.ai/
├── index.html
├── package.json
├── LICENSE
├── README.md
└── .gitignore
```

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- Vite (for local development and build tooling)
- Browser File APIs

## Typical usage workflow

```text
1. Open app
2. Upload CSV or JSON
3. View dataset summary
4. Clean missing/duplicate values
5. Generate chart visualization
6. Run local ML experiment
7. Export report or plugin manifest
```

## Browser behavior and privacy

This app processes data in the browser only. Nothing is sent to a server by default, which makes it useful for local experimentation and private analysis work.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Contributing

Contributions are welcome if you want to improve the project. You can:

- add more dataset analysis tools
- improve charting and visualizations
- extend ML features
- refine plugin generation logic
- improve UI/UX and responsiveness

## Future ideas

Possible enhancements for this project include:

- support for more file formats
- correlation analysis
- outlier detection
- classification demos
- CSV export after cleaning
- drag-and-drop file handling
- dark/light theme configuration
- plugin marketplace-like metadata structure

## Summary

Cracker AI is a compact, practical, browser-based data science tool that helps users inspect, clean, and understand datasets in a simple interface without a backend. It is an excellent starting point for building a stronger analytics dashboard or extending the project into a more advanced data tool.

If you want to run it quickly, the easiest path is:

```bash
npm install
npm run dev
```

Then open the local development server and start uploading datasets.
