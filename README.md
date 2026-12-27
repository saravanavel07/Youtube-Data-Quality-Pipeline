<div align="center">

# YouTube Data Quality Pipeline

### Creator metadata hygiene, thumbnail validation, and engagement integrity

<img src="assets/3d-data-pipeline.svg" alt="Animated 3D YouTube data quality pipeline" width="100%" />

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2025-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/)

[![Status](https://img.shields.io/badge/STATUS-ACTIVE-16A34A?style=for-the-badge)](https://github.com/saravanavel07/Youtube-Data-Quality-Pipeline)
[![License](https://img.shields.io/badge/LICENSE-NOT%20SPECIFIED-6B7280?style=for-the-badge)](#license)

</div>

---

## Overview

**YouTube Data Quality Pipeline** is a dual-mode analytics project that detects publishing defects before they affect creator performance. It combines a standard-library Python audit engine with an interactive, animated web dashboard.

The pipeline validates titles, descriptions, chapters, tags, thumbnails, and engagement metrics, then reports each issue with a clear severity and a recommended fix.

<div align="center">

| Videos in sample data | Passed | Warnings | Failures |
| :-------------------: | :----: | :------: | :------: |
|          12           |   3    |    5     |    4     |

</div>

---

## Key Features

- **Metadata audits** for missing titles, raw export filenames, short descriptions, and tag gaps
- **Thumbnail validation** for missing artwork and auto-generated frames
- **Chapter detection** for long-form videos without timestamp navigation
- **Engagement integrity checks** for negative metrics, impossible counts, and suppressed interaction rates
- **CLI reporting** with human-readable terminal output and JSON export
- **Batch remediation** for warning-level metadata issues
- **Interactive dashboard** with filtering, search, historical trend, recent issues, and JSON export
- **Ambient motion** with red particles, proximity links, and a YouTube-inspired play control

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,html,css,js,ts,vite&theme=dark" alt="Python, HTML, CSS, JavaScript, TypeScript, and Vite" />

</div>

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Audit engine | Python 3 | Modular rules and standard-library CLI |
| Dashboard | HTML, CSS, JavaScript | Interactive reporting interface |
| Build tooling | Vite | Local development and production builds |
| Configuration | TypeScript | Tooling and type configuration |
| Data format | JSON | Video records and audit exports |
| Animation | Native SVG / Canvas | Self-contained README and dashboard motion |

---

## How It Works

```mermaid
flowchart LR
    A[Video Dataset] --> B[Metadata Rules]
    A --> C[Thumbnail Rules]
    A --> D[Engagement Rules]
    B --> E[Severity Engine]
    C --> E
    D --> E
    E --> F[CLI Report]
    E --> G[JSON Export]
    E --> H[Web Dashboard]
```

| Status | Meaning |
| :--- | :--- |
| **PASSED** | All applicable checks succeeded |
| **WARNING** | Publishable, but one or more improvements are recommended |
| **FAILED** | A critical metadata or metric defect requires attention |

---

## Quality Checks

| Category | Checks performed |
| :--- | :--- |
| Titles | Missing, raw export names, short length, excessive length, and all-caps formatting |
| Descriptions | Missing or sparse descriptions and missing chapters on long videos |
| Tags | Missing, too few, or excessive tag lists |
| Thumbnails | Missing thumbnail URL and missing custom artwork |
| Engagement | Negative metrics, likes/comments above views, and low interaction rates |

---

## Getting Started

### Prerequisites

- Python 3.9 or newer
- Node.js 18 or newer
- npm

### Run the Python audit

```bash
# Run the bundled sample dataset
python3 pipeline/run_checks.py

# Apply recommended fixes to warning-level videos
python3 pipeline/run_checks.py --fix-warnings

# Emit machine-readable JSON
python3 pipeline/run_checks.py --json

# Export the audit summary
python3 pipeline/run_checks.py --export audit_report.json

# Audit a custom JSON dataset
python3 pipeline/run_checks.py path/to/channel_videos.json
```

### Run the web dashboard

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. The dashboard also supports a production build:

```bash
npm run build
npm run preview
```

### Available npm scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run the TypeScript no-emit check
```

---

## Input Format

Supply a JSON array of video objects. Example:

```json
[
  {
    "video_id": "video_001",
    "title": "A clear, descriptive video title",
    "description": "A complete description with useful context and chapter timestamps.",
    "published_at": "2026-01-15T12:00:00Z",
    "tags": ["youtube", "tutorial", "python"],
    "thumbnail_url": "https://example.com/thumbnail.jpg",
    "has_custom_thumbnail": true,
    "duration_seconds": 720,
    "view_count": 12500,
    "like_count": 640,
    "comment_count": 52
  }
]
```

The bundled [`pipeline/sample_data.json`](pipeline/sample_data.json) contains 12 creator scenarios for testing the complete rule set.

---

## Project Structure

```text
Youtube-Data-Quality-Pipeline/
├── assets/
│   ├── 3d-data-pipeline.svg
│   └── youtube-play-icon.svg
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── pipeline/
│   ├── quality_rules.py
│   ├── run_checks.py
│   ├── sample_data.json
│   └── history.json
├── index.html
├── package.json
├── tsconfig.json
└── README.md
```

---

## Repository Links

<div align="center">

<a href="https://github.com/saravanavel07/Youtube-Data-Quality-Pipeline/issues">
  <img src="https://img.shields.io/badge/Report%20an%20Issue-FF0000?style=for-the-badge&logo=github&logoColor=white" alt="Report an issue" />
</a>
&nbsp;
<a href="https://github.com/saravanavel07/Youtube-Data-Quality-Pipeline">
  <img src="https://img.shields.io/badge/View%20Repository-111827?style=for-the-badge&logo=github&logoColor=white" alt="View repository" />
</a>

</div>

---

## License

No license file is currently included in this repository. Copyright for the project remains with the repository owner until a license is added.
