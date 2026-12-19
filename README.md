# Signal Finder PK

**Pakistan mobile network intelligence — find nearby mobile towers, check coverage, and test your connection. Works offline.**

Signal Finder PK is a free, open-source web app that helps people in Pakistan find nearby mobile network towers for Jazz, Zong, Telenor, Ufone, Warid, SCO, and PTCL. Search by city, area, or coordinates, or use your current location, then see nearby towers on a map with distance, direction, and estimated signal quality.

Built by [xyounasx](https://github.com/xxyounasxx).

## Features

- **Pakistan coverage map** — view towers on a map with zoom, current-location ("Locate"), and "Fit towers" controls. Map status shows Online / Cached / Offline.
- **Location search** — search by city, area, or coordinates, with 5 km, 10 km, or 25 km search radius.
- **Operator filters** — filter towers by Jazz, Zong, Telenor, Ufone, Warid, SCO, or PTCL.
- **Nearby towers list** — sort by nearest, operator, or strongest. Each tower shows operator, type, distance, direction, radio type, estimated signal and quality, confidence, data age, and source.
- **Export and share** — export the tower list as CSV, or copy a ready-made report.
- **Operator status cards** — per-operator network status for the major Pakistani networks.
- **Offline mode** — download the Pakistan tower dataset and use the app without internet. Search results are cached automatically (localStorage/IndexedDB). Includes backup export/import and cache clearing.
- **Built-in speed test** — measure download, upload, latency, and jitter, with history and CSV export.
- **Saved locations** — save places you care about and find the nearest saved location.
- **Compass** — a direction finder with bearing readout to help you point toward a tower.

## How to use

1. Open the app in your browser.
2. Allow location access, or search for a city, area, or coordinates.
3. Choose a search radius (5, 10, or 25 km) and, if you like, an operator filter.
4. Browse the map and the nearby-towers list to see distance, direction, and estimated signal.
5. Optionally download the Pakistan dataset for offline use, save locations, use the compass, or run the speed test.

## Data sources and limitations

Tower data comes from public datasets stored in [`data/`](data/):

- `pakistan-osm-sites.json` — OpenStreetMap sites
- `pakistan-mls-cells.json` — Mozilla Location Service cells
- `pakistan-lte-evidence.json` — LTE evidence data

A GitHub Actions workflow updates the datasets, and a Netlify serverless function (`netlify/functions/cells.js`) looks up nearby cells by latitude, longitude, and radius.

Please note:

- This is **not live operator data** and uses no operator API.
- Exact cell-site positions and coverage may differ from reality.
- A web browser cannot read true SIM signal strength (dBm/RSRP), so signal and quality values are **estimates** based on public tower and cell data.

## Tech stack

- Single-file HTML/CSS/JavaScript app — no framework, no build step
- Browser geolocation API
- localStorage / IndexedDB for offline caching
- JSON datasets (OpenStreetMap, Mozilla Location Service, LTE evidence)
- Netlify Functions for cell lookup
- GitHub Actions for automated data updates

## Run locally

Clone the repository and open the latest app file in your browser:

```bash
git clone https://github.com/xxyounasxx/signal-finder-pk.git
cd signal-finder-pk
```

Then open `SignalFinderPK-V13.html` directly, or serve the folder with any static server, for example:

```bash
npx serve .
```

The nearby-cell lookup uses a Netlify Function, so that part needs a Netlify deployment (or `netlify dev`) to work; the downloaded offline dataset works without it.

## Privacy

Saved locations, cached data, and speed-test history are stored on your device. When you run a nearby-cell lookup, your coordinates are sent to the app's serverless function to find cells near you. No account is required.

## Contributing

Issues and pull requests are welcome — especially tower-data corrections, new data sources, and UI improvements. If you report a wrong tower location, please include the operator, area, and coordinates if you have them.

## License

MIT — see [LICENSE](LICENSE).
