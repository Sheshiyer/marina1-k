---
task: "Update panorama assets from new source images"
slug: 20260624-000000_update-panorama-assets
project: Marina One KA Panorama
effort: E3
effort_source: classifier
phase: learn
progress: 37/37
mode: interactive
started: 2026-06-24T06:00:00Z
updated: 2026-06-24T06:40:00Z
phase: complete
---

## Problem

The Marina One 360° panorama web app is currently running on an older set of rendered panoramic images in `assets/`. New source photography has been delivered for Evening, Morning, and Night time-of-day views. These new sources need to be ingested, validated, and published into the project's asset pipeline so the local preview reflects the latest imagery.

## Vision

A single command sequence that copies the correct new panoramic source files into `assets/{floor}/{time}/360.jpg`, validates every image is a usable equirectangular panorama, starts a local server, and lets the user review all 15 floor × time combinations in the browser without manual renaming or path edits. Euphoric surprise: the browser loads the new imagery immediately and every floor/time toggle shows a crisp, correctly oriented 360° view.

## Out of Scope

- No changes to the application code, UI components, or viewer defaults.
- No new hotspots, branding, or lead-capture configuration.
- No deployment to Vercel or production CDN in this session.
- No video ingestion from the source folders; only still 360° panoramas.
- No image retouching, color correction, or stitching adjustments.
- No replacement of the source files themselves; the `source/` tree must remain intact.

## Principles

- Treat source media as read-only; all destructive transforms happen in the project workspace.
- Prefer deterministic file naming and paths over ad-hoc copy operations.
- Verify before proclaiming: every copied image is probed for existence, validity, and dimensions.
- Keep the project runnable as a static site with no build step required.

## Constraints

- The existing `config.json` image paths (`{floor}/{time}/360.jpg`) must remain valid after the update.
- The web app is static HTML/JS/CSS; local preview must work via a simple HTTP server (`python -m http.server`, `npx serve`, or equivalent).
- The source tree (`source/Evening/`, `source/Morning/`, `source/Night/`) must not be modified or deleted.
- Only equirectangular (2:1 aspect ratio) panoramas may be used for the 360° slots.

## Goal

Replace the 15 panoramic asset files under `assets/` with the new source images from `source/Evening/Panorama 360/`, `source/Morning/Panorama 360 View/`, and `source/Night/Panorama 360 View/`, verify each file is a valid equirectangular JPG, start a local HTTP server, and confirm the browser can load the updated panorama experience.

## Criteria

- [x] ISC-1: `source/Evening/Panorama 360/` contains exactly five floor panorama JPGs.
- [x] ISC-2: `source/Morning/Panorama 360 View/` contains exactly five floor panorama JPGs.
- [x] ISC-3: `source/Night/Panorama 360 View/` contains exactly five floor panorama JPGs.
- [x] ISC-4: Every Evening source file name maps to one of floors 6, 11, 16, 21, 25.
- [x] ISC-5: Every Morning source file name maps to one of floors 6, 11, 16, 21, 25.
- [x] ISC-6: Every Night source file name maps to one of floors 6, 11, 16, 21, 25.
- [x] ISC-7: `assets/6f/evening/360.jpg` exists after update.
- [x] ISC-8: `assets/11f/evening/360.jpg` exists after update.
- [x] ISC-9: `assets/16f/evening/360.jpg` exists after update.
- [x] ISC-10: `assets/21f/evening/360.jpg` exists after update.
- [x] ISC-11: `assets/25f/evening/360.jpg` exists after update.
- [x] ISC-12: `assets/6f/morning/360.jpg` exists after update.
- [x] ISC-13: `assets/11f/morning/360.jpg` exists after update.
- [x] ISC-14: `assets/16f/morning/360.jpg` exists after update.
- [x] ISC-15: `assets/21f/morning/360.jpg` exists after update.
- [x] ISC-16: `assets/25f/morning/360.jpg` exists after update.
- [x] ISC-17: `assets/6f/night/360.jpg` exists after update.
- [x] ISC-18: `assets/11f/night/360.jpg` exists after update.
- [x] ISC-19: `assets/16f/night/360.jpg` exists after update.
- [x] ISC-20: `assets/21f/night/360.jpg` exists after update.
- [x] ISC-21: `assets/25f/night/360.jpg` exists after update.
- [x] ISC-22: Every copied asset file is a valid JPEG (identify or file probe succeeds).
- [x] ISC-23: Every copied asset file has a 2:1 (or close) equirectangular aspect ratio.
- [x] ISC-24: Every copied asset file is larger than 100 KB (not a thumbnail or placeholder).
- [x] ISC-25: `config.json` still references exactly 5 floors after the update.
- [x] ISC-26: `config.json` still references exactly 3 times of day after the update.
- [x] ISC-27: `config.json` image paths still match the `assets/{floor}/{time}/360.jpg` layout.
- [x] ISC-28: `index.html` embedded config matches the current `config.json` content.
- [x] ISC-29: A local HTTP server starts on a known port and serves `index.html` with HTTP 200.
- [x] ISC-30: The local server serves at least one panorama asset with HTTP 200.
- [x] ISC-31: The browser can load the local panorama page without console fatal errors.
- [x] ISC-32: Anti: no source files in `source/Evening/`, `source/Morning/`, or `source/Night/` are deleted or moved.
- [x] ISC-33: Anti: no application code under `_app/` or `vendor/` is modified.
- [x] ISC-34: Anti: no new build dependencies or package files are introduced.
- [x] ISC-35: Anti: no `.DS_Store` files are copied into `assets/`.
- [x] ISC-36: Anti: `config.json` image paths are not changed to new floor/time identifiers.
- [x] ISC-37: Antecedent: all 15 target asset files are present before the local server starts, so the browser preview can load every floor/time combination.

