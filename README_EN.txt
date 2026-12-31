====================================================================
  HS2 LiveMotion & Gimmick Pad  v0.3.8
  For Honey Select 2 StudioNEOV2 (BepInEx 5.x)
====================================================================

[What is this plugin?]
A lightweight, standalone StudioNEOV2 plugin that lets you:
  1. Drive up to 2 HS2 vanilla "Item -> Gimmick -> No-Obj" gimmicks
     live via customizable hotkeys (default: X / V), with Toggle/Hold,
     speed, stroke amplitude, direction invert, and continuous X/Y/Z
     axis dragging (Move Controller-style).
  2. Record live movements & gimmick triggers in real time onto a
     1-track timeline with hand-shake smoothing (no manual keyframing!).
  3. Export directly to H.264 MP4 (24fps or 30fps) in one click using
     the bundled FFmpeg binary — no PNG image spam, no manual batch files.

Built-in UI Language: English / Japanese
  - Auto-detected on first launch (supports AutoTranslatorConfig.ini).
  - Switch live anytime with the [JP] / [EN] button in the header.
  - Also configurable via F1 (Configuration Manager) -> General -> Language.


[Installation]
1. Extract this archive.
2. Copy the "BepInEx" folder into your HoneySelect2 root folder
   (the folder containing StudioNEOV2.exe).
3. Verify these two files exist:
     <HS2>\BepInEx\plugins\HS2_LiveMotion.dll
     <HS2>\BepInEx\plugins\HS2_LiveMotion\ffmpeg.exe
4. Launch StudioNEOV2.exe.

* StudioNEOV2 ONLY (does not run in main game HoneySelect2.exe).
* No batch files (.cmd), no registry changes, no external mod dependencies.
* Safe to uninstall anytime: delete HS2_LiveMotion.dll and the
  HS2_LiveMotion folder inside BepInEx\plugins\.


[Quick Start (3 Steps)]
1. Select an item or character in the Workspace and click [+Bind Sel].
   The badge turns bright pink ("OK: <Name>") when locked.
2. (Optional) Click [+ Equip Gimmick] on Slot [1] (Key: X) or Slot [2] (Key: V)
   to attach a vanilla no-object gimmick (Spin, Piston, Bounce, etc.).
   - Hold & drag [X] / [Y] / [Z] horizontally to steer the gimmick axis
     without moving or rotating the target object itself.
   - Right-click [X] / [Y] / [Z] for a 45-degree step.
   - Click [0°] to reset the gimmick axis to world upright.
3. Click [● New REC], move the target or press X / V live, then stop REC.
   - Click [▶ Play] to preview with Loop & Smooth (hand-shake filter).
   - Hide Studio UI (Space key) and close Move Controller if open.
   - Select [24] or [30] FPS and click [Export 30fps MP4].
   - Confirm in the popup modal to start export!


[Shortcuts & Controls]
- Ctrl + Shift + M : Show / Hide LiveMotion UI
- X (default)      : Drive Gimmick Slot 1 (rebindable via [Set Key])
- V (default)      : Drive Gimmick Slot 2 (rebindable via [Set Key])
- Esc              : Cancel active MP4 export (or cancel key rebinding)
- Title Bar        : Shows live MP4 export progress & ETA while plugin UI
                     is automatically hidden during capture.


[Output Folder]
Exported MP4 files are saved to:
  <HS2>\UserData\cap\LiveMotion\
and automatically highlighted in Windows Explorer upon completion.


[Troubleshooting]
Q. Panels disappeared!
A. Press Ctrl + Shift + M, or click the [Open LiveMotion] pill in the
   bottom-left corner of the Studio window.

Q. Studio UI or Move Controller appeared inside the exported MP4.
A. The exporter captures the rendered screen directly. Press Space to
   hide HS2 Studio UI and close Move Controller before starting export.

Q. "ffmpeg.exe not found" error when exporting.
A. Ensure BepInEx\plugins\HS2_LiveMotion\ffmpeg.exe exists alongside
   HS2_LiveMotion.dll.


[Third-Party Notice & License]
This package bundles an unmodified official FFmpeg executable
(BepInEx\plugins\HS2_LiveMotion\ffmpeg.exe) invoked as a separate
command-line process for MP4 encoding.
FFmpeg is licensed under LGPL/GPL — see https://ffmpeg.org/ for details.

Disclaimer: Provided "as-is" without warranty. Use at your own risk.
Back up important Studio scenes before editing.
