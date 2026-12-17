# AGENTS.md

Static, dependency-free browser app. A clock that shows "local solar time" for the viewer's geolocation.

## Layout

- `lst.html` — the single page and entrypoint. Loads `lst.js` as an ES module; no bundler or build step.
- `lst.js` — app logic: geolocation, clock hand angles, SVG sun/ecliptic rendering.
- `circle.js` — angle helpers (degrees/radians normalization, DMS formatting).
- `meeus.js` — vendored, self-contained Meeus *Astronomical Algorithms* sun-position math. Exports `positionSun(instant, lat, lon)` and `toJDE(instant)`, both taking a `Temporal.Instant` (no `Date` usage anywhere in the repo).

## Running

- There is no `package.json`, no build, no tests, no linter. Serve the repo root with any static server and open `lst.html`, e.g. `python3 -m http.server` then visit `http://localhost:8000/lst.html`.
- `navigator.geolocation` requires a secure context: `localhost` works, plain HTTP on a LAN IP does not.
- The app requires the Temporal API (Baseline: Chrome/Edge 144+, Firefox 139+, Safari 27.3+). There is no polyfill; don't add `Date`-based fallbacks.
- `node_modules/`, `.env` (morgan-style `LOG_*` flags), and the empty `views/partials/` directory are leftovers with no manifest or code referencing them. Ignore them; don't treat them as active config.

## Conventions

- Code is plain ES modules with no transpilation; modern syntax (const/let, arrow functions, template literals) is fine.
- `meeus.js` uses Unicode identifiers like `Δt` and `Δr` — match the existing style when editing nearby code.
- Keep changes to `lst.js`/`circle.js` client-side only; the app has no backend.
- Theming follows `prefers-color-scheme` via custom properties in `lst.css`. The SVG colors in `lst.html` are presentation attributes that CSS overrides — keep them as light-mode fallbacks and theme through `lst.css`, not the HTML. Sun/horizon accent colors are intentionally mode-independent.
- Dial orientation: `positionSun` returns a compass bearing (0°=N, 90°=E, 180°=S), and `getSunIconPosition` plots south at the top, north at the bottom, east at the left, west at the right — the sun travels clockwise through the day. The prose in `lst.html` ("azimuth increasing clockwise from the bottom (south is at the top)") depends on this; verify against the rendered page before changing it.
