# Website

This directory contains the Chrono Verse landing page and interactive hub.

## Files

- `index.html` — main site page
- `assets/style.css` — page styling
- `assets/app.js` — site behavior, auth simulation, chat widget, and upload simulation
- `ChronoVerse.apk` — Android APK download file

## Notes

- The site currently uses placeholder Firebase config values in `assets/app.js`. Replace them with your Firebase project credentials for real authentication.
- `assets/app.js` includes a demo Google auth fallback for local/demo use.
- The site is now responsive and optimized for mobile screens.
- Keep download assets like `.zip` and `.dmg` files in this folder if you want the download buttons to work.

## Local Preview

Open `index.html` directly in a browser, or run a local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
