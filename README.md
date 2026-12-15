<h1 align="center">Avid Pro Tools Studio - Multitrack Audio Recording and Mixing DAW for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7c3aed?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Avid Pro Tools Studio - multitrack recording, session timeline editing, audio mixing, Pro Tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Avid Pro Tools Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get Started on Windows</h2>

<p align="center">
  <a href="https://crafele2003.github.io/avid-pro-tools-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added native ARA 2 support for elastic audio workflows in the Edit window's Clip Gain and Elastic Audio menus.
* Improved offline bounce speed on sessions with heavy bus routing by reducing render passes roughly 40 percent.
* Fixed a crash when reopening sessions that referenced missing video satellite tracks after a project relink.
* Removed the legacy DigiBase catalog browser in favor of the Workspace browser's Indexing tab.
* Updated the bundled Avid Audio Engine driver to version 2026.1 for lower buffer latency on USB interfaces.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | ARA 2 elastic audio, faster offline bounce, video relink fix |
| 2026.1 | 2026-01-14 | Dark theme contrast pass, Workspace indexing rewrite, driver update |
| 2025.4 | 2025-11-18 | Routing folders, Commit Up to This Insert improvement, session backup fix |
| 2025.3 | 2025-09-23 | Atmos bed track support, Markers ruler redesign, plugin window lag fix |
| 2025.2 | 2025-07-29 | Import Session Data speedup, 128-input I/O profiles, clip rename fix |

## Core features

* Multitrack recording onto a session timeline with playlists, punch recording, and loop recording.
* Nondestructive editing with Shotcut, Elastic Audio, and clip gain tools.
* Mixing with sends, bus routing, routing folders, and sidechain lookahead.
* Offline bounce to WAV, AIFF, and MP3 with per-track stem export.
* Video satellite and import support for AAF, MXF, and QuickTime containers.
* MIDI sequencing and instrument tracks with a note editor and score view.
* Cloud and local session collaboration through Avid Link project sync.
* Session files stored in the PTS format with automatic incremental backups.

## Migration from previous versions
​
Version 2026.x consolidates the Workspace browser indexing engine, so existing catalog databases from 2025.x are rebuilt on first launch. Elastic audio processing inside ARA 2 is now the default path; any sessions using legacy Beat Detective elastic processing keep their rendered commits but should be checked before further edits. Session file compatibility back to 2019.x remains intact, and the legacy DigiBase catalog browser no longer ships.

Before upgrading, run File > Save a Copy In to produce a backup .pts file, then export your session templates through the Template Import and Export dialog. After installation, open Avid Link and import your workspace catalog backup from C:\Users\<name>\Documents\Pro Tools\CatalogBackups so indexing resumes without a full rescan. Audio plugin presets and I/O setup files carry over untouched.

## FAQ

### Do existing 2019 or 2020 sessions open without conversion?

Yes. Session files from 2019.x onward open directly in 2026.x. Only sessions that relied on the removed DigiBase catalog browser need their files relinked once through the Workspace browser.

### Where do my catalog and workspace indexes go after the upgrade?

They are rebuilt under C:\Users\<name>\Documents\Pro Tools\CatalogBackups. Restore your previous catalog export there before opening the Workspace browser to avoid a full rescan of all connected volumes.

### Can I still run legacy elastic audio on tracks made before 2026?

Legacy rendered commits remain playable and editable. New elastic audio operations use ARA 2, and switching a legacy clip to the new path requires committing or re-rendering it from the Elastic Audio menu.

### Which audio interfaces get lower latency from the updated driver?

Any interface running through the Avid Audio Engine, including USB 2.0 and Thunderbolt units. Set the buffer in Playback Engine and the updated driver applies the lower latency path automatically.

## Notes

Avid, Pro Tools, and Avid Audio Engine are trademarks of Avid Technology, Inc. This page lists Windows build details for Avid Pro Tools Studio and is not an official Avid publication.

<!-- m:fbe082bf7d -->