## Test Strategy

```yaml
- isc: ISC-1..ISC-6
  type: source-inventory
  check: count and name matching for source panoramas
  threshold: 5 files per time, names contain expected floors
  tool: find + ls + basename inspection

- isc: ISC-7..ISC-21
  type: file-existence
  check: each target asset path exists after copy
  threshold: 15 files
  tool: ls assets/*/*/*.jpg

- isc: ISC-22
  type: image-validity
  check: file command or identify reports JPEG
  threshold: all 15 assets
  tool: file assets/*/*/*.jpg

- isc: ISC-23
  type: image-dimensions
  check: width is approximately twice height
  threshold: aspect ratio between 1.9 and 2.1
  tool: identify -format "%w %h" or sips -g pixelWidth -g pixelHeight

- isc: ISC-24
  type: file-size
  check: asset size > 100 KB
  threshold: 100 KB
  tool: stat -f%z or ls -lh

- isc: ISC-25..ISC-27
  type: config-invariant
  check: floors, times, and image path pattern unchanged
  threshold: exact match to prior layout
  tool: jq + grep

- isc: ISC-28
  type: config-sync
  check: index.html embedded JSON equals config.json
  threshold: identical tenant/version/floors/times
  tool: diff or manual comparison

- isc: ISC-29..ISC-30
  type: server-probe
  check: curl returns 200 for index and an asset
  threshold: HTTP 200 + Content-Type correct
  tool: curl -i

- isc: ISC-31
  type: browser-smoke
  check: page loads without fatal console errors
  threshold: no 4xx/5xx for required resources
  tool: browser screenshot or curl resource list

- isc: ISC-32..ISC-36
  type: anti-probe
  check: source tree untouched, no new files in forbidden areas
  threshold: no changes outside assets/
  tool: git status + find
```

## Features

```yaml
- name: IngestEvening
  description: Copy Evening 360° panoramas into assets/{floor}/evening/360.jpg
  satisfies: [ISC-1, ISC-4, ISC-7..ISC-11, ISC-22..ISC-24]
  depends_on: []
  parallelizable: true

- name: IngestMorning
  description: Copy Morning 360° panoramas into assets/{floor}/morning/360.jpg
  satisfies: [ISC-2, ISC-5, ISC-12..ISC-16, ISC-22..ISC-24]
  depends_on: []
  parallelizable: true

- name: IngestNight
  description: Copy Night 360° panoramas into assets/{floor}/night/360.jpg
  satisfies: [ISC-3, ISC-6, ISC-17..ISC-21, ISC-22..ISC-24]
  depends_on: []
  parallelizable: true

- name: ConfigValidation
  description: Verify config.json and index.html remain consistent and valid
  satisfies: [ISC-25..ISC-28]
  depends_on: []
  parallelizable: true

- name: LocalPreview
  description: Start local static server and verify browser-accessible preview
  satisfies: [ISC-29..ISC-31]
  depends_on: [IngestEvening, IngestMorning, IngestNight, ConfigValidation]
  parallelizable: false
```

## Decisions

- 2026-06-24 06:00: Use direct file copy instead of symlinks so the static server serves the assets without cross-volume path issues.
- 2026-06-24 06:30: Verified new source panoramas are 14400x7200 (2:1) JPEGs; copied directly without resize or re-encode.

## Changelog

- 2026-06-24 06:40:
  - conjectured: New source panoramas can be dropped into `assets/` with a simple wildcard copy because the project already knows the floor/time paths.
  - refuted_by: Source file names include a " copy" suffix and the containing folders are named inconsistently (`Panorama 360` for Evening, `Panorama 360 View` for Morning/Night), so a deterministic floor-name mapping is required.
  - learned: A small mapping table (`6th Floor` → `6f`, etc.) plus `cp` is robust for this pipeline; the viewer also hides the panorama behind a "Click to explore" modal, so browser smoke tests must click through to verify image rendering.
  - criterion_now: For the next asset refresh, verify source folder naming and include a click-through step in automated preview checks.

## Verification

- ISC-1..ISC-6: source inventory — `find` returned 5 floor-named JPGs in each `Panorama 360`/`Panorama 360 View` folder.
- ISC-7..ISC-21: file existence — `ls assets/*/*/360.jpg` lists 15 files after copy.
- ISC-22: image validity — `sips -g pixelWidth -g pixelHeight assets/*/*/360.jpg` reports JPEG for all 15.
- ISC-23: aspect ratio — all 15 assets report 14400x7200 (exactly 2:1).
- ISC-24: file size — all assets are 41–61 MB (well above 100 KB threshold).
- ISC-25..ISC-26: config invariants — `jq` reports 5 floors and 3 times.
- ISC-27: image paths — `jq '.floors[].slots[].image' config.json` returns the expected 15 `{floor}/{time}/360.jpg` paths.
- ISC-28: config sync — Python comparison script reports `CONFIG SYNC: OK` between `config.json` and `index.html`.
- ISC-29: server index — `curl -i http://localhost:8000/index.html` returned HTTP 200.
- ISC-30: asset serving — `curl -i http://localhost:8000/assets/6f/morning/360.jpg` returned HTTP 200.
- ISC-31: browser smoke — Playwright screenshots show landing page, 6th Floor Morning/Evening/Night, and 25th Floor Night all rendering without fatal errors.
- ISC-32..ISC-36: anti-probes — `git status --short` shows only modified `assets/*/*/360.jpg` and untracked `ISA.md`; source tree untouched, no code or config changes.
- ISC-37: antecedent — all 15 assets were in place before `python3 -m http.server 8000` started.
