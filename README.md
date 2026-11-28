<h1 align="center">Mocha Pro 2026 - Planar Tracking and Roto VFX Suite on Windows 10/11</h1>

<p align="center"><i>A planning and masking toolset for compositors, editors, and VFX artists working in Windows post-production pipelines. This page documents installation prerequisites, configuration paths, keyboard mappings, CLI flags, and known fixes for the 2026 release.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Mocha Pro 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sdkpixel08.github.io/mocha-pro-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Mocha Pro 2026 is a standalone and host-integrated planar tracking application. The sections below cover the Windows build only, including the host plugin bridges, the headless batch executable, and the preferences stored per-user.

### What It Does

Tracks planar surfaces across frames to derive corner-pin, transform, and stabilization data; generates roto splines with edge-snapping mattes; and drives remove and insert workflows against a tracked background plate.

### Who It Is For

Compositors in After Effects, Premiere Pro, Nuke, Resolve, and Vegas, plus editorial clean-up artists who need object removal without a full 3D solve. Facility sysadmins use the CLI and shared preference paths to standardize installs.

### What Ships in the Build

The installer deploys the standalone application, the OFX bundle, Adobe and host-specific plugin bridges, the `mocha_batch` console executable, and the bundled training clips used for the planar solver's test footage.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Quad-core Intel or AMD, SSE4.2 | 8-core with AVX2, 3.0 GHz+ |
| RAM | 8 GB | 32 GB |
| GPU or display | OpenGL 3.3, 1920x1080 | OpenCL 2.0 or CUDA 11, 2560x1440 |
| Storage | 2 GB free on system volume | 20 GB NVMe scratch volume |
| Host plugin bridge | Standalone only | After Effects 2023-2026 or Nuke 14+ |

## Key Features

* **Planar Tracker**, solves translation, scale, rotation, shear, and perspective from a user-drawn surface mask.
* **Roto with Edge Snap**, snaps spline points to detected luminance edges and propagates across the solve.
* **Remove Module**, reconstructs background pixels behind a tracked object using neighboring frames.
* **Insert Module**, applies a tracked corner-pin to a replacement layer with motion blur matching.
* **Lens Module**, corrects and re-applies distortion using a calibrated or automatic lens model.
* **Stabilize Module**, outputs a stabilized view plus matching inverse-transform data for downstream comps.
* **Headless Batch**, runs track and export jobs from `mocha_batch.exe` without the GUI.
* **Host Bridge Export**, writes tracking data natively into AE, Nuke, Resolve, and Premiere timelines.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Mocha Pro 2026\prefs.xml` | Per-user UI layout, solver defaults, and last-opened project list |
| `%APPDATA%\Mocha Pro 2026\keybindings.xml` | Remapped shortcuts and macro definitions |
| `%LOCALAPPDATA%\Mocha Pro 2026\cache\` | Frame cache and thumbnail store, safe to clear |
| `%LOCALAPPDATA%\Mocha Pro 2026\logs\` | Rotating session logs, one file per launch |
| `%PROGRAMDATA%\Mocha Pro 2026\plugins\` | Machine-wide host bridge manifests read at startup |
| `%PROGRAMDATA%\Mocha Pro 2026\license.dat` | Nodelocked license blob for shared workstations |

| Setting | Default | Notes |
|---|---|---|
| `solver.threads` | Auto | Caps CPU threads used by the planar solver; set to physical core count for stable latency |
| `solver.gpu_accel` | On | Toggles OpenCL/CUDA acceleration; disable on unstable drivers |
| `autosave.interval_min` | 5 | Minutes between autosaves; project file written to the project folder |
| `update.channel` | Stable | Switch to `Beta` to receive pre-release builds |
| `telemetry.enabled` | Off | Opt-in diagnostic upload; affects no licensing behavior |
| `logging.level` | Warn | One of `Error`, `Warn`, `Info`, `Debug`; Debug grows logs quickly |
| `ui.theme` | Dark | `Dark` or `Light`; requires restart to apply fully |

## Engine Comparison

| Engine | Solver Accuracy | Relative CPU Load | Typical Runtime (100 frames) | When to Pick |
|---|---|---|---|---|
| Planar (default) | High on flat surfaces | Medium | 18 s | Walls, screens, signage, ground planes |
| Point (mesh) | Medium on deformable surfaces | High | 41 s | Faces, cloth, non-rigid objects |
| Camera Solve | High for parallax recovery | Very high | 95 s | 3D camera extraction and insert work |
| Stabilize only | High | Low | 9 s | Locked-off reframes without tracking data export |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Draw a new spline | `S` |
| Toggle planar surface layer | `P` |
| Start or stop tracking | `Space` |
| Step one frame forward | `Right Arrow` |
| Step one frame back | `Left Arrow` |
| Zoom to fit viewer | `F` |
| Export tracking data | `Ctrl+E` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--project` | `<path.mocha>` | Opens a project file for batch processing |
| `--track` | `<layer-id>` | Runs the solver on the named layer only |
| `--export` | `<format>` | Emits data as `ae`, `nuke`, `resolve`, or `csv` |
| `--frames` | `<start>-<end>` | Restricts processing to a frame range |
| `--threads` | `<n>` | Overrides `solver.threads` for this run |
| `--nogpu` | none | Forces CPU-only processing |
| `--log` | `<path>` | Writes a run-specific log to the given file |
| `--quiet` | none | Suppresses console status output for scripted use |

