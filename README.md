# travel-map-animator

Cinematic **9:16 (1080×1920), 60 FPS, 28-second** travel map animator and video exporter for Google Maps `Timeline.json` exports—running 100% locally in the browser.

## Features
- **Local-only processing:** Your `Timeline.json` (including 45+ MB files) is parsed inside your browser. Nothing is uploaded to any server.
- **Privacy shield:** Automatically detects and masks exact Home, Workplace, and regular night stays with an adjustable buffer radius.
- **Full-year check:** Detects exact date range coverage and flags partial-year data.
- **Continuous animation:** One glowing dot moving smoothly with dynamic camera follow, colorful persistent routes, dates, live km counter, and a full-journey finale.
- **Smart town labels:** Deduplicates repeated city names, uses locality/district fallbacks when missing, and hides blank unnamed pins.
- **Direct video export:** Records and downloads a 28s vertical 9:16 video via `canvas.captureStream(60)` + `MediaRecorder` (MP4 or WebM depending on browser).

## Deploy on GitHub Pages
1. Create a new **Public** repository named `travel-map-animator`.
2. Upload `index.html`, `README.md`, and `.gitignore` to the root of the repository.
3. Go to **Settings → Pages → Build and deployment**.
4. Set **Source** to **Deploy from a branch**, pick **`main`** and **`/ (root)`**, and click **Save**.
5. After 1–2 minutes, open `https://<your-username>.github.io/travel-map-animator/`.

## Privacy Note
Never commit your personal `Timeline.json` or Google Takeout files to a public repository. `.gitignore` is included to help prevent accidental uploads.

## Credits & Attribution
- **Satellite Imagery:** Powered by Esri · Sources: Esri, Vantor, Earthstar Geographics, and the GIS User Community.
- **Boundaries & Place Labels:** Esri, Garmin, HERE, © OpenStreetMap contributors, and the GIS user community.
- **Optional Town-Name Lookup:** Client-side reverse geocoding powered by BigDataCloud (uses only rounded, non-masked trip-stop coordinates when manually triggered).
