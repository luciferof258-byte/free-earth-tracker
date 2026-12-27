# Free Earth Tracker

A browser-based 3D Earth tracker using open public data feeds. No Cesium ion account or token is used.

## Data sources
- **Globe imagery:** Blue Marble texture distributed with the ThreeGlobe examples (map imagery, not Google Earth photogrammetry).
- **Satellites:** CelesTrak active GP/TLE catalog. Satellite positions are propagated in-browser with SGP4 using satellite.js; they are calculated orbital positions, not live GPS transmissions.
- **Aircraft:** ADS-B data from the public adsb.lol API. Availability and coverage depend on community receiver coverage and API/network access.

## Run locally
Open `index.html` from a static web server (for example, VS Code Live Server). Browser modules and public APIs may not work reliably from a `file://` URL.

## Publish with GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The included workflow deploys the site on pushes to `main`.
4. After the first successful workflow, the Pages URL appears in Settings → Pages.

## Limitations
- This is a free-data prototype, not a certified aviation or satellite situational-awareness system.
- Free public APIs can throttle, change, or be temporarily unavailable. Aircraft coverage is not global or guaranteed.
- The Earth is a textured 3D globe; this does not provide Google Earth-level photorealistic 3D buildings or terrain.
