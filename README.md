<h1 align="center">Eastwest Hollywood Choirs Opus Edition - Virtual Choir Sample Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Eastwest Hollywood Choirs Opus Edition - wordbuilder phrase editing, multi-mic positions, divisi voice sections, film scoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eastwest Hollywood Choirs Opus Edition on Windows, reference page banner" width="100%"></p>

<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://linkwest43.github.io/eastwest-hollywood-choirs-opus-edition/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added WordBuilder 2 phrase presets that store syllable timing and velocity curves inside the project file.
* Fixed a syllable drift bug when switching between SATB and divisi section layouts mid-playback in the Opus engine.
* Improved multi-mic load times by caching close, mid, and far mixer states across articulations.
* Removed the legacy 32-bit VST2 wrapper, leaving VST3 and AAX as the only plugin formats.
* Updated the bundled Opus engine to build 1.4.7 with lower idle CPU use on Windows 11.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-09 | WordBuilder 2 phrase presets, divisi drift fix, Opus engine 1.4.7 |
| 2025.12 | 2025-12-02 | VST2 wrapper removed, multi-mic cache, AAX stability fixes |
| 2025.9.3 | 2025-09-15 | Divisi section crossfades, consonant legato tuning, Windows 11 patch |
| 2025.6 | 2025-06-24 | WordBuilder vowel editor, mic position recall, installer cleanup |
| 2025.3.1 | 2025-03-11 | First Opus edition build, SATB sections, AAX support |

## Core features

* Includes SATB, divisi, and full ensemble choir sections across the Hollywood scoring stage.
* Provides WordBuilder phrase editing with syllable timing, vowel shaping, and consonant control.
* Ships close, mid, and far microphone positions with independent mixer recall per articulation.
* Supports VST3 and AAX plugin formats for common Windows DAWs.
* Offers true legato and polyphonic legato articulations for sustained choral lines.
* Includes a retrigger and attack editor for tuning consonant starts to tempo.
* Provides pitch and formant controls per section for gender and range adjustment.
* Installs via the Eastwest Installation Center with resumable library downloads.

## Migration from previous versions

Version 2026.2 keeps project files and .ewc library references compatible with 2025.12, but the removed 32-bit VST2 wrapper means any old 32-bit host projects must be reopened in a 64-bit DAW. WordBuilder single-phrase files saved before 2025.6 are still read, though they convert to the new phrase preset format on first save. Mixer presets now live under the Documents\Eastwest\Hollywood Choirs Opus folder rather than the shared plugin data path.

Back up your WordBuilder phrase folder and any custom mixer presets before upgrading, then run the new installer over the existing installation. Open the Installation Center, point it at your existing library location so samples are not re-downloaded, and verify that the VST3 and AAX plugins appear at the new version in your DAW. Re-scan plugins and reopen one existing project to confirm mic positions and divisi assignments load correctly.
​
## FAQ

### Does the Opus edition replace the original Hollywood Choirs library?
​
Yes. The Opus edition is the current delivery of the library and uses the Opus engine. The original Play-based installation is no longer updated, and existing Play licenses are not converted automatically; you download the Opus edition through the Installation Center.

### Can WordBuilder phrases be shared between projects and collaborators?

Yes. Phrase presets are stored as portable files in the WordBuilder phrase folder, and the 2026.2 format includes syllable timing and velocity. Saving a phrase as a preset lets you load the same setting in another project or send it to another composer.

### Why does my DAW no longer list a VST2 version of the plugin?

The 32-bit VST2 wrapper was removed in 2025.12 as part of the move to 64-bit only delivery. Rescan your plugin paths in the DAW and use the VST3 build, which carries the same articulations and mic positions.

### How much disk space do the microphone positions need?

The full library with close, mid, and far positions requires substantially more space than a single-position install. The Installation Center lets you deselect unused mic positions before download, and you can add them later without reinstalling the plugin.

## Notes

Eastwest, Hollywood Choirs, Opus, and WordBuilder are trademarks of their respective owners. This page refers to Eastwest Hollywood Choirs Opus Edition and is published for informational purposes only; licensing and download access are handled through the vendor's own channels.

<!-- m:11351eb3c2 -->

