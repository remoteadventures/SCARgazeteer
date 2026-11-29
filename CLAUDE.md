# SCAR Antarctic Gazetteer — project notes for Claude

**IMPORTANT: this repo is public. Never commit secrets, tokens, or anything private.**

## What this is
An offline-capable web app (PWA) for searching 40,000+ Antarctic place names from SCAR gazetteer data. There is no build step:
- `index.html`: the whole UI.
- `scar_data.js`: the data, one array `const D=[...]` (about 15 MB).
- `sw.js`: the service worker. It is network-first and falls back to its cache when offline.
- `manifest.json`: the PWA manifest.

## Gotchas
- `scar_data.js` is too big to read whole; sample it. Records use short keys, e.g. `n` name, `la`/`lo` latitude/longitude, `al` altitude, `d` description. Check `index.html` for how the other keys are used.
- Test with a local static server (`python3 -m http.server`), because service workers don't run from file://.
