# Aurora Watch

Aurora and night-sky dashboard: one static page (`index.html`) on GitHub Pages, all client-side. Live: https://jhitchco.github.io/aurora-watch/

Panels, top to bottom: summary tiles, next five nights (peak Kp), telescope outlook (seven nights for Manchester NH, Rodeo NM, Reykjavik), five nights by site, when to fly (trip planner from embedded climatology), coronal hole recurrence watch, Kp chart, 27-day outlook, OVATION oval map, site conditions, SWPC discussion.

Data: NOAA Space Weather Prediction Center (OVATION, Kp now and forecast, solar wind, 10.7 cm flux, 3-day and 27-day outlooks) and Open-Meteo (cloud cover; for the telescope outlook also cloud layers, wind, humidity, rain chance). The page refreshes every 6 hours, or on the Refresh button.

## Rules

- Single file, no build step, no server. Keep HTML, CSS and script in `index.html`.
- Data comes only from public, no-key endpoints (`services.swpc.noaa.gov`, `api.open-meteo.com`). No API keys, no tracking, no analytics.
- Fail soft: if one feed is down, show that panel as unavailable and keep the rest working.
- Public repo: sites are fixed lists (`SITES`, `SCOPE_SITES`) of public places at town-level coordinates. Never add a home address, an exact observatory position, or anything finer than a town.
- The telescope outlook copies the PhotonScript 7-night forecast rules (`photonscript/scheduler/forecast.py` and `moon.py` in jhitchco/PhotonScript). If those thresholds change, change them here too.
- Maintain mode: small fixes only unless Jeremy asks for more.

## Testing

- Serve the folder (`python -m http.server`) and open it in a browser. Check that every panel loads, the header says "all feeds live", and the console shows no errors.
- No automated tests.

## Workflow

- Branch, PR into `main`, Jeremy merges; GitHub Pages deploys from `main`. Commits are authored as Jeremy Hitchcock <github@sleepzero.com>.
