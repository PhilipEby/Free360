# Deployment

Last updated: 2026-12-11

Free360 is a desktop add-on. It has no servers, CI or Docker.

## How it ships today

From source only. Users download or clone the repository and start FreeCAD with `source-runtime/FullArcCAD.FCMacro` (see [user_guide.md](user_guide.md)).

## Planned delivery

1. **FreeCAD add-on:**
   - `package.xml` at the repository root and a Free360 workbench;
   - installed with the Addon Manager, or by linking or copying the repository into `%APPDATA%\FreeCAD\v1-1\Mod\Free360`;
   - submitted to the Addon Manager catalog once proven.
2. **Standalone Windows installer:**
   - official FreeCAD 1.1.x, plus Free360 pre-installed;
   - FreeCAD branding (window title, splash screen, start workbench), plus default settings: Imperial decimal, 3 decimals, Fusion-style navigation;
   - FreeCAD's license texts included as required;
   - unsigned at first, so Windows will show a SmartScreen warning (More info → Run anyway). Code signing comes later.

## Releases

Not set up yet. When the add-on packaging lands:
- tag releases `vX.Y.Z`;
- attach the installer to the GitHub release;
- update `CHANGELOG.md`.
