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
R restart, F fullscreen), touch drag, or gamepad. The FULLSCREEN button
(and F key) toggles fullscreen on the arena + controls where the browser
supports element fullscreen; the button stays hidden where it does not
(e.g. iPhone Safari), and Esc exits as usual. Menus are keyboard-trapped dialogs and
major events (sector clear, Titan, victory/defeat) are announced via an
aria-live region for screen-reader players. The Titan's core-integrity bar is exposed to assistive tech as a
progressbar with a live percentage, and is hidden from it whenever no Titan
is active — including after restarting mid-boss, which also clears the
visual bar instead of leaving a stale one over the new run. The first time hull falls to
30% or below in a run, a one-time HULL CRITICAL warning is shown in the
arena, announced the same way, and vibrated on devices that support it
(it does not repeat that run, even after a sector-clear repair). PHASE DASH triggers once on
press (releasing a long hold never re-triggers it), FIRE tracks each touch
separately so lifting one finger keeps firing, and RESTART is disabled in
the menu (it only restarts a live/finished run). On small screens the menu,
field guide, pause and finish dialogs take over the full viewport and
scroll when needed, so their buttons are never clipped by the arena. Enemy types are told apart by silhouette as well as colour — broad arrowhead drones, slim swept-dart swift drones, and large diamond tanks — so colour vision is never the only signal. Disconnecting a gamepad mid-mission auto-pauses (and clears held pad input) so a dropped controller never leaves the ship defenceless; resuming is always the player's choice. Reduced-motion is followed live: toggling the OS/browser setting mid-session immediately turns screen shake, flashing and vibration off (or back on) without a reload. If the game is open in two tabs, a higher best score set in one tab is picked up live by the other, and a stale tab can never overwrite a higher stored best with a lower score when its run ends. In forced-colors mode (e.g. Windows contrast themes) the hull, energy and Titan bars, the selected difficulty, disabled buttons and focus outlines are redrawn in system colours so they stay visible when the neon fills are stripped. With JavaScript turned off, the menu explains that JavaScript must be enabled and reloaded instead of showing launch buttons that cannot work.
If the system asks for more contrast (`prefers-contrast: more`, e.g. macOS Increase Contrast) without forced colours, muted labels/hints brighten to near-white, panel/button borders strengthen and focus outlines thicken; the default neon look is unchanged otherwise. If the system asks for reduced transparency (`prefers-reduced-transparency: reduce`, where the browser supports it), the frosted HUD chips and menu overlay drop their backdrop blur for solid backgrounds and the side cards/chips go opaque, so text never sits over a moving translucent layer. On notched phones the page draws edge to edge (`viewport-fit=cover`) while body and dialog padding respect all four safe-area insets, so the arena and buttons stay clear of the notch, rounded corners and home bar in portrait and landscape. Printing (or saving to PDF) uses a print stylesheet: the canvas, HUD, controls and buttons are left out and the menu/field-guide/finish text, stats and side cards print as dark text on white instead of near-white neon text whose dark backgrounds browsers drop on paper. If printing starts mid-mission the game auto-pauses first (resuming is always manual), so the run cannot be lost behind the print preview. Page-level `overscroll-behavior-y: contain` disables the mobile pull-to-refresh gesture, so a downward swipe past the top of the page cannot reload and lose a run in progress (normal scrolling and the overscroll bounce are unchanged). The arena canvas carries the same `user-select: none` / `-webkit-touch-callout: none` guard as the FIRE and PHASE DASH buttons, so holding a finger on the arena to steer and fire cannot summon the iOS long-press callout or start a text selection mid-run. The arena also carries the same `-webkit-tap-highlight-color: transparent` as every button, so tapping or dragging on it does not flash the mobile browser's grey tap-highlight overlay across the playfield (the ship's own movement/firing is the touch feedback). Root-level `-webkit-text-size-adjust: 100%` / `text-size-adjust: 100%` stops mobile browsers (notably iPhone Safari in landscape) from auto-inflating the small HUD/menu text beyond its authored sizes, which could otherwise reflow the HUD chips and dialogs on rotation; `100%` (not `none`) keeps pinch-zoom and page zoom working. The scrollable menu/guide/pause overlay carries `scrollbar-gutter: stable both-edges`, so on classic-scrollbar systems (Windows/Linux) the gutter is reserved on both sides whether or not the dialog content overflows — switching between a short pause dialog and the tall field guide no longer shifts the centred modal sideways when the scrollbar appears (overlay-scrollbar systems are unaffected). The button hover lift/brighten is scoped to `@media (hover: hover) and (pointer: fine)`, so on touch devices a tap cannot leave a button stuck in its hover state (brightened and raised) until the next tap elsewhere; touch press feedback still comes from `:active`, and mouse/trackpad hover is unchanged. The difficulty pills carry `min-height: 44px` (they were the only buttons below the main buttons' 46px), so each difficulty choice is a full 44px touch target on phones instead of a roughly 30px pill that is easy to mis-tap. Disabled buttons (e.g. FIRE/DASH/PAUSE before a mission starts, PHASE DASH without enough energy) no longer borrow the enabled buttons' affordances: the hover lift/brighten and `:active` press are scoped with `:not(:disabled)`, and the disabled rule sets `cursor: not-allowed` instead of inheriting the base `cursor: pointer`, so a greyed-out button never looks clickable on hover. The overlay dialog's accessible name now follows its state — game menu, field guide, game paused, or mission complete/failed — instead of announcing "game menu" for every dialog, so screen-reader players hear which dialog actually opened (the background sound/fullscreen controls and live announcer stay available, so it is deliberately not marked aria-modal). The hull and pulse-energy bars are exposed to assistive tech as meters (measurements that rise and fall within 0–100, not task progress) with a live percentage kept in step with the visible bar and text, written only when the rounded value changes so the per-frame HUD update does not churn the accessibility tree; they are not live regions, so value changes are read on demand rather than announced.

## Run locally

Open `kala-hit-standalone/index.html` in a browser, or serve the folder:
`python3 -m http.server -d kala-hit-standalone 8000`
