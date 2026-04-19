# Pebble Watchface Skill for Codex

Generate complete, buildable Pebble smartwatch watchfaces with Codex, the Pebble SDK, and QEMU emulator testing.

## Get Started

```bash
git clone https://github.com/gadzbi123/pebble-watchface-agent-skill-dev.git
cd pebble-watchface-agent-skill-dev
codex
```

Then ask:

```text
$pebble-watchface create an animated underwater watchface with fish and bubbles
```

Codex uses the local skill and repo guidance to handle design, code generation, build, emulator testing, and screenshot verification.

## What This Repo Contains

- A local Codex skill at `skills/pebble-watchface/`
- Pebble templates and helper scripts for generating watchfaces
- Sample Pebble projects under `samples/projects/`
- Tutorial stages under `tutorials/c-watchface-tutorial/`
- Repo-level Codex guidance in `AGENTS.md`

## Local Skill Layout

```text
skills/pebble-watchface/
├── SKILL.md
├── checklists/
│   ├── project-structure.md
│   └── visual-verification.md
├── references/
│   ├── pebble-api-reference.md
│   ├── animation-patterns.md
│   └── drawing-guide.md
├── scripts/
│   ├── create_project.py
│   ├── generate_uuid.py
│   ├── validate_project.py
│   ├── create_app_icons.py
│   └── create_preview_gif.py
└── templates/
    ├── animated-watchface.c
    ├── static-watchface.c
    ├── weather-watchface.c
    ├── pkjs-weather.js
    ├── package.json.template
    └── wscript.template
```

## Workflow

1. Use `samples/projects/` and `tutorials/c-watchface-tutorial/` as Pebble references.
2. Use `skills/pebble-watchface/checklists/project-structure.md` before the first build.
3. Build from the app root with `pebble build`.
4. Use `skills/pebble-watchface/checklists/visual-verification.md` before calling emulator output complete.

## Requirements

- Codex CLI
- Pebble SDK
- QEMU for emulator testing
- Python 3 with Pillow for icon or GIF generation

## Default Target

The default target is `emery` (Pebble Time 2, 200x228, color rectangular display). Add other platforms only when the user asks for them.

## Reference Projects

- `samples/projects/lightsaber-duel/` for an `emery`-only project
- `samples/projects/castle-watchface/` for a minimal C-only structure
- `tutorials/c-watchface-tutorial/part1/` for basic time/date structure
- `tutorials/c-watchface-tutorial/part4/` for `pkjs` plus weather data

## License

This skill and its templates are provided for creating Pebble watchfaces. Individual watchfaces created from it remain yours.
