# SnapLedger

SnapLedger is a local-first PWA for personal bookkeeping.

## Features

- Expense and income tracking
- Cash and card balances
- Card management with starting balance
- OCR receipt import
- JSON and CSV import/export
- Multilingual UI: Simplified Chinese, Traditional Chinese, Japanese, Korean, and English
- Installable PWA with service worker and web manifest

## Run Locally

```bash
python3 -m http.server 8788
```

Then open:

```text
http://localhost:8788/index.html
```

## GitHub Pages

Use `index.html` as the app entry point. The PWA manifest and service worker are already configured for the repository root.
