# Dependencies

Last updated: 2026-12-11
Next monthly update check: **2027-01-11**

Free360 has no dependencies of its own to install. Everything it uses comes with FreeCAD.

| Dependency | Version tested | Where it comes from | Notes |
|---|---|---|---|
| FreeCAD | 1.1.4 | freecad.org installer | Supported range: 1.1.x. LGPL-2.1+. |
| Python | 3.11.14 | Bundled with FreeCAD 1.1 | The code requires exactly 3.11. |
| PySide6 / Qt | Bundled with FreeCAD 1.1 | FreeCAD | Imported as `PySide`. |
| numpy | 1.26.4 | Bundled with FreeCAD 1.1 | |
| fontTools | 4.61.1 | Bundled with FreeCAD 1.1 | Used for solid text. |
| pivy (Coin3D) | Bundled with FreeCAD 1.1 | FreeCAD | 3D view scene graph. |
| SolidWorks reader | Pinned copy in `source-runtime/solidworks_reader` | Vendored | Own MIT license; see its notice. |

## Update check (monthly)

1. Check freecad.org for a new 1.1.x patch release. Test Free360 on it in a scratch profile before recommending it.
2. Check `victriokook/fullarccad-downloads` for new commits.
3. Update the "Next monthly update check" date above.
