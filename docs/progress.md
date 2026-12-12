# Progress

Last updated: 2026-12-11

## Current status

Free360 is the FullArcCAD source (upstream commit `d081d44`), unchanged, plus Free360 documentation. It runs from source on Windows with FreeCAD 1.1.4.

## Done

### 2026-12-11
- **Repository:** created `PhilipEby/Free360` from FullArcCAD's MIT source release, with upstream history kept. `upstream` points at `victriokook/fullarccad-downloads`.
- **Startup test:** confirmed in a scratch FreeCAD profile. FreeCAD 1.1.4 with Python 3.11.14 starts, the window title is "FullArcCAD — FreeCAD 1.1.4", and a new document with a box builds without errors.
- **Docs:** README, contributing guide, user guide, conventions, punch list, and the foundation design (`docs/design/2026-12-11-free360-foundation-design.md`).

## In progress

- **Maintainer try-out:** running FullArcCAD as-is on real parts, to list what needs fixing first.
- **Foundation design:** waiting for owner approval.

## Next

1. Add-on packaging and Free360 branding: starts as a FreeCAD workbench, with no macro.
2. Decimal inches in the daily tools (Move, Extrude, Hole, Fillet/Chamfer, sketch dimensions, transform and drawing panels).
3. Fusion-style measure panel.
4. Standalone Windows installer with FreeCAD bundled.
