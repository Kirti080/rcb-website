# rcb-website reviewer notes

## Architecture

This is a static, multi-page RCB fan website built with HTML, CSS, vanilla JavaScript, and JSON data. Each feature has a dedicated top-level HTML page, shared styling in `css/style.css`, shared behavior in `js/script.js`, and content data in `data/`. The site is intended for static hosting such as GitHub Pages, with no server-side runtime.

## Conventions

- Keep pages as top-level HTML files matching the feature names documented in `README.md`: `index.html`, `players.html`, `schedule.html`, `stats.html`, `fan-zone.html`, and `contact.html`.
- Shared client-side behavior belongs in `js/script.js`; reusable styling belongs in `css/style.css`, rather than duplicating page-specific implementations without need.
- Data-driven content is stored as JSON under `data/`; player data is loaded from `data/players.json` using `fetch()` in `js/script.js`.
- Dynamic sections use explicit DOM container IDs. The player renderer targets `#player-container` and creates elements with the `player-card` class (`js/script.js`).
- Preserve relative asset/data paths so the site works as a static deployment from the repository structure, e.g. `fetch('data/players.json')` (`js/script.js`).
- Player records are expected to expose `image`, `name`, and `role` fields, as shown by the template in `js/script.js`; changes to the JSON schema should update the renderer together.
- The project favors responsive, RCB-themed presentation (red, black, and gold) and uses Chart.js for statistics, as documented in `README.md`.

## Intentional non-standard choices

- `js/script.js` is shared across pages and safely checks whether `#player-container` exists before rendering. It is therefore intentional that the player-fetch code runs on pages other than `players.html` without requiring every page to contain that element.
- The project is deliberately dependency-light: vanilla JavaScript and static JSON are used for page interactivity rather than a frontend framework or build system (`README.md`).

## Watch out for

- Do not introduce absolute URLs or root-relative data paths casually; they can break GitHub Pages or other subpath deployments. Follow the existing relative-path style in `js/script.js`.
- Changes to `data/players.json` must retain valid JSON and the `image`, `name`, and `role` fields consumed by the renderer.
- Flag dynamic HTML insertion that uses untrusted data without escaping. The current player renderer interpolates JSON values into `innerHTML` (`js/script.js`); expanding the data source beyond repository-controlled JSON should use safer DOM APIs or explicit sanitization.
- Flag missing fetch failure handling or malformed-data handling when extending JSON-backed features; the current implementation only handles the successful `.then(res => res.json())` path.
- Avoid renaming page IDs/classes or moving files without updating the corresponding shared JavaScript, CSS, and documented folder structure.