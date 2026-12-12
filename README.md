# Driftline: AGR

Anti-gravity racing for phones and browsers. Music by Chris Stubbs.

Plain HTML, CSS and JavaScript in one file (`index.html`), with three.js r128 loaded from cdnjs. No build step.

## Play

With GitHub Pages turned on for this repository (Settings → Pages → Deploy from a branch → `main`, `/ (root)`), the game runs at:

https://cjs686.github.io/DriftlineAGR/

## Run locally

Serve the folder instead of opening `index.html` directly, because browsers block the audio files from `file://`:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
