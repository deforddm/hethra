# Hethra, City of the Fallen

A fan-made 3D warband skirmish game for Windows PC, set in a burning, ruined city of the Malazan world (Godot 4.7).

Download page: https://deforddm.github.io/hethra/

## Files
- `index.html`, `shots/`: the download page.
- `Hethra-windows.zip`: the Windows build. `Hethra-godot-project.zip`: the full Godot project.
- `version.json`: what the in-game updater reads (`scripts/updater.gd`: INFO_URLS, URL_START, URL_END). Its `url` points at
  `https://raw.githubusercontent.com/deforddm/hethra/<commit>/Hethra-windows.zip` and carries the zip's sha256.

## Shipping a version
1. Commit and push the new `Hethra-windows.zip` (and the project zip).
2. Then update `version.json` (version, that commit's url, sha256) and the download button in `index.html`, and push.

History: versions up to 0.40 were published from deforddm/from-the-ranks (folder `hethra/`). Moved here on Nov 28, 2026.
Builds up to 0.40 check the old address for updates, so they need a manual download of the next version once.
0.41 is the first build shipped from here; from 0.41 on, installed copies update themselves from this repo.
