# Security

Last updated: 2026-12-11

Free360 runs locally inside FreeCAD. It has no accounts, logins, servers or API keys, and it makes no network calls.

## What to keep in mind

- **Full user permissions.** Free360 is Python running inside FreeCAD with the user's permissions. Only install it from this repository or its releases.
- **Opening files from strangers:**
  - FreeCAD documents can reference Python feature classes. Opening a `.FCStd` file loads the Free360 or FreeCAD classes it names, so only open models from sources you trust, as with any FreeCAD file.
  - STEP, IGES, mesh, glTF and SolidWorks files are read by FreeCAD or by the bundled readers. The SolidWorks reader is experimental; treat SolidWorks files from unknown sources with care.
- **Helper process.** `solidworks_brep.py` starts a helper process with a timeout when importing SolidWorks geometry. No other process launching.
- **Installer.** The installer will be unsigned at first. Publish its checksum (SHA-256) with each release so users can verify the download.

## Reporting a security problem

Open a GitHub issue that describes the impact. Leave exploit details out of it and ask for a private contact.
