# Punch list

Last updated: 2026-12-11

Known issues and remaining work, most important first. When an item is fixed, move it to [progress.md](progress.md) and [../CHANGELOG.md](../CHANGELOG.md).

## Must fix (foundation)

- [ ] **Millimeters only.** Every length box and message is hard-coded to mm:
  - 65 files use number boxes (about 91 boxes, of which about 12 are angles);
  - 50 hard-coded `' mm'` suffixes in 43 files;
  - about 115 messages print "mm";
  - `parameters.py` treats a bare length as mm.

  Plan: [design](design/2026-12-11-free360-foundation-design.md) section B.
- [ ] **Measure labels overlap.** FreeCAD's measure tool draws labels on top of each other. FullArcCAD's own measure is a mm-only popup. Plan: design section C. Also report the overlap to FreeCAD.
- [ ] **Starts only as a macro.** Needs packaging as a FreeCAD add-on/workbench (design section A).
- [ ] **Still branded FullArcCAD.** The window title reads "FullArcCAD — FreeCAD 1.1.4". Branding is set in `source-runtime/product_brand.py`.
- [ ] **Opens in Japanese on a fresh install.** `i18n.py` defaults `FluxCAD/Language` to `'ja'`. It should follow FreeCAD's language and default to English (design section A). Workaround: 設定 ▾ (Settings) → 表示言語 / Language → English, then restart.

## Should fix

- [ ] **Python 3.11 is required, and a mismatch shows a raw error.** Starting on a FreeCAD without Python 3.11 raises a plain `RuntimeError`. It should show a friendly message instead.
- [ ] **Ctrl+S is taken over.** `save_guard.py` replaces FreeCAD's save behavior. Review it against normal FreeCAD saving.
- [ ] **Files depend on Free360.** Files that contain Free360 feature objects need Free360 installed to recompute fully. Document this, and check how such files behave in plain FreeCAD.
- [ ] **Remaining tools in mm:** the rest of the length boxes, the CSV exports (bend table, parameters) and the CAM panels are still mm.
- [ ] **Translations:** re-translate the messages that change for units in the 8 non-English catalogs (de, es, fr, it, ko, pt-BR, zh-CN, zh-TW). Until then they show English.

## Later

- [ ] **Standalone installer:** a Windows installer that bundles FreeCAD 1.1.x and sets Free360 as the start workbench, with inch defaults.
- [ ] **Addon Manager:** submit to the FreeCAD Addon Manager catalog.
- [ ] **Code signing** for the installer, to avoid the Windows SmartScreen warning.
- [ ] **Leaving Fusion guide:** how to bulk-export STEP files from Fusion.
- [ ] **Sheet metal** is basic (see `source-runtime/INDEPENDENT-SHEETMETAL.md`).
- [ ] **SolidWorks import** is experimental.
- [ ] **Old build recipes:** the Linux packaging recipe in `build/linux` is stale, and the Cython build in `build/windows` isn't needed.
