# Contributing to Free360

Last updated: 2026-12-11

Free360 is MIT licensed. Bug reports and focused pull requests are welcome.

## Reporting a bug

Include:
- the FreeCAD version (Help → About FreeCAD → Copy to clipboard);
- the Windows version;
- your unit setting (Edit → Preferences → General → Units);
- the steps to reproduce, what you expected, and what happened;
- a small model you can share publicly, if the bug involves a model.

## Pull requests

- **Keep it small.** One fix or feature per pull request. No unrelated reformatting or renaming.
- **Don't break what works.** Selection, undo/redo, parameter links and reopening saved documents must keep working.
- **Lengths:** FreeCAD stores lengths in millimeters. Show and read them through FreeCAD's unit setting; never hard-code "mm" or "in". See [docs/conventions.md](docs/conventions.md).
- **UI text** goes through `i18n.tr()`.
- **Notices:** keep the FullArcCAD and FluxCAD copyright notices and all third-party notices.
- **Testing:** test in a separate FreeCAD profile, using copies of your models. See [docs/conventions.md](docs/conventions.md#testing).

## Running from source

See [README.md](README.md#try-it-now-from-source). No compiler is needed. The Cython build recipes in `build/` are inherited from FullArcCAD and are not used by Free360.
