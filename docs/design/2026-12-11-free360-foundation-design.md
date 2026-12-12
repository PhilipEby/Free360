# Free360 foundation design: add-on packaging, decimal inches, measure panel

Last updated: 2026-12-11
Status: draft for owner approval

## Why

Free360 should let someone who isn't technical replace most of Fusion 360 with free software. It builds on FreeCAD and on FullArcCAD, a Fusion-style FreeCAD add-on released under the MIT license.

The first user is the maintainer, who works in inches and is moving off Fusion now. Free360 has to work for him first, and every decision has to keep it on track to become:

1. a FreeCAD add-on that existing FreeCAD users install from the Addon Manager;
2. a single Windows download that bundles FreeCAD, so new users never have to set FreeCAD up themselves.

## Where the code stands (upstream commit d081d44)

- **Size:** 434 Python modules, about 85,000 lines. Geometry logic lives mostly in `model_*.py`, `*_values.py` and `*_geometry.py`; UI lives in `*_panel.py` and `*_ui.py`.
- **Startup:**
  - `source-runtime/FullArcCAD.FCMacro` requires Python 3.11 and sets up `builtins._fullarc_qt_slot`.
  - It then runs `FluxCAD.FCMacro`, which imports and reloads about 60 modules and calls `fluxcad.start()`.
  - Today the user has to run it as a macro: a desktop shortcut passes the macro to `freecad.exe`.
- **Branding:** handled in one place, `product_brand.py` (`APP_NAME`, which sets the window-title prefix and the dialog titles). Settings are stored under `BaseApp/Preferences/FluxCAD/*`.
- **Units:** every length is hard-coded to millimeters.
  - 65 files use `QDoubleSpinBox`, about 91 boxes, of which about 12 are angles.
  - 50 hard-coded `' mm'` suffixes in 43 files.
  - About 115 messages print "mm".
  - `parameters.py` maps length to `mm`.
  - Shared box factories: `TransformPanel.number` (used about 21 times), `drawing.spin` and `extrude_panel.spin`. `drag_move.py` builds its own X/Y/Z boxes.
- **Measure:** the ribbon offers FreeCAD's own `Std_Measure`, whose labels can draw on top of each other in the 3D view. It also offers a FullArcCAD popup that shows bounding size and volume in mm.
- **Verified 2026-12-11:** FullArcCAD starts on FreeCAD 1.1.4 (Python 3.11.14), with window title "FullArcCAD — FreeCAD 1.1.4", and creates a document and solid without errors.

## Goals for this phase

1. **Add-on:** Free360 installs as a normal FreeCAD add-on and starts without any macro.
2. **Branding:** the app says "Free360" wherever FullArcCAD branding shows today, and credits FullArcCAD.
3. **Units:** the tools used every day show and accept decimal inches whenever FreeCAD's unit setting is an inch system.
4. **Measure:** a Fusion-style measure panel lists results in a panel instead of stacking labels in the 3D view.

## Non-goals for this phase

- The standalone Windows installer. It is the next phase, and the packaging here is built so it can reuse it.
- Submitting to the Addon Manager catalog. That happens after the packaging is proven.
- Mac and Linux.
- Opening `.f3d` files. They store shapes in Autodesk ShapeManager format, which isn't public. The supported route is STEP export from Fusion.
- Code signing.
- Renaming internal modules or settings groups (`fluxcad`, `FluxCAD/*`). Renaming them adds risk and pays nothing back.
- Converting every length box. This phase covers the daily tools; the rest is the next phase.
- Re-translating the 8 non-English catalogs for messages that change.

## Anti-goals (would be a failure even if it "works")

- **Breaking away from FreeCAD.** Free360 does not modify or rebuild FreeCAD itself. A problem in FreeCAD gets a workaround inside Free360 and a report to FreeCAD.
- **Hard-coding inches.** Free360 follows FreeCAD's own unit setting. Metric users must keep working.
- **Silently changing a model's size.** Example: re-reading a rounded display value back into the model.
- **Losing undo, redo, the selection, or parameter links** in any tool that gets touched.

## Constraints

- Windows; FreeCAD 1.1.x, tested on 1.1.4. FullArcCAD requires Python 3.11.
- FreeCAD stores every length in millimeters internally. Units only change what is displayed and how typed text is read.
- Testing uses a scratch FreeCAD profile (`--user-cfg`, `--system-cfg`) and never the maintainer's real settings.
- The MIT notices for FullArcCAD and FluxCAD and all third-party notices stay intact.
- The repository is public.

## Approaches considered

**Starting Free360**

