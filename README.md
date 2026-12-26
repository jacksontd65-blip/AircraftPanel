# Six-Pack Panel (PWA)

Static web app: `index.html`, `manifest.webmanifest`, `sw.js`, two icons. No build step, no server code.

## Publish on GitHub Pages
1. github.com → New repository (e.g. `panel`), **Public**.
2. Add file → Upload files → drag in ALL files from this folder (not the folder itself) → Commit.
3. Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. After ~1–2 min it is live at `https://YOURNAME.github.io/panel/`.

## Install
- iPhone/iPad: open the link in **Safari** → Share → Add to Home Screen.
- Android: open in **Chrome** → menu → Install app / Add to Home screen.
Open it once online so it caches; afterwards it works offline. Tap START and allow Motion and Location.

## Updating
Upload the changed files (same names). The installed app picks them up the next time it opens online
(it may take two launches). If a change seems stuck, bump `V='panel-v1'` in `sw.js`.

## Use
Phone upright, landscape, screen toward you, back toward the nose.
- Tap HSI (or long-press): set FROM/TO (airport ident or `lat,lon`). Import full OurAirports airports.csv there.
- Long-press attitude indicator: zero pitch/bank while level.
- Long-press airspeed: edit bands/scale and **magnetic variation** (browsers have no magnetic model).
Differences from the Android app: no barometer (altitude/VSI from GPS), no QNH setting, iOS can't lock orientation.
Not certified; training/fun only.
