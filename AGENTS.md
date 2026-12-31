# Croquis for Blender

The extension lives in `croquis_blender/`. Start with `croquis_blender/core/` for drawing behavior, `croquis_blender/ui.py` for panel controls and `croquis_blender/blender_manifest.toml` for the extension ID and minimum Blender version.

Build the ZIP with `python3 tools/build.py --blender /path/to/blender`. The README lists the headless checks for drawing and translations. Compare a saved camera view before and after the change, then install the ZIP in a fresh profile to check the panel.

**Blast radius and rollback** — a shared drawing change can affect several presets. Start with the changed style and one other preset on the same scene. Reinstalling the previous ZIP restores the extension. Keep a copy of the scene to compare settings saved in the file.
