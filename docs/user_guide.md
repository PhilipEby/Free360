# Free360 user guide

Last updated: 2026-12-11

Free360 is early. This guide covers what works today, and grows as features land.

## Install (today: from source)

1. Install **FreeCAD 1.1.x for Windows (64-bit)** from [freecad.org](https://www.freecad.org/downloads.php).
2. Download Free360 (green **Code** button → **Download ZIP**) and extract it, for example to `Documents\Free360`.
3. Make a desktop shortcut:
   - **Target:** `"C:\Program Files\FreeCAD 1.1\bin\freecad.exe" "C:\Users\<you>\Documents\Free360\source-runtime\FullArcCAD.FCMacro"`
   - **Icon (optional):** `build\windows\FullArcCAD.ico`
4. Double-click the shortcut. FreeCAD opens with the Free360 ribbon.
5. **If the screen is in Japanese:** click the **設定 ▾** (Settings) button at the top of the window, then **表示言語 / Language → English**, then restart FreeCAD. A later version will follow FreeCAD's language automatically.

A proper installer, and an Addon Manager install, are coming.

## Set up inches

1. Go to **Edit → Preferences → General → Units**.
2. Set **Unit system** to **Imperial decimal (in, lb)**, so every length shows as decimal inches, e.g. `42.000 in`.
3. Set **Number of decimals** to **3** (as in Fusion).
4. Tick **Ignore project unit system and use the default**. Otherwise a file saved in mm keeps showing mm.

The other unit systems:
- **US customary** jumps between thou, inches, feet and yards depending on size.
- **Building US** shows feet and fractional inches (`3' 6-1/2"`).

> Free360's own panels still show mm in places while the inch work is underway. See the [punch list](punch_list.md).

## Moving around the model

- **Orbit:** drag the view cube in the top-right corner.
- **Face views:** click a face of the cube for a straight-on view.
- **Navigation styles:** Edit → Preferences → Display → Navigation.

## Bringing parts over from Fusion 360

Fusion's `.f3d` files can't be opened outside Fusion. In Fusion, open the design and choose **File → Export → STEP**, then open the `.step` file in Free360. The shape comes over at the correct size; the Fusion timeline does not.

## Undo a Free360 try-out

Free360 changes some FreeCAD preferences. To go back to plain FreeCAD:
- start FreeCAD normally, without the Free360 shortcut;
- if needed, restore a backup of `%APPDATA%\FreeCAD\v1-1\user.cfg` while FreeCAD is closed.
