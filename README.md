# tools

Small static web tools for the Provincetown Harbormaster office. Deployed to GitHub Pages from `main`.

- `water-level/` Provincetown Harbor water level and surge forecast (NOAA NWPS gauge PVHM3) in Eastern Time. Static page; the browser fetches live data from `api.water.noaa.gov` and refreshes every 10 minutes. No build step, no server.
