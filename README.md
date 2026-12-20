# Analytics Demo (Google Analytics / GTM)

A minimal static demo page used to test Google Analytics (GA4) and Google Tag Manager (GTM) integration.

## Project Goal
Provide a simple HTML page to verify analytics tags fire correctly.

## Key Features
- Google Tag Manager snippet integration
- Google Analytics (gtag.js) integration
- Minimal static page (no build tools required)

## Tech Stack
- HTML5
- Google Tag Manager
- Google Analytics (GA4)

## Project Structure
```text
analytics-demo/
├── index.html   # Demo page with GTM/GA snippets
└── README.md
```

## Setup & Run
1. Clone or download the repository.
2. Open `index.html` in a browser (or serve it locally).

Optional local server:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Workflow
```mermaid
flowchart LR
    A[User opens demo page] --> B[Browser loads GTM/GA scripts]
    B --> C[Page view / events sent to analytics]
    C --> D[Verify in GTM/GA dashboards]
```

## Notes
- Replace the GTM/GA IDs in `index.html` with your own before using in production.
