# Project Structure Checklist

Use the repository sample apps and tutorials as structural references:

- `samples/projects/lightsaber-duel/` — emery-target sample project
- `samples/projects/castle-watchface/` — minimal C-only project layout
- `tutorials/c-watchface-tutorial/part6/` — full package/resources/pkjs layout

Fail the structure check if any item below is missing or inconsistent.

- App root contains `package.json` and `wscript`.
- Build commands are run from the app root, not from the skill repo root.
- `package.json` includes `name`, `author`, `version`, and a `pebble` block.
- `pebble.displayName`, `pebble.uuid`, `pebble.sdkVersion`, `pebble.targetPlatforms`, and `pebble.watchapp.watchface` are present.
- `src/c/main.c` exists and includes `#include <pebble.h>`.
- If the project uses phone-side JS, `src/pkjs/index.js` exists and `wscript` bundles `src/pkjs/**/*.js`.
- If the project uses AppMessage, `package.json` declares `messageKeys`.
- If the project uses location or configuration, `package.json` declares the required `capabilities`.
- If the project ships custom fonts or images, those files live under `resources/` and every asset is declared in `pebble.resources.media`.
- Each installable app has its own UUID. Do not duplicate tutorial UUIDs into final deliverables.
- Run `python3 scripts/validate_project.py /path/to/app` before `pebble build`.
- After build, the app should produce `build/<app-name>.pbw`.

Quick reference:

- Minimal C-only layout:
  - `package.json`
  - `wscript`
  - `src/c/main.c`
- Layout with web data or config:
  - `package.json`
  - `wscript`
  - `src/c/main.c`
  - `src/pkjs/index.js`
  - `resources/` when assets are required
