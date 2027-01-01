# Echo Air Group EFB

A browser-based Electronic Flight Bag companion for flight simulation.

## Features
- Responsive operations dashboard and pilot profile
- Flight planner with airport lookup, great-circle distance and interactive map
- Live METAR and TAF requests through NOAA Aviation Weather Center
- Route-based flight briefing
- Simulator preparation checklist with local persistence
- Manual pilot logbook and pilot notes
- JSON backup export

## Run
Open `index.html` in a modern browser. No build step, account, API key or backend is required.

## GitHub Pages
Enable GitHub Pages in Settings → Pages → Build and deployment → GitHub Actions. The workflow deploys the static site on pushes to main.

## Limitations
The airport directory is a curated starter list, not a complete or authoritative aeronautical database. METAR/TAF availability and rate limits are controlled by NOAA. Map tiles are provided by OpenFreeMap with OpenStreetMap attribution. User data is stored in this browser's localStorage and does not sync across devices.

**Simulation use only.** This software is not an approved EFB and must never be used for real-world flight operations.
