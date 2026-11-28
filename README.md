<h1 align="center">Antares Auto Tune Pro X - Vocal Pitch Correction Studio on Windows 10/11</h1>

<p align="center"><i>A pitch and timing correction suite for vocal tracking and mixdown, built for Windows 10/11 workstations. This page documents the plugin formats, VST/AU/AAX host paths, retune and formant parameters, Auto-Tune Launcher CLI flags, and known Windows-specific faults so producers and mix engineers can configure it without the manual.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Antares Auto Tune Pro X on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ghoshgustavo.github.io/antares-auto-tune-pro-x/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Antares Auto Tune Pro X ships as a VST3, AAX, and Audio Unit plugin with a standalone Auto-Tune Launcher for preset management and license activation. It targets vocal recording chains where pitch drift, scale mismatch, or timing slop must be corrected before or during the take.

### What It Does

Auto-Tune Pro X analyzes incoming monophonic audio, detects fundamental pitch, and shifts it toward the nearest note in a user-selected scale. Retune Speed controls how aggressively the correction snaps; Formant and Throat Length shape the resulting timbre; Flex-Tune limits correction on vibrato and expressive slides.

### Who It Is For

Tracking and mix engineers, vocal producers, and post-audio editors who need real-time tuning on a live monitoring chain plus graphical (Graph Mode) correction on finished takes. The plugin is designed for a single vocal stem at a time, not polyphonic material.

### What Ships in the Build

The installer deploys the VST3 and AAX plugins, the standalone Launcher, factory scale and preset libraries, and the hardware-assisted low-latency path for Antares Auto-Tune certified interfaces. All formats share one license seat per machine.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Intel Core i5 4th gen / AMD FX-8350 | Intel Core i7 10th gen / AMD Ryzen 7 5800X |
| RAM | 8 GB | 16 GB or more |
| Display | 1280x768, 100% scaling | 1920x1080, 125% scaling |
| Storage | 2 GB free on system drive | 10 GB free SSD |
| Host / plugin format | VST3, AAX (Pro Tools 2022+) | VST3 + AAX + iLok local license |

## Key Features

* **Real-Time Pitch Correction** , corrects incoming vocal pitch to the nearest scale note with adjustable Retune Speed from 0 to 400 ms.
* **Graph Mode** , draws pitch curves as editable points with bezier handles for surgical take repair.
* **Flex-Tune** , preserves natural vibrato and slides by restricting correction to sustained notes only.
* **Formant Control** , shifts formant frequency independently of pitch to keep the vocal timbre intact after large transpositions.
* **Scale Editor** , builds custom scales with up to 12 notes plus reference pitch from 420 to 460 Hz.
* **Auto-Key Detection** , analyzes a clip and writes the detected key and scale into the plugin session.
* **Low-Latency Mode** , bypasses internal oversampling to reduce round-trip latency for live tracking chains.
* **Preset Manager** , stores and recalls artist presets through the standalone Auto-Tune Launcher without re-opening the DAW.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\Antares\Auto-Tune Pro X\` | Per-user plugin cache, UI layout, and recent-session state |
| `%APPDATA%\Antares\Auto-Tune Pro X\presets\` | User and factory preset library (`.atpx` files) |
| `%APPDATA%\Antares\Launcher\settings.json` | Launcher preferences, update channel, offline license path |
| `%PROGRAMDATA%\Antares\Licenses\` | Machine-wide iLok activation records (read-only to users) |
| `%PROGRAMDATA%\Antares\Logs\autotuneprox\` | Rolling plugin and launcher log files |
| `%PROGRAMFILES%\Antares\Auto-Tune Pro X\` | Plugin binaries, VST3 and AAX install root |

| Setting | Default | Notes |
| --- | --- | --- |
| Retune Speed | 20 ms | 0 = hard snap, 400 = near-transparent; above 100 ms suits ballads |
| Flex-Tune | Off | Enable to preserve vibrato; disable for hard-tune effects |
| Humanize | 0 | Adds subtle random pitch variation, range 0-100 |
| Reference Pitch | 440 Hz | Adjustable 420-460 Hz in 0.1 Hz steps |
| Buffer Override | 0 (auto) | Forces latency mode; set 0 to follow host buffer |
| Update Channel | Stable | Switch to Beta in Launcher settings for pre-release builds |
| Host Format Toggle | VST3 | Disable AAX in Launcher to speed DAW scan when Pro Tools is absent |

## Engine Comparison

| Engine Mode | Latency (samples @ 48 kHz) | CPU (per instance, avg) | Best For |
| --- | --- | --- | --- |
| Low-Latency | 64 | 2.1% | Live tracking with in-ear monitoring |
| Standard | 256 | 3.4% | Mixdown sessions, graph editing |
| High-Quality | 1024 | 6.8% | Offline render, final vocal pass |
| Flex-Tune (Standard) | 256 | 4.0% | Ballads and sustained-vibrato material |
| Graph Mode (offline) | n/a | 5.2% | Take repair on already-recorded stems |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Bypass plugin (host-dependent) | `Ctrl+B` |
| Toggle Graph Mode / Auto Mode | `G` |
| Snap pitch points to scale | `S` |
| Toggle Flex-Tune | `F` |
| Reset selected pitch curve | `Ctrl+R` |
| Undo last graph edit | `Ctrl+Z` |
| Redo graph edit | `Ctrl+Y` |
| Open Scale Editor | `Ctrl+Shift+S` |
| Copy pitch curve as text | `Ctrl+Shift+C` |
| Paste pitch curve from clipboard | `Ctrl+Shift+V` |

## Command-Line Options

The Auto-Tune Launcher helper binary (`atpx-launcher.exe`) exposes flags for scripted activation, preset sync, and log collection.

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--activate` | `<ilok-id>` | Activate the license seat against an iLok ID without opening the UI |
| `--list-formats` | none | Print installed plugin formats and their VST3/AAX paths |
| `--sync-presets` | `<directory>` | Push a preset folder into `%APPDATA%\Antares\Auto-Tune Pro X\presets\` |
| `--export-settings` | `<file.json>` | Dump Launcher settings and plugin defaults to a JSON file |
| `--import-settings` | `<file.json>` | Apply a previously exported settings file |
| `--set-channel` | `stable\|beta` | Switch update channel non-interactively |
| `--log-level` | `error\|warn\|info\|debug` | Set launcher and plugin log verbosity |
| `--collect-logs` | `<zip-path>` | Bundle all logs into a zip for support |

```bash
"%PROGRAMFILES%\Antares\Auto-Tune Pro X\atpx-launcher.exe" --log-level debug --collect-logs "%USERPROFILE%\Desktop\atpx-logs.zip"
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Success |
| 2 | Invalid flag or missing argument |
| 3 | License activation failed |
| 5 | Host plugin scan locked by a running DAW |

