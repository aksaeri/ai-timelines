# TED-AI Timelines — Group Elicitation

## Overview
15-minute in-person activity for eliciting AI timeline forecasts from ~6 experts. Participants fill in 5 quantiles on a phone page, submit to a Google Form, and a shared screen renders everyone's CDFs overlaid live. Static HTML, no backend.

## Tech Stack
- Pure static HTML/CSS/JS (no build step, no framework)
- Google Form → Google Sheet as the "backend"
- Shared screen polls the Sheet's public CSV (`gviz/tq?tqx=out:csv`) every 5 seconds
- Elicitation page submits directly to `formResponse` with `fetch({mode:'no-cors'})`
- Deployed via labs.aksaeri.com symlink (see `/labs-publish` skill)

## Structure
Everything public lives under `site/`, served at https://labs.aksaeri.com/ai/timelines/
- `site/index.html` — landing page linking the three parts
- `site/form/index.html` — phone elicitation page (`/ai/timelines/form/`)
- `site/screen/index.html` — shared-screen projector view (`/ai/timelines/screen/`)
- `site/experts/` — Dwarkesh Podcast expert timelines (`/ai/timelines/experts/`); `data.json` (page data) and `dataset.json` (public, documented download, no internal fields) are generated, see Commands
- `site/llms.txt` — machine-readable guide to the three pages and the dataset
- `site/config.js` + `site/qr.svg` — shared by form and screen (both load `../config.js`); gitignored
- `redirects/` — stubs that send the old `other/tedai-elicit` and `other/dwarkesh-timelines` URLs to the new ones
- `exports/` (gitignored) — private working data: the Dwarkesh SQLite DB, transcripts-derived claims, private tailnet page
- `docs/facilitation-script.md` — 15-minute run sheet
- `docs/slide-deck-briefing.md` — briefing used by a separate Claude to build the deck
- `docs/form-descriptions.md` — Google Form field text
- `docs/source-conversation.md` — origin conversation (archival)
- `tedai_elicitation_slides.pptx` — the 3-slide framing deck

## Commands
```bash
# Preview locally
cd site && python3 -m http.server 8000

# Publish to labs.aksaeri.com (already symlinked, edits are live immediately)
# site/ → ~/projects-server/labs/projects/ai/timelines
# redirects/tedai-elicit, redirects/dwarkesh-timelines → .../labs/projects/other/*

# Regenerate the experts page data after changing the DB
python3 -I exports/dwarkesh-timelines/export_public.py exports/dwarkesh-timelines/dwarkesh-timelines.db site/experts
```

## Config
Form + Sheet IDs are hard-coded in the HTML:
- `site/config.js` → `FORM_URL`, `FORM_ENTRIES` (entry IDs extracted from the Form's prefilled-link JSON)
- `site/config.js` → `SHEET_ID`, `GID`, `PUBLIC_URL` (regenerate `site/qr.svg` when it changes)

The Google Sheet must be shared "Anyone with link → Viewer" for the screen page to fetch CSV.

## Key Files
- `site/form/index.html` — phone elicitation; sans-serif, palette matching the screen page, direct form submit
- `site/screen/index.html` — full-viewport 16:9 projector view; CDF/PDF tabs, hover tooltips, reference forecasters, CSV/PNG export

## Architecture notes
- **No backend by design** — deliberately uses Google Forms/Sheets so workshop organisers don't need to run infra
- **CDF construction** — piecewise linear through 5 user quantile anchors + tail extension. PDF is the smoothed slope of the CDF. No curve fitting.
- **Sheet-level hide flag** — column I in the Sheet; `"hide"` excludes, empty/`"show"` includes. Lets you re-run the activity and keep old responses without deleting.
- **Per-client hide toggles** — `localStorage` with `tedai-hidden:` prefix, for hiding test responses only on the facilitator's view without affecting participants.
- **Median slider is unanchored** — it starts at a range midpoint but displays "—" until first touched, to avoid anchoring bias.

## Gotchas
- **Google Form `no-cors` POST** — you can't read the response (opaque), but the submission goes through. Status UI must assume success if `fetch` didn't throw.
- **Form entry IDs** — extracted from `FB_PUBLIC_LOAD_DATA_` JSON in the live form HTML. If fields are added/removed/reordered in the Form, the entry IDs may shift — re-extract.
- **Sheet CSV endpoint** — must be the `gviz/tq?tqx=out:csv&gid=...` URL, not the `/edit` URL. 401 means the sheet isn't shared publicly.
- **Quantile ordering** — rows where p10 < p25 < p50 < p75 < p90 doesn't hold are silently filtered out of the screen view.
- **Screen page is built for 1080p at ~5m** — don't reduce type sizes for "desktop look"; the layout is intentionally loud.
