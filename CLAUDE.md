# Aurora Watch

Aurora forecast dashboard: one static page (`index.html`) on GitHub Pages that pulls NOAA Space Weather Prediction Center data (OVATION aurora, Kp now and forecast, solar wind, 10.7 cm flux, 3-day and 27-day outlooks) and Open-Meteo cloud cover, all client-side. Live: https://jhitchco.github.io/aurora-watch/

## Rules

- Single file, no build step, no server. Keep HTML, CSS and script in `index.html`.
- Data comes only from public, no-key endpoints (`services.swpc.noaa.gov`, `api.open-meteo.com`). No API keys, no tracking, no analytics.
- Fail soft: if one feed is down, show that panel as unavailable and keep the rest working.
- Public repo: no personal location beyond what the page asks the viewer for.
- Maintain mode: small fixes only unless Jeremy asks for more.

## Testing

- Open `index.html` in a browser (or `python -m http.server`) and check every panel loads with no console errors.

## Workflow

- Branch, PR into `main`, Jeremy merges; GitHub Pages deploys from `main`. Commits are authored as Jeremy Hitchcock <github@sleepzero.com>.
