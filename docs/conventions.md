# Conventions

Last updated: 2026-12-11

## Layout

| Path | What lives there |
|---|---|
| `source-runtime/` | All runtime code (Python), icons, templates, examples, translations |
| `source-runtime/model_*.py`, `*_values.py`, `*_geometry.py` | Geometry and calculation logic. No Qt widgets. |
| `source-runtime/*_panel.py`, `*_ui.py` | Panels and dialogs (Qt). They call the logic modules. |
| `source-runtime/ribbon.py` | Ribbon tabs and command wiring |
| `source-runtime/product_brand.py` | Display name (`APP_NAME`) and window-title branding |
| `build/` | Inherited FullArcCAD packaging recipes (not used yet) |
| `docs/` | Project documentation; designs go in `docs/design/YYYY-MM-DD-topic-design.md` |

## Code

- **Keep the split between logic and UI.** New logic goes in a module without Qt so it can be tested headless. The panel only reads input and shows results.
- **Units:**
  - FreeCAD stores lengths in mm internally.
  - Show lengths with the shared length formatter, and read typed lengths with the shared parser (see the [foundation design](design/2026-12-11-free360-foundation-design.md)). Both follow FreeCAD's unit setting. Never write `' mm'` or `' in'` into UI text.
  - Never re-read a rounded display value back into the model.
- **UI text:** every user-visible string goes through `i18n.tr()`. The existing code uses `tr('日本語', 'English')`. New strings may pass only English, and other languages then show the English text.
- **Settings:** keep the existing `BaseApp/Preferences/FluxCAD/*` group names so current users keep their settings.
- **Errors:** raise a specific error with a message the user can act on. Never catch everything and carry on.
- **Style:** match the style of the file you're editing. No unrelated reformatting or renaming in the same change.

## Testing

- **Never test against your real FreeCAD settings.** Use a scratch profile:

  ```powershell
  & 'C:\Program Files\FreeCAD 1.1\bin\freecadcmd.exe' --user-cfg C:\temp\fc-test\user.cfg --system-cfg C:\temp\fc-test\system.cfg path\to\test_script.py
  ```

- **Headless:** logic tests run under `freecadcmd`.
- **GUI:** for startup checks, launch `freecad.exe` with the same `--user-cfg`/`--system-cfg` options and a script that quits when it's done.
- **Models:** test with copies of models, never the originals.

## Git and pull requests

- **Branches:** `main` is the release line. Work happens on short branches, one pull request per change, reviewed and merged by the maintainer.
- **Upstream:** the `upstream` remote points at FullArcCAD (`victriokook/fullarccad-downloads`). Upstream says development is complete; if it ever posts new code, merge it into a branch and review it like any other change.