| Option | Trade-off | Chosen |
|---|---|---|
| A FreeCAD workbench named "Free360" that works as a launcher, plus FreeCAD's own "start up workbench" preference | Uses the standard FreeCAD mechanisms. Plain FreeCAD stays reachable through the existing "Return to FreeCAD standard UI" command, and the standalone installer only has to change that one preference. | **Yes** |
| Start automatically from `InitGui.py` every time FreeCAD opens | Simple, but it takes over FreeCAD for every add-on user and leaves no way back to plain FreeCAD short of uninstalling. | No |
| Keep the macro and the shortcut | Can't be installed from the Addon Manager. | No (the try-out shortcut stays until packaging lands) |

**Inch input and display**

| Option | Trade-off | Chosen |
|---|---|---|
| A unit-aware subclass of `QDoubleSpinBox` whose `value()` and `setValue()` stay in mm | Call sites barely change: swap the factory and the panel code stays the same. | **Yes** |
| FreeCAD's native `Gui::QuantitySpinBox` | Native look and expressions, but it changes the API at every call site and touches far more code. | No |
| A separate Free360 inch setting | Duplicates FreeCAD's setting, so the two would disagree. | No |

**Measuring**

| Option | Trade-off | Chosen |
|---|---|---|
| A new Free360 measure panel: results in a list, one simple line drawn in the 3D view | Fusion-style and fully under our control. | **Yes** |
| Patch how FreeCAD's measure tool displays | Means changing FreeCAD itself, which is an anti-goal. Report the overlap bug to FreeCAD instead. | No |
| Keep FullArcCAD's popup | Modal, mm only, not Fusion-like. | No |

## Design

### A. Add-on packaging and branding

- **Layout:** `package.xml` at the repository root (Addon Manager metadata: name Free360, MIT, Windows, FreeCAD ≥ 1.1, < 1.2) declares a workbench whose code lives in `source-runtime/`.
- **The workbench is a launcher:**
  - `InitGui.py` registers `Free360Workbench`. Activating it runs the existing startup path (the same steps as `FullArcCAD.FCMacro`) once per session.
  - Free360 does not try to stay the active workbench. As today, it switches between FreeCAD's Part, Sketcher, Surface and TechDraw workbenches internally (`fluxcad.py` activates `PartWorkbench` at start), hides the other toolbars, and hides the menu bar.
  - **Leaving:** the existing ribbon command "Return to FreeCAD standard UI" (`Workspace.restore()`).
  - **Coming back:** picking Free360 in the workbench list again. Verify that `restore()` leaves the workbench list and menus usable; that is part of the builder's check on clean shutdown below.
- **Python version check:** if FreeCAD's Python isn't 3.11, the user gets a plain-language message naming the supported FreeCAD version, not a traceback.
- **Language:**
  - Free360 follows FreeCAD's own language setting (`General/Language`). It uses English when that setting is unset or names a language Free360 has no catalog for.
  - Today FullArcCAD defaults to Japanese (`i18n.py`, `FluxCAD/Language` defaults to `'ja'`). The Free360 language menu keeps working and, as now, also sets FreeCAD's language.
- **Starting automatically:** this uses FreeCAD's own preference (Preferences → General → "Start up workbench" / `AutoloadModule`), so there is one source of truth. The maintainer sets it to Free360; the future standalone installer sets it by default.
- **Maintainer install:** a directory junction from `%APPDATA%\FreeCAD\v1-1\Mod\Free360` to the working copy, so code changes take effect on restart. This replaces the try-out shortcut.
- **Branding:**
  - `product_brand.APP_NAME = 'Free360'`, giving the window title "Free360 — FreeCAD 1.1.4".
  - New workbench icon; a placeholder is acceptable.
  - The About and README text credits FullArcCAD.
  - Settings groups keep their `FluxCAD/*` names.

### B. Decimal inches

- **Free360 mirrors FreeCAD's schema:**
  - Boxes and messages show exactly what FreeCAD's own displays show for the active schema.
  - With the recommended setting, Imperial decimal, that means decimal inches everywhere.
  - Free360 does not force decimal inches under other schemas. Otherwise its boxes would disagree with FreeCAD's own dialogs.
- **Pure helpers** (no Qt), in a new module `length_units.py`:
  - `format_length(mm) -> str`: formats through FreeCAD's active unit schema and decimals setting.
  - `parse_length(text) -> float` (mm):
    - accepts anything FreeCAD's quantity parser accepts (e.g. `2 in`, `2"`, `1/2"`, `3'6"`, `50 mm`, `0.5 ft`), plus a bare number;
    - raises `ValueError` on bad text, with no guessing.
  - A bare number means the schema's main length unit:

    | Schema | Bare number means |
    |---|---|
    | Standard, FEM, Metric small parts | mm |
    | MKS, Meter decimal | m |
    | Building Euro | cm |
    | US customary, Imperial decimal, Building US | in |
    | Imperial civil | ft |

  - **Round-trip test:** for every schema, the text `format_length` produces must parse back to the same value within display precision. If FreeCAD's parser can't read one schema's output (for example Building US fractions), boxes under that schema show decimal inches (or mm for metric) instead. Record that choice in this document.
