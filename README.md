<p align="center">
  <img src="assets/particle-motion.svg" alt="Animated YouTube-red particles drifting and orbiting around a play button" width="100%" />
</p>

<h1 align="center">YouTube Data Quality Pipeline</h1>

<p align="center">
  <strong>Creator metadata hygiene, thumbnail validation, and engagement integrity.</strong><br />
  A polished dashboard and Python audit pipeline for catching data-quality problems in YouTube video datasets.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-2ba640?style=flat-square" alt="Active project" />
  <img src="https://img.shields.io/badge/frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-ff0000?style=flat-square" alt="HTML, CSS, and JavaScript frontend" />
  <img src="https://img.shields.io/badge/pipeline-Python%203-3776ab?style=flat-square" alt="Python 3 pipeline" />
</p>

## Live motion and particles

The dashboard includes a full-screen ambient canvas with slowly drifting YouTube-red particles. Nearby particles connect with soft lines, while their movement gathers and orbits around a subtle play-button shape. The animation is designed to add motion without distracting from the quality report.

The animated banner above is a self-contained SVG stored in [`assets/particle-motion.svg`](assets/particle-motion.svg). It uses lightweight SVG animation—no JavaScript, external image host, or animation library—so it can be displayed directly in this README and opened on its own.

## What it checks

The pipeline audits video metadata and engagement data for common publishing issues:

- **Titles:** missing or vague titles, raw export filenames, excessive length, and all-caps text.
- **Descriptions and chapters:** missing or short descriptions and absent timestamps on long-form videos.
- **Tags:** missing tags, too few tags, or unusually large tag lists.
- **Thumbnails:** missing artwork or use of an auto-generated frame instead of a custom thumbnail.
- **Engagement:** impossible counts such as likes or comments exceeding views, negative metrics, and unusually low interaction rates.

## Dashboard features

- Summary cards for videos checked, passed, warnings, and failures.
- Channel health score, grade, historical trend, and sparkline.
- Searchable quality report with status filters and per-video diagnostics.
- Recommended individual and batch fixes for sample data.
- Simulated audit progress, recent-issues panel, and terminal-style report.
- JSON report export and a resettable sample dataset.
- Ambient particle canvas with red particles, proximity links, and central play-button orbital motion.

## Project structure

```text
youtube-data-quality-pipeline/
├── assets/
│   ├── particle-motion.svg       # Animated README banner
│   └── youtube-play-icon.svg
├── frontend/
│   ├── index.html                # Dashboard markup
│   ├── styles.css                # Dark dashboard theme and motion styling
│   └── app.js                    # Particle canvas, audit UI, and simulator
├── pipeline/
│   ├── quality_rules.py          # Modular video validation rules
│   ├── run_checks.py             # Command-line audit runner
│   └── sample_data.json          # Example creator video dataset
├── index.html                    # Vite application entry
├── package.json
└── README.md
```

## Run the Python audit

The pipeline uses Python's standard library and can run independently:

```bash
# Print a report for the bundled sample data
python3 pipeline/run_checks.py

# Apply available fixes to warning entries, then re-audit
python3 pipeline/run_checks.py --fix-warnings

# Emit JSON for automation or CI
python3 pipeline/run_checks.py --json

# Export a report to a file
python3 pipeline/run_checks.py --export audit_report.json

# Audit your own compatible JSON dataset
python3 pipeline/run_checks.py path/to/channel_videos.json
```

## Run the web dashboard

The dashboard is a Vite app. Install the project dependencies, then start the development server:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview a production build:

```bash
npm run build
npm run preview
```

> The repository also contains a standalone Python pipeline. The frontend and pipeline can be explored independently.

## Sample dataset

`pipeline/sample_data.json` contains 12 example creator-video scenarios, including clean uploads, raw filenames, short descriptions, missing custom thumbnails, chapter gaps, title problems, and engagement anomalies.

## Technology

- **Dashboard:** HTML, CSS, and JavaScript, served through Vite.
- **Pipeline:** Python 3 standard library.
- **README animation:** standalone SVG motion graphic; no external animation dependency.

## License

Apache 2.0. Built for YouTube creators and video operations teams.
