<h1 align="center">Soundiron Apocalypse Percussion Ensemble - Cinematic Percussion Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat&labelColor=24292e" alt="Version 2026"></p>
​
<p align="center"><i>Soundiron Apocalypse Percussion Ensemble - ensemble drums, metallic hits, ethnic percussion loops, multi-mic mixing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundiron Apocalypse Percussion Ensemble on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Windows Install Guide</h2>
​
<p align="center">
  <a href="https://ajenkins471.github.io/soundiron-apocalypse-percussion-ensemble/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added an eight-channel surround output template for the multi-mic mixer, available from the Patch Browser under Multichannel Presets.
* Fixed a loading stall that occurred when scanning large ethnic percussion loop banks over slow external drives.
* Improved disk streaming so that sustained ensemble drum rolls hold consistent voice counts during dense MIDI passages.
* Removed the legacy 32-bit VST2 shell from the installer; all hosts now load the VST3 and AAX builds.
* Added per-articulation round-robin reset to the Settings panel for repeatable takes in a single session.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Eight-channel surround template, VST3 and AAX only |
| 2026.1 | 2026-01-14 | Streaming fix for loop banks, round-robin reset |
| 2025.3 | 2025-11-05 | Rebuilt metallic hit set, quieter idle CPU |
| 2025.2 | 2025-08-19 | Mic mixer recall fix, patch browser filtering |
| 2025.1 | 2025-06-02 | New ethnic loop kits, batch resave support |

## Core features

* Load ensemble drums, low toms, field drums, and taiko sections from a single patch browser.
* Blend up to six microphone positions per articulation with independent gain and pan.
* Play metallic hits, anvils, and sheet metal sets with velocity-layered dynamic response.
* Trigger tempo-synced ethnic percussion loops that follow host playback position.
* Shape each kit with built-in EQ, saturation, and room reverb controls.
* Map articulations to keyswitches or MIDI CC for live performance switching.
* Runs as VST3 and AAX in Windows 10 and 11 host applications.
* Stores user mic mixes and kit variants as recallable snapshots.

## Migration from previous versions

Version 2026.2 drops the legacy 32-bit VST2 shell, so projects that referenced that plugin ID will need the VST3 build loaded in their place. Mic mixer settings and snapshot locations moved from the shared Documents folder to the per-user Soundiron application data directory, and the old patch browser filter syntax was replaced by tag-based filtering.

Before upgrading, open the old Settings panel and export your mic mixes and snapshots to a backup folder on Windows. After installing 2026.2, import those files from the Patch Browser import dialog, then rescans your host so the VST3 and AAX entries register. Projects saved with 2025.x patches will prompt for a one-time folder relink.

## FAQ

### Does the multi-mic mixer still recall settings from saved host projects?

Yes. Mic mixes saved inside a host project load with the project, and the new snapshot import covers the files that previously lived in the Documents folder.

### Can I keep using my 2025 ethnic percussion loop library alongside 2026.2?

Yes. The loop sets installed under the 2025 layout are detected on first launch and appear in the Patch Browser without reinstalling.

### Why does my host no longer list the VST2 version?

The 32-bit VST2 shell was removed in 2026.2. Replace the old plugin instance with the VST3 entry in your host's plugin manager.

### Are the church and field room ambiences included with the 2026 builds?
​
Yes. Both ambience sets ship with the 2026.2 download and load through the reverb slot in the Settings panel.

## Notes

Soundiron and Apocalypse Percussion Ensemble are trademarks of Soundiron LLC. This landing page is an independent reference for Windows users and is not affiliated with or endorsed by Soundiron. Host application names belong to their respective vendors.

<!-- m:053079dcc5 -->

