# Free360

**A free, Fusion-style 3D CAD for Windows, built on FreeCAD.**

Free360 gives FreeCAD a modeling workflow that will feel familiar to Fusion 360 users: a ribbon, a browser tree, drag-to-orbit navigation and direct modeling tools. It works in inches or millimeters, following FreeCAD's unit setting.

> **Status: early.** Free360 is a fresh continuation of FullArcCAD (see Credits). It runs today from source on Windows with FreeCAD 1.1. A one-click installer and an Addon Manager listing are planned; see [docs/progress.md](docs/progress.md) and [docs/punch_list.md](docs/punch_list.md).

## Goals

- **Install and go.** One Windows download with FreeCAD included, so non-technical users never set up FreeCAD themselves.
- **Add-on for existing FreeCAD users.** The same code installs into the FreeCAD you already have.
- **Stays with FreeCAD.** Free360 sits on top of official FreeCAD and does not replace it.

## Try it now (from source)

1. Install **FreeCAD 1.1.x (64-bit, Windows)** from [freecad.org](https://www.freecad.org/downloads.php). Free360 needs the Python 3.11 that ships with FreeCAD 1.1.
2. Download this repository (green **Code** button → **Download ZIP**, then extract it) or clone it with Git.
3. Start FreeCAD with Free360. In PowerShell, from the repository folder:

   ```powershell
   & 'C:\Program Files\FreeCAD 1.1\bin\freecad.exe' "$PWD\source-runtime\FullArcCAD.FCMacro"
   ```

4. **Inches:** go to **Edit → Preferences → General → Units** and:
   - set Unit system to **Imperial decimal (in, lb)**;
   - set Number of decimals to **3**;
   - tick **Ignore project unit system and use the default**.

See [docs/user_guide.md](docs/user_guide.md) for more.

## Coming from Fusion 360

`.f3d` files only open in Fusion: the shapes inside are stored in Autodesk's private ShapeManager format. To bring a part over, open it in Fusion, choose **File → Export → STEP**, then open the STEP file in Free360. The shape comes over at the correct size; the Fusion timeline does not.

## Credits

- **FullArcCAD** by [victriokook](https://github.com/victriokook/fullarccad-downloads). Free360 started from its MIT source release (upstream commit `d081d44`). Most of the modeling tools here are their work.
- **FreeCAD** and its community: [freecad.org](https://www.freecad.org). FreeCAD is LGPL-licensed and installed separately.

Free360 is not affiliated with or endorsed by Autodesk. Fusion 360 is a trademark of Autodesk, Inc.

## License

MIT. See [LICENSE](LICENSE). The FullArcCAD and FluxCAD copyright notices are kept, as the license requires. For what the upstream MIT grant covers, see [OPEN-SOURCE.md](OPEN-SOURCE.md); for third-party components, see [source-runtime/THIRD_PARTY_NOTICES.md](source-runtime/THIRD_PARTY_NOTICES.md). The bundled SolidWorks reader keeps its own MIT notice.

## Contributing

Bug reports and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