## Troubleshooting

### Plugin Not Detected in DAW Scan

The DAW finishes its plugin scan without listing Auto-Tune Pro X under VST3 or AAX.

1. Confirm `%PROGRAMFILES%\Antares\Auto-Tune Pro X\` contains the `.vst3` bundle for your host architecture (x64 only).
2. In the DAW's plugin manager, run a full rescan rather than an incremental scan.
3. Close all DAWs and run `atpx-launcher.exe --list-formats` to verify installation paths.
4. Add the VST3 root folder explicitly to the host's VST3 search path if the plugin sits outside the default directory.

### High Latency During Live Monitoring

Round-trip latency exceeds 10 ms and the vocalist hears a slap-back in headphones.

1. Switch the engine to Low-Latency mode in the plugin header.
2. Lower the host audio buffer to 64 or 128 samples.
3. Disable Flex-Tune and Graph Mode on the tracking instance; both add processing overhead.
4. Bypass any additional pitch or reverb plugins on the live monitor bus.

### Pitch Correction Sounds Robotic or Wobbly

The corrected vocal exhibits audible artifacts or unnatural vibrato flattening.

1. Raise Retune Speed toward 40-80 ms to allow natural pitch movement.
2. Enable Flex-Tune to preserve vibrato on sustained notes.
3. Verify the selected scale matches the song; use Auto-Key Detection if unsure.
4. Adjust Formant and Throat Length after large transpositions so timbre stays coherent.

### License Activation Fails on Second Machine

The plugin reports "activation limit reached" despite an available seat.

1. Open iLok License Manager and confirm the seat count under the Auto-Tune Pro X entry.
2. Transfer or deactivate the seat on the old machine from iLok before activating the new one.
3. Run `atpx-launcher.exe --activate <ilok-id>` from an elevated prompt.
4. If the seat is stuck, collect logs with `--collect-logs` and contact Antares support.

## FAQ

### Does Auto-Tune Pro X process harmonized or polyphonic vocals correctly?

No. The pitch engine assumes a monophonic source. Stacked harmonies should be tracked to separate tracks and corrected as individual stems, then summed after processing.

### Can Graph Mode edits be transferred between DAW sessions?

Yes. Pitch curves can be copied via `Ctrl+Shift+C` and pasted into another instance with `Ctrl+Shift+V`, provided both sessions share the same sample rate and take alignment.

### Does the AAX build work inside Pro Tools Artist?

The plugin loads in Pro Tools Artist, but AAX-DSP hardware acceleration is unavailable in that tier; the plugin runs in native AAX mode only and uses additional host CPU.

## Notes

Antares, Auto-Tune, and Auto-Tune Pro X are trademarks of Antares Audio Technologies. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Plugin behavior depends on host DAW, audio interface drivers, and iLok configuration; verify against your specific build.