- **Qt box**, in a new module `length_box.py`: `LengthSpinBox(QDoubleSpinBox)`.
  - `value()`, `setValue()`, `setRange()` and the signals stay in mm, so callers don't change.
  - Display and parsing go through `length_units`.
  - **No-drift rule:** if the text hasn't changed since it was displayed, the stored mm value is kept as-is and never re-parsed from the rounded text.
  - Internal precision is separate from display decimals.
- **Phase 1 tools:**
  - the three shared factories (`TransformPanel.number`, `drawing.spin`, `extrude_panel.spin`);
  - the shared values dialog `Workspace.values()` in `fluxcad.py`. It serves Box, Cylinder, Rectangle sketch, Move solid and Edit extrusion, and drop its "units: mm" note;
  - Move (`drag_move.py`), Extrude, Hole and Fillet/Chamfer (`edge_panel.py`);
  - the sketch grid-spacing box in `sketch_panel.py`. Under an inch schema its 0.1/0.5/1 mm preset buttons become 1/16, 1/8 and 1/4 in;
  - the status and result messages in those same tools, via `format_length`.
- **Not needed:** FreeCAD's own Sketcher dimension dialog already follows the unit setting.
- **Translations:**
  - A message whose text changes to become unit-aware gets a new lookup key, so the 8 non-English catalogs show English for that message until it is re-translated. That is accepted for this phase; re-translation is on the punch list.
  - Japanese shows its source text, as now.
- **Left alone:** angle boxes and count boxes.
- **Next phase:** the remaining length boxes, the other messages, `parameters.py` units, and CSV exports. DXF already declares mm in its header and stays as it is.

### C. Measure panel

- **Opening it:**
  - The new panel replaces `native_measure` (FreeCAD's `Std_Measure`) as the default "Measure" in the ribbon's Inspect groups. The keyboard shortcut is I, as in Fusion.
  - FreeCAD's own measure tool stays reachable through command search.
- **The existing popup stays:** FullArcCAD's `measure` popup keeps its job for meshes and for adding up the bounds and volumes of 3 or more bodies. It is relabeled "Body Properties", and its numbers go through `format_length`.
- **Picking:**
  - A filter at the top of the panel chooses between "Faces, edges, points" (the default) and "Bodies" (a click picks the whole body), like Fusion's selection filter.
  - First pick, then an optional second pick. Results update right away. "Restart" clears the picks; Esc closes the panel.
- **Results with one pick:**
  - Edge: length, plus radius and diameter if it's circular.
  - Face: area, plus radius if it's cylindrical.
  - Vertex: X/Y/Z.
  - Body: bounding size X/Y/Z and volume.
- **Results with two picks:**
  - minimum distance, and ΔX/ΔY/ΔZ between the two closest points;
  - the angle, for two straight edges or two flat faces;
  - the center-to-center distance, for two circles.
- **Display:**
  - All lengths, areas and volumes are formatted through FreeCAD's unit setting, at FreeCAD's decimals.
  - Each row has a Copy button.
  - The 3D view gets one line between the closest points with dots at its ends, and no text labels. It is removed when the panel closes.
- **Not saved:** measurements are not stored in the document; Fusion's measure is temporary too.
- **Code split:** the math goes in `measure_geometry.py` (pure Part functions, testable headless) and the panel in `measure_panel.py`, following the existing split between logic and UI files.

## Testing

- **Headless tests** run under `freecadcmd` with a scratch profile.
  - Units:
    - `parse_length` and `format_length` for the Standard, US customary, Imperial decimal and Building US schemas;
    - bare numbers;
    - bad input raising errors;
    - no drift, e.g. 10 mm shown as `0.394 in` and left unedited stays 10 mm.
  - Measure: known distances, angles, radii and areas on generated boxes and cylinders.
- **Startup smoke test:** start the GUI in a scratch profile, check the window title starts with "Free360 —", create a part, and quit.
- **Manual checklist** for the maintainer for each touched tool: type `2`, `2 in` and `1/2"`; undo and redo; reopen the saved file.

## Order of work (one pull request each)

1. Packaging and branding (A).
2. Decimal inches, phase 1 (B).
3. Measure panel (C).

## Left to the builder

- **Packaging files:** the exact `package.xml` fields and `InitGui.py` structure that FreeCAD 1.1's module loader and the Addon Manager expect. Verify against FreeCAD 1.1.4 itself.
- **Leaving the workbench:** whether `fluxcad` can shut down cleanly when the user switches away from it. If it can't, say plainly that switching back to plain FreeCAD needs a restart; don't leave half-restored UI.
- **Which boxes to swap:** the exact list of length boxes in the phase 1 tools. Trace them from the factories and the panels, and classify each box as a length, an angle or a count.
- **Layout and look:** the workbench icon art, and the measure panel's layout within the existing floating-panel style (`floating_panel.py`).
