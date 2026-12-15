<h1 align="center">Movavi Video Editor 2025 Plus - Video Editing and Effects Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Movavi Video Editor 2025 Plus - video editor, effects pack, timeline editing, format export</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Movavi Video Editor 2025 Plus on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://brooksrekha.github.io/movavi-video-editor-2025-plus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added hardware-accelerated HEVC export on Intel Arc and NVIDIA GPUs, selectable from the Export dialog under Advanced settings.
* Fixed timeline stutter when scrubbing projects with more than 40 video tracks and background music.
* Improved proxy generation so 4K and 8K footage loads faster in the media bin and preview monitor.
* Removed the legacy DVD burn preset that required an external codec pack; DVD export now uses the built-in encoder.
* Added a Reset to Defaults button in Effects and Transitions panels so accumulated favorites can be cleared in one click.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2025.4.0 | 2025-11-18 | HEVC GPU export, proxy speedup, timeline scrub fix |
| 2025.3.2 | 2025-09-30 | Audio ducking improvements, MP4 export fix |
| 2025.3.0 | 2025-08-12 | New titles pack, faster project save, color LUT import |
| 2025.2.1 | 2025-06-24 | Green screen edge fix, timeline zoom behavior |
| 2025.2.0 | 2025-05-06 | Motion tracking update, 4K preview scaling, UI refresh |

## Core features
​
* Cut, trim, split, and reorder clips on a multi-track timeline with ripple and magnetic snapping.
* Apply transitions, filters, titles, and callouts from the built-in Effects library.
* Chroma key, motion tracking, and background removal for green screen footage.
* Adjust color with exposure, white balance, curves, and LUT import for camera profiles.
* Record voiceover and screen capture directly inside the editor.
* Export to MP4, AVI, MOV, MKV, and WebM with per-platform presets, plus audio-only output.
* Batch-process multiple projects with saved export templates.
* Undo history and autosave keep project files recoverable after a crash.

## Migration from previous versions

Version 2025.x keeps the same .mep project file format used in 2024, so existing projects open without conversion. Two things change for returning users: custom export presets are now stored per user profile instead of the shared ProgramData folder, and the older DVD burn workflow has been replaced by the built-in encoder, so saved DVD presets need to be rebuilt once. Third-party codec packs are no longer required and can be uninstalled.
​
Before upgrading, open Movavi Video Editor 2024 and use File > Export > Preset Backup to write your custom export presets to a folder on your D: drive or a USB stick. Install 2025 Plus over the existing installation, then go to File > Export > Preset Restore and point it at the backup folder. Keep the backup until you have confirmed that HEVC and 4K projects open and export correctly. If you also keep titles and audio in a custom folder outside the app, that folder is left untouched by the upgrade.

## FAQ

### Does the 2025 version still open projects saved in 2024 or earlier?

Yes. Both 2024 and 2025 use the same .mep container, and older projects open with their timeline, effects, and export settings intact. Projects saved by 2025 are not backward compatible with 2024, so keep a copy of the 2024 project before editing.

### Why does my HEVC export look slow with the new hardware encoder enabled?

Hardware encoding depends on the GPU and driver. Update your graphics driver first, then check Advanced settings in the Export dialog. If the encoder is unavailable, the app falls back to software encoding, which is slower but still produces the same file.

### Where did the custom export presets go after the upgrade?
​
Presets now live in your user profile instead of the shared ProgramData location. Restore them with File > Export > Preset Restore, using the backup you made before upgrading. Presets that were never backed up cannot be recovered automatically.

### Can I record a voiceover while the screen capture is running?

Yes. Start screen capture, then open the Audio Recorder from the toolbar and arm the microphone track. The recording is placed on a new audio track aligned to the timeline position where you started capture.

## Notes

Movavi and Movavi Video Editor are trademarks of Movavi Software Limited. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page describes release content for the 2025 Plus edition; feature availability and behavior can differ between builds and editions.

<!-- m:057ecbe2b0 -->

