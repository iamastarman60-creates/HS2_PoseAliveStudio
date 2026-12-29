<div align="center">

# PoseAliveStudio v1.0.1
**All-in-One Interactive Posing, Facial/Tongue Rigging, Soft-Body Physics, Animation & AI Studio Workbench for Honey Select 2 DX (`StudioNEOV2`)**

*by IamaStarman*

[![Release](https://img.shields.io/badge/Release-v1.0.1-38BDF8?style=for-the-badge)](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases#release-v1.0.1)
[![Game](https://img.shields.io/badge/Game-HS2%20DX%20%7C%20StudioNEOV2-1E293B?style=for-the-badge)](#requirements)
[![BepInEx](https://img.shields.io/badge/BepInEx-5.4%2B-10B981?style=for-the-badge)](#requirements)
[![HS2-Studio-MCP](https://img.shields.io/badge/Bundled-HS2--Studio--MCP%20v1.0.0-F59E0B?style=for-the-badge)](#ai-directed-studio-hs2-studio-mcp)

### [⬇️ Download PoseAliveStudio v1.0.1 (.zip)](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases#release-v1.0.1) • [📖 Complete User Guide (PDF)](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/blob/main/PoseAliveStudio%20v1.0.0%20%E2%80%94%20Complete%20User%20Guide.pdf) • [🤖 PoseBridge v3 AI Prompt](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/blob/main/PoseBridge_v3_AI_Prompt.md)

</div>

> **Download Note:** This repository hosts official compiled releases and documentation only. Download **`HS2_PoseAliveStudio_v1.0.1.zip`** from the **[Releases](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases#release-v1.0.1)** page *(ignore GitHub's automatic `Source code` archives, which only contain documentation files)*.

> **🛠️ Latest Update (`v1.0.1`):** Fixed left-click lockout in BepInEx `ConfigurationManager` (`F1`) and other IMGUI plugins when PoseAliveStudio is open, added PAS-scoped `hotControl` cleanup, paused Surface Contact Picker while `F1` is open, and hardened modal popover input guards.

---

## ✨ Highlights

PoseAliveStudio unifies seven StudioNEOV2 workspaces inside one dockable dark-mode workbench (`Shift + P`):

* **◈ `SCENE` — Safety Snapshots & 1-Click Revival:** Switch cleanly across `ANIME`, `Pure FK`, and `Hybrid FK+IK` without popping poses. Bring static Studio cards to life in one click (`Calm`, `Intimate`, `Active`, `Intense`) and restore your original pose with `0.00 cm` drift.
* **✦ `POSE` — Grounded Assists, 3D Orient & Hand Grips:** Sculpt without sliding feet using **Squat**, **Dance Hip Isolation**, **Yoga 4-Point**, and **Single-Leg** assists. Includes Direct 3D IK Steer, 4 Foot Roll presets (`Heel` / `Flat` / `Ball` / `Tip-Toe`), 3D Body Orientation + **Auto Floor Snap**, Mirror/Flip symmetry, instant Hand Grips, and native `.dat` export.
* **◉ `FACE` — Expressions, Gaze & Universal FK Tongues:** 7 expression presets, eye gaze modes, built-in HS2 stock tongue controls, **auto-scaled Bound FK Tongue rigging** with live jaw tracking (compatible with modded FK tongue items), micro-morphs (`Cheek Hollow`, `Lip Bite`, `Smirk`, signed asymmetric brows), and a direct `Raw Morphs` mixer.
* **◐ `SOFT` — Default-OFF Soft-Body Physics (`Squish`):** Real-time skin and layered garment deformation around hands, cheeks, props, and partner characters. Starts **OFF by default (`0.00 ms` CPU cost)** and flushes cleanly to `0.0 mm` in a single frame when toggled off.
* **⊕ `PINS` & Universal 12-Zone Locks:** Surface-raycast **Self-Touch** with **Finger Auto-Wrap**, floor pins with millimeter nudge, global 12-Zone Body Locks, 2-Actor Align presets (`FaceToFace`, `BehindHug`, `Lap`), **Continuous Mounts**, and Camera / Mutual Partner **Head Aim-At**.
* **▶ `ANIM` — Key Poses, Rhythm, Gimmicks & Timeline Bake:** Key pose CRUD with 6 easing curves, **Sequence** and BPM-synced **Rhythm** playback, **Procedural Life**, 3D **Gimmicks** with live 3D Scope, **Oral Motion** loops, and **1-click HS2 Timeline `1.5.6+` Keyframe Baking** for VideoExport MP4 rendering.
* **▤ `LIB` — Saved Clips, `.dat` Mixer & Pose Bridge:** Save/reload reusable `.posealive.json` clips, blend specific body zones (e.g., Upper Body only) from existing HS2 `.dat` pose packs (`0–100%`), and import external `.posebridge.json` motion files generated with the **[PoseBridge v3 AI Prompt](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/blob/main/PoseBridge_v3_AI_Prompt.md)**.
* **⚡ Studio Pro UX:** Wide (`980px`), Compact (`660px`), and Collapsed Pill (`476×42`) modes, searchable `Ctrl+K` Command Palette, 3 high-contrast themes (**Obsidian Prism**, **Warm Amber**, **Cool Cyan**), and live UI scaling (`1.00x–1.45x`).

---

## 📋 Requirements

* **Honey Select 2 DX** (`StudioNEOV2.exe`)
* **BepInEx 5.4+**
* **HS2API** (`marco.kkapi`) & **BepisPlugins** (`ExtensibleSaveFormat`)
* **Optional:** Timeline `1.5.6+`, VideoExport `2.1.1+`, modded FK tongue props (e.g., *Blake's Naughty Tongue 1–3*)

---

## 🚀 Quick Installation

1. Open the **[Releases](https://github.com/iamastarman60-creates/HS2_PoseAliveStudio/releases#release-v1.0.1)** page and download **`HS2_PoseAliveStudio_v1.0.1.zip`**.
2. Extract the **`BepInEx`** folder directly into your Honey Select 2 root directory (`<HS2_ROOT>`) so both plugins land at:
   ```text
   <HS2_ROOT>\BepInEx\plugins\PoseAliveStudio.dll
   <HS2_ROOT>\BepInEx\plugins\HS2_Studio_MCP.dll
