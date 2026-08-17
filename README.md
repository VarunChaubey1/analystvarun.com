# AnalystVarun — Portfolio

Live at https://www.analystvarun.com (GitHub Pages + custom domain via CNAME).

The entire site is a single self-contained `index.html` — all CSS and JS are
inline. There is no build step and no external `script.js`/`style.css`.

## Local development

```powershell
python -m http.server 8000
```

Then open http://localhost:8000

## Where to edit things

Everything lives in `index.html`. Search for these markers:

| Setting | Search for |
|---|---|
| Template buy links (Gumroad) | `var PRODUCTS` |
| Buy Me a Coffee / UPI | `var MONETIZE` |
| Contact form email | `var EMAILJS_CONFIG` |
| Google Reviews | `var GOOGLE_REVIEWS` |
| Lead webhook (Google Sheet) | `var LEADS` |
| Projects / portfolio cards | `var PROJECTS` |
| Pricing plans | `var PLANS` |
| FAQs | `var FAQS` |

Full setup instructions: see `SETUP.md`.
