<h1 align="center">Filmlight Baselight Editions - Scene-Referred Colour Grading Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Filmlight Baselight Editions - colour grading plugin, scene-referred colour management, film grade toolset, timeline round-trip</i></p>

<p align="center"><img src="./assets/cover.png" alt="Filmlight Baselight Editions on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://harold-online1663.github.io/filmlight-baselight-editions/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a render-free round-trip for DaVinci Resolve and Adobe Premiere Pro timelines, exporting grade metadata as BLG and sidecar files without baking frames.
* Fixed Base Grade highlight roll-off producing banding on 10-bit DPX sequences when the exposure track was animated past plus four stops.
* Improved DBS saturation and hue controls so parameter drags redraw the viewer at full resolution instead of dropping to proxy.
* Updated the bundled ACES and ARRI LogC4 colour space definitions to the current revision, with automatic remapping of existing grades.
* Removed the legacy 32-bit helper process, which retires the old Floating Point Bridge menu entry and its registry keys.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Render-free round-trip, Base Grade banding fix, ACES update |
| 2026.1 | 2026-01-14 | New Look Creator curves, viewer proxy rework, startup speed |
| 2025.4.2 | 2025-11-06 | EXR half-float import fix, cache cleanup on exit |
| 2025.4.1 | 2025-10-21 | Scopes panel docking, licence heartbeat fix |
| 2025.4 | 2025-09-30 | Scene-referred pipeline defaults, LogC4 support |
​
## Core features

* Film grade toolset with Base Grade, DBS, and Look Creator operators applied non-destructively to the source clip.
* Scene-referred colour management using ACES and camera-native colour spaces, with working space selectable per timeline.
* Render-free timeline round-trip that carries grade metadata back and forth between Baselight Editions and host NLEs.
* BLG grade file export and import for moving individual shots between seats and facilities.
* Viewer with adjustable proxy resolution, wipe and split compare modes, and dockable scopes.
* Timeline strip showing grades per clip with copy, paste, and track-level sync controls.
* DPX, EXR, TIFF, and QuickTime frame sequence reading with per-sequence colour space tagging.

## Migration from previous versions

Version 2026.2 drops the 32-bit helper process and moves project settings from the shared Documents folder to `%PROGRAMDATA%\Filmlight\Baselight Editions\`. Any 2025.x project opened for the first time is converted in place, and the original file is kept with a `.v25` suffix. Grades that used the retired Floating Point Bridge entry need to be re-saved through Base Grade before the project will render them.

Back up your grade library and project files before upgrading. Run the 2025.4.2 installer first if you are still on an earlier 2025 build, close all host applications, then install 2026.2 over the top. On first launch, use the settings migration prompt to import the old colour space preferences, then verify the DBS and Base Grade values on one or two reference shots.

## FAQ

### Can grades authored in Baselight Editions be opened on a full Baselight seat?

Yes. BLG files and project exports use the same grade format, so shots can be sent to a full seat and returned without re-creating the grade stack.

### Which colour spaces are covered by the bundled definitions?
​
ACES, ARRI LogC3 and LogC4, REDWideGamutRGB, Sony S-Gamut3.Cine, and Rec.709 scene and display variants ship with the installer, and custom spaces can be added as profiles.

### Does the plugin need a separate render pass before export?

No. Grade metadata travels in the timeline and sidecar files, and frames are rendered on the host application's export or on a Baselight rendering seat.

### How is the licence seat released for another workstation?

Open the Licence Manager from the Filmlight menu, choose Release Seat, then sign in on the other machine. The release takes effect as soon as the host application is closed.

## Notes

Baselight and Filmlight are trademarks of Filmlight Ltd. Windows is a trademark of Microsoft Corporation. Baselight Editions is licensed, not sold, and requires a valid licence to run after the trial period.

<!-- m:d099653258 -->

