# SureStore Social Hub

One installable web app (PWA) for Sure Store's social media: the posting calendar for Facebook, Instagram and TikTok, the numbers from each platform's own insights page, and quick links to the tools and shops.

## Files

- `index.html` – the app (Overview, Schedule, Analytics, Links)
- `data.json` – every number and calendar entry the app shows
- `manifest.webmanifest`, `sw.js`, `icons/` – what makes it installable and usable offline

## Updating the numbers

The platforms are not connected through their APIs. The figures in `data.json` are copied from Meta Business Suite Insights (Facebook and Instagram) and, once signed in, TikTok Studio. Edit `data.json`, set `updated`, and commit.

## Running it

Serve the folder over HTTP (a service worker does not run from `file://`):

    python -m http.server 8765

Then open http://localhost:8765 and use the browser's Install option.
