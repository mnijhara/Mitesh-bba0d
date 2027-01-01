# KALA HIT — Neon Rift

Single-file neon arcade game. No build step, no dependencies, no network calls;
best score (kept separately per difficulty: Cadet / Pilot / Ace), difficulty
choice, sound preference and mission/victory counts are stored in the
browser's localStorage only; the finish-screen share button uses the device
share sheet, falling back to the clipboard if sharing fails (cancelling the
share sheet copies nothing), and says so if copying fails too. The screen
wake lock is held only while a mission is playing — never in menus or pause.
No accounts, tracking or analytics. A mission is
counted when it launches, and the best score is banked however a run ends —
finish, quit to menu, restart, or closing the tab. The finish screen and
share text summarise the run (time, shot accuracy, max combo).

## Layout

- `kala-hit-standalone/index.html` — the whole game (HTML/CSS/JS inline).
- `kala-hit-standalone/netlify.toml` — Netlify config (publish dir = that folder).
- `index.html` (root) — redirect into `kala-hit-standalone/` so hosts pointed at
  the repo root (e.g. Hostinger/Apache) serve the game instead of a 404.
- `.htaccess` (root) — Apache security/cache headers; inert on Netlify.
- `robots.txt` — allow all (copied into the standalone folder for Netlify).
- `package.json` (root + standalone) — no dependencies and no real build;
  exists so Hostinger's Node.js pipeline (lalhit.fun, auto-deploy from `main`)
  finds a package.json in whichever root directory it is pointed at and
  publishes the static files as-is.

## Controls

Keyboard (WASD/arrows + Space + Shift, Enter start, P pause, M sound,
R restart), touch drag, or gamepad. Menus are keyboard-trapped dialogs and
major events (sector clear, Titan, victory/defeat) are announced via an
aria-live region for screen-reader players. PHASE DASH triggers once on
press (releasing a long hold never re-triggers it), FIRE tracks each touch
separately so lifting one finger keeps firing, and RESTART is disabled in
the menu (it only restarts a live/finished run). On small screens the menu,
field guide, pause and finish dialogs take over the full viewport and
scroll when needed, so their buttons are never clipped by the arena.

## Run locally

Open `kala-hit-standalone/index.html` in a browser, or serve the folder:
`python3 -m http.server -d kala-hit-standalone 8000`