```
mocha_batch.exe --project "D:\jobs\shot_0420.mocha" --track layer_03 --frames 1001-1120 --export nuke --log "D:\jobs\run.log"
```

| Exit Code | Meaning |
|---|---|
| 0 | Job completed and data written |
| 1 | Invalid arguments or unreadable project |
| 2 | Solver failed to converge on the requested layer |
| 3 | Export target unreachable or plugin bridge missing |

## Troubleshooting

### Tracking drifts on low-contrast footage

The planar solve loses lock after a few dozen frames because the surface mask lacks gradient detail.

1. Redraw the surface mask to include corners or texture within the plane.
2. Lower `solver.threads` to physical core count to reduce frame-to-frame nondeterminism.
3. Switch from Planar to Point engine and back to reseed the solve.
4. Increase the search range in Preferences, then re-track from the last good frame.

### GPU acceleration causes viewer flicker

The viewer renders black frames or tears when `solver.gpu_accel` is on with older OpenCL drivers.

1. Disable `solver.gpu_accel` in Preferences and restart.
2. Update the GPU vendor driver to the current OEM release.
3. Confirm OpenCL runtime present via GPU-Z or vendor diagnostics.
4. Re-enable acceleration only if the driver reports full OpenCL 2.0 support.

### Adobe bridge missing from the host menu

The Mocha Pro entry does not appear under After Effects Effects or Window panels after install.

1. Verify `%PROGRAMDATA%\Mocha Pro 2026\plugins\` contains the AE bridge manifest.
2. Confirm the AE version is within 2023-2026 support range.
3. Run the installer's Repair option to re-register the bridge.
4. Restart After Effects with plugins loaded via `Edit > Preferences > General`.

### Batch export writes empty tracking files

`mocha_batch.exe` returns exit code 0 but the exported data is empty.

1. Check the layer id passed to `--track` matches the project's internal name, not display name.
2. Confirm the `--frames` range overlaps the tracked clip's media duration.
3. Rerun with `--log` and inspect the solver convergence line.
4. Regenerate the project save in the GUI to confirm the solve persisted.

## FAQ

### Can I move a license between a laptop and a desktop?

Nodelocked licenses in `%PROGRAMDATA%\Mocha Pro 2026\license.dat` require deactivation through the application's License screen before the blob can be reused on another machine. Deactivation frees the seat immediately; reinstall on the target machine and reactivate.

### Does the OFX bundle conflict with the Adobe plugin?

No. The OFX bundle and the AE bridge are independent host bindings and can coexist. If both load in the same host, keep the OFX entry as the only active path to avoid duplicate viewer entries.

### Which export format preserves the most tracking data?

The `nuke` export writes full corner-pin, transform, and stabilization channels. The `ae` export writes a null hierarchy plus a stabilization matchmove layer. Choose `csv` only for external solver pipelines since it drops stabilization metadata.

## Notes

Mocha Pro is a trademark of its respective developer. Windows is a trademark of Microsoft Corporation. This page documents the Windows 2026 build for reference only and is not affiliated with the vendor. Feature availability may vary by license tier and host application version.