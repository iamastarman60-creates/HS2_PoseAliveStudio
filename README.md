# HS2_PoseAliveStudio
PoseAliveStudio-by IamaStarMan — an all-in-one interactive posing, surface contact pinning, procedural life, and Timeline 1.5.6+ keyframe baker plugin for Honey Select 2 (StudioNEOV2).

<div align="center">

# PoseAliveStudio v1.0.0
**All-in-One Interactive Posing, Facial/Tongue Rigging, Soft-Body Physics, Animation & AI Studio Workbench for Honey Select 2 DX (`StudioNEOV2`)**

*by IamaStarman*

[![Release](https://img.shields.io/badge/Release-v1.0.0-38BDF8?style=for-the-badge)]([https://github.com/iamastarman60-creates/PoseAliveStudio/releases/latest](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases/tag/v1.0.0))
[![Game](https://img.shields.io/badge/Game-HS2%20DX%20%7C%20StudioNEOV2-1E293B?style=for-the-badge)](#requirements)
[![BepInEx](https://img.shields.io/badge/BepInEx-5.4%2B-10B981?style=for-the-badge)](#requirements)
[![HS2-Studio-MCP](https://img.shields.io/badge/Bundled-HS2--Studio--MCP%20v1.0.0-F59E0B?style=for-the-badge)](#ai-directed-studio-hs2-studio-mcp)

### [⬇️ Download PoseAliveStudio v1.0.0 (.zip)]([https://github.com/iamastarman60-creates/PoseAliveStudio/releases/latest](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases/tag/v1.0.0)) • [📖 Full User Guide](./PoseAliveStudio_v1.0.0_User_Guide.md)

</div>

> **Note:** This repository hosts official compiled releases and documentation only. Download **`HS2_PoseAliveStudio_v1.0.0.zip`** from the **[Releases](https://github.com/iamastarman60-creates/PoseAliveStudio/releases/latest)** page (ignore GitHub's automatic `Source code` archives).

---

## ✨ Highlights

PoseAliveStudio brings seven integrated StudioNEOV2 workspaces into one dockable dark-mode panel (`Shift + P`):

* **◈ `SCENE` — Safety Snapshots & 1-Click Revival:** Switch cleanly across `ANIME`, `Pure FK`, and `Hybrid FK+IK` without popping poses. Bring static cards to life in one click (`Calm`, `Intimate`, `Active`, `Intense`) and restore your original pose with `0.00 cm` drift.
* **✦ `POSE` — Grounded Assists, 3D Orient & Grips:** Sculpt without sliding feet using **Squat**, **Dance Hip Isolation**, **Yoga 4-Point**, and **Single-Leg** assists. Includes Direct 3D IK Steer, 4 Foot Roll presets (`Heel`/`Flat`/`Ball`/`Tip-Toe`), 3D Body Orientation + **Auto Floor Snap**, Mirror/Flip symmetry, instant Hand Grips, and native `.dat` export.
* **◉ `FACE` — Expressions, Gaze & Universal FK Tongues:** 7 presets, manual/camera eye gaze, full HS2 stock tongue articulation, **auto-scaled Bound FK Tongue rigging** with live jaw tracking (compatible with modded FK tongue items), micro-morphs (`Cheek Hollow`, `Lip Bite`, `Smirk`, signed asymmetric brows), and a direct `Raw Morphs` mixer.
* **◐ `SOFT` — Default-OFF Soft-Body Physics (`Squish`):** Real-time skin and layered garment deformation around hands, cheeks, props, and partner characters. Starts **OFF by default (`0.00 ms` CPU cost)** and flushes cleanly to `0.0 mm` when toggled off.
* **⊕ `PINS` & Universal 12-Zone Locks:** Surface-raycast **Self-Touch** with **Finger Auto-Wrap**, floor pins with millimeter nudge, global 12-Zone Body Locks, 2-Actor Align presets (`FaceToFace`, `BehindHug`, `Lap`), **Continuous Mounts**, and Camera / Mutual Partner **Head Aim-At**.
* **▶ `ANIM` — Key Poses, Rhythm, Gimmicks & Timeline Bake:** Capture key poses with 6 easing curves, play back in **Sequence** or beat-synced **Rhythm Mode**, layer **Procedural Life**, drive 3D **Gimmicks** with a live 3D scope, run BPM-synced **Oral Motion** loops, and **1-click bake to HS2 Timeline `1.5.6+`** for VideoExport MP4 rendering.
* **▤ `LIB` — Clips, `.dat` Mixer & Pose Bridge:** Save/reload reusable `.posealive.json` clips, blend specific body zones (e.g., Upper Body only) from existing HS2 `.dat` pose packs (`0–100%`), and import external `.posebridge.json` motion files.
* **⚡ Pro Workbench UX:** Wide (`980px`), Compact (`660px`), and Collapsed Pill (`476×42`) layouts, searchable `Ctrl+K` Command Palette, 3 high-contrast themes (Obsidian Prism, Warm Amber, Cool Cyan), and live UI scaling (`1.00x–1.45x`).

---

## 📋 Requirements

* **Honey Select 2 DX** (`StudioNEOV2.exe`)
* **BepInEx 5.4+**
* **HS2API** (`marco.kkapi`) & **BepisPlugins** (`ExtensibleSaveFormat`)
* **Optional:** Timeline `1.5.6+`, VideoExport `2.1.1+`, modded FK tongue props (e.g., *Blake's Naughty Tongue 1–3*)

---

## 🚀 Quick Installation

1. Go to **[Releases]([https://github.com/iamastarman60-creates/PoseAliveStudio/releases/latest](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases/tag/v1.0.0))** and download **`HS2_PoseAliveStudio_v1.0.0.zip`**.
2. Extract the **`BepInEx`** folder directly into your Honey Select 2 root directory (`<HS2_ROOT>`) so both plugins land at:
   ```text
   <HS2_ROOT>\BepInEx\plugins\PoseAliveStudio.dll
   <HS2_ROOT>\BepInEx\plugins\HS2_Studio_MCP.dll
