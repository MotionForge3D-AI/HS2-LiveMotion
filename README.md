# HS2 LiveMotion & Gimmick Pad (`v0.3.8`)

**MotionForge3D × AI** — Live keyframe recording, 2-slot vanilla gimmick shortcut pad, and 1-click direct **24/30fps MP4** export for **Honey Select 2 StudioNEOV2** (BepInEx 5.x).

![HS2 LiveMotion Demo](demo/HS2_LiveMotion_Demo.gif)

## Official Manual & Download
- **Interactive JP / EN Manual (GitHub Pages)**: [https://motionforge3d-ai.github.io/HS2-LiveMotion/](https://motionforge3d-ai.github.io/HS2-LiveMotion/)
- **Direct Download**: Grab **`HS2_LiveMotion_v0.3.8.zip`** from [Releases](https://github.com/MotionForge3D-AI/HS2-LiveMotion/releases).

---

## Features
- **Live 1-Track Recording** — Move any Studio item or character in real time and play gimmicks live with hand-shake smoothing (no tedious manual keyframing).
- **2-Slot Vanilla Gimmick Pad** — Equip HS2 vanilla *Item → Gimmick → No-Obj* gimmicks to **`X` / `V`** hotkeys (rebindable) with Toggle/Hold, Speed, Stroke Amplitude, Direction Invert, and continuous Move Controller-style **X / Y / Z axis dragging**.
- **1-Click Direct 24/30fps MP4 Export** — Streams straight into the bundled `ffmpeg.exe` binary. Zero PNG image spam, zero manual `.cmd` batch files.
- **Pre-Export Safety Check & Auto-Hide UI** — Prompts you to hide Studio UI (`Space`), hides plugin panels automatically, and shows real-time progress & ETA in the window title bar (`Esc` to cancel).
- **Built-in JP / EN UI** — Auto-detected on launch; toggle live via `[JP]` / `[EN]` in the window header or `F1` Configuration Manager.

---

## Installation (30 Seconds)
1. Download and extract **`HS2_LiveMotion_v0.3.8.zip`** from [Releases](https://github.com/MotionForge3D-AI/HS2-LiveMotion/releases).
2. Copy the `BepInEx` folder into your HoneySelect2 root folder (alongside `StudioNEOV2.exe`).
3. Confirm both files exist:
```text
<HS2>\BepInEx\plugins\HS2_LiveMotion.dll
<HS2>\BepInEx\plugins\HS2_LiveMotion\ffmpeg.exe
```
4. Launch `StudioNEOV2.exe`. Press **`Ctrl + Shift + M`** to show/hide the UI.

> **Uninstall:** Delete `BepInEx\plugins\HS2_LiveMotion.dll` and `BepInEx\plugins\HS2_LiveMotion\`. No batch files, no registry edits, no external mod dependencies.

---

## Third-Party Notice
Bundles an unmodified official **FFmpeg** executable (`ffmpeg.exe`) invoked as a separate CLI process for H.264 MP4 encoding. FFmpeg is licensed under LGPL/GPL — [https://ffmpeg.org/](https://ffmpeg.org/).
