# API

Last updated: 2026-12-11

Free360 has no network API: it exposes no endpoints and calls none.

## Entry points

| Entry | What it does |
|---|---|
| `source-runtime/FullArcCAD.FCMacro` | Checks for Python 3.11, installs the Qt slot adapter (`builtins._fullarc_qt_slot`), then runs `FluxCAD.FCMacro` |
| `source-runtime/FluxCAD.FCMacro` | Imports and reloads the runtime modules, installs the glTF importer, and calls `fluxcad.start()` |
| `source-runtime/_fullarc_launch.py` | Entry point for the old FullArcCAD native installer. Needs the `FULLARCCAD_STATE_DIR` environment variable; not used when running from source. |

The planned workbench entry (`InitGui.py`, `Free360Workbench`) will be documented here when it lands.
