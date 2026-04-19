---
name: pebble-watchface
description: Generate complete Pebble smartwatch watchfaces, build PBW artifacts, and test in QEMU emulator. Use when creating watchfaces, Pebble apps, animated displays, clock faces. Produces ready-to-install PBW files and runs them in emulator.
---

# Pebble Watchface

Use this skill when the user wants to create, modify, build, test, or debug a Pebble watchface or watch app. Default to `emery` unless the user asks for another platform.

## Workflow

1. Review the closest reference project before editing:
   - `../../samples/projects/lightsaber-duel/` for an `emery`-only project
   - `../../samples/projects/castle-watchface/` for a minimal C-only project
   - `../../tutorials/c-watchface-tutorial/part1/` for basic time/date structure
   - `../../tutorials/c-watchface-tutorial/part4/` for AppMessage plus `pkjs`
2. Clarify requirements only when needed. Focus on display type, data sources, animation level, and target platforms.
3. Create or update the Pebble app root:
   - `package.json`
   - `wscript`
   - `src/c/main.c`
   - `src/pkjs/index.js` when phone-side JS is required
   - `resources/` when the app uses custom fonts or images
4. Run the structure check in [checklists/project-structure.md](checklists/project-structure.md) before the first build.
5. Build with `pebble build`.
6. If testing or delivery is in scope, install in the emulator, capture screenshots, and use [checklists/visual-verification.md](checklists/visual-verification.md) before calling the result finished.

## Codex Use

- Keep work local by default.
- If the user explicitly asks for delegation or parallel agent work, split read-only research and verification into separate subtasks.
- Prefer the bundled templates and scripts over rewriting boilerplate from scratch.

## Implementation Rules

- Use `MINUTE_UNIT` for `tick_timer_service_subscribe()` unless the user explicitly asks for seconds.
- Use `layer_get_bounds()` or equivalent dynamic bounds logic instead of hardcoding screen dimensions.
- Avoid floating point in watch code. Use Pebble fixed-point helpers such as `sin_lookup()` and `cos_lookup()`.
- Register AppMessage callbacks before `app_message_open()`.
- Destroy windows, layers, GPaths, fonts, and bitmaps in unload or teardown paths.
- Keep screenshots and delivery assets consistent with the target platform.

## Reference Map

Read only what the task needs:

- [references/pebble-api-reference.md](references/pebble-api-reference.md) for Pebble APIs and platform behavior
- [references/drawing-guide.md](references/drawing-guide.md) for layout and bounds rules
- [references/animation-patterns.md](references/animation-patterns.md) for animation structure
- [checklists/project-structure.md](checklists/project-structure.md) for required files and manifest structure
- [checklists/visual-verification.md](checklists/visual-verification.md) for screenshot review
- [templates/animated-watchface.c](templates/animated-watchface.c) for animated watchfaces
- [templates/static-watchface.c](templates/static-watchface.c) for static or analog watchfaces
- [templates/weather-watchface.c](templates/weather-watchface.c) for watchfaces with web data
- [templates/pkjs-weather.js](templates/pkjs-weather.js) for phone-side weather fetching
- [templates/wscript.template](templates/wscript.template) for the preferred build file
- [templates/package.json.template](templates/package.json.template) for the preferred manifest

## Validation

- Run `python3 scripts/validate_project.py <project-path>` before build when creating a new app root.
- Build from the app root with `pebble build`.
- When emulator verification is in scope, use `pebble install --emulator <platform>`, `pebble screenshot --no-open --emulator <platform>`, and `pebble logs --emulator <platform>`.
- Do not consider the task complete if the manifest is invalid, the build fails, or the screenshot fails the visual checklist.
