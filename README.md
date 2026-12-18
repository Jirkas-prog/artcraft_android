# Craft Hub for Android

Craft Hub installs and opens the Craft App Suite on Android tablets. By default, it reads `catalog.json` from the **main** branch of this public repository, checks for updates, downloads signed APKs from `apk/` and hands them to the Android installer.

**[Download Craft Hub](https://raw.githubusercontent.com/Jirkas-prog/artcraft_android/main/apk/craft-hub-10002.apk)**

[![Illustration of the Craft Hub catalog with its twelve Android editors](docs/previews/artcraft_android.webp)](docs/previews/artcraft_android.webp)

_Illustration of Craft Hub on a tablet. The editors are experimental ARM64 ports._

<details>
<summary>Explore all 12 editors</summary>

These illustrations show sample projects. Select any image to enlarge it.

| CADCraft | VectorCraft | PhotoCraft |
| --- | --- | --- |
| [![A dimensioned mechanical part in the 3D viewport](docs/previews/cadcraft.webp)](docs/previews/cadcraft.webp) | [![A fox logo with a selected vector path](docs/previews/vectorcraft.webp)](docs/previews/vectorcraft.webp) | [![A flower illustration with separate paint layers](docs/previews/photocraft.webp)](docs/previews/photocraft.webp) |

| LightCraft | DesignCraft | PdfCraft |
| --- | --- | --- |
| [![A landscape with exposure controls and a histogram](docs/previews/lightcraft.webp)](docs/previews/lightcraft.webp) | [![A two-page magazine layout](docs/previews/designcraft.webp)](docs/previews/designcraft.webp) | [![A highlighted passage in a PDF with a map](docs/previews/pdfcraft.webp)](docs/previews/pdfcraft.webp) |

| FilmCraft | EffectCraft | SoundCraft |
| --- | --- | --- |
| [![A sunset scene and a video editing timeline](docs/previews/filmcraft.webp)](docs/previews/filmcraft.webp) | [![A motion graphics composition with keyframes](docs/previews/effectcraft.webp)](docs/previews/effectcraft.webp) | [![Audio waveforms and a multitrack mixer](docs/previews/soundcraft.webp)](docs/previews/soundcraft.webp) |

| WordCraft | GridCraft | DeckCraft |
| --- | --- | --- |
| [![A formatted document with headings and paragraphs](docs/previews/wordcraft.webp)](docs/previews/wordcraft.webp) | [![A spreadsheet with a chart of electricity use](docs/previews/gridcraft.webp)](docs/previews/gridcraft.webp) | [![A solar energy presentation with slide thumbnails](docs/previews/deckcraft.webp)](docs/previews/deckcraft.webp) |

</details>

[Browse the full project catalog](https://github.com/Jirkas-prog/Jirkas-prog/blob/main/catalog.md)

## Install and use Craft Hub

1. Install **Craft Hub** first. It requires Android 10 or later. The target tablet is the Samsung Galaxy Tab S9.
2. Open Craft Hub. Choose **Install all** or select an individual app.
3. The first time you install an editor, allow Craft Hub to install unknown apps in Android settings. Confirm the prompts from the system installer.
4. Tap **Open** to launch an installed app. You can do this offline if Craft Hub has saved a copy of the catalog.
5. Tap **Refresh** to reload the catalog. **Update all** updates installed apps, including Craft Hub.

The current Craft Hub interface is in Czech. This guide uses English translations of its button labels. One tap starts the queue. Android asks you to confirm first-time installations. For later updates, Android may skip the prompt if its policies allow this and Craft Hub is the installer of record or is updating itself. Craft Hub handles updates that require confirmation too. You don't need root access or a way around the system installer.

Downloads continue in a foreground service with a notification when you switch apps. Tap **Resume** to restart an interrupted queue. Craft Hub skips versions already installed and updates itself last because Android stops the old process when it replaces the APK. Reopen Craft Hub afterwards.

Since **Craft Hub 1.0.2**, a dropped connection no longer discards the part of the current APK already downloaded. Craft Hub uses HTTP Range to resume, then verifies the SHA-256 of the entire file and the app signature before installation. If the server cannot resume the transfer or Android clears the cache, Craft Hub downloads the file again. **Cancel queue** removes the partial APK. The cache holds at most one package at a time.

## Performance and usability work — October 19, 2026

| Priority | Task | Status |
| --- | --- | --- |
| P1 | Resume interrupted downloads and verify the portion already on disk. | Completed in 1.0.2. Tests covered timeouts, truncated transfers, HTTP 206 and a fallback to HTTP 200. |
| P1 | Disconnect canceled transfers, clear the cache and keep unfinished work separate from the next queue. | Completed in 1.0.2. Each queue finishes its work, including cleanup, before the next one runs. |
| P1 | Refresh installation status on return and eliminate duplicate package queries. | Completed in 1.0.2. Each card needs one query instead of two, even when selecting the whole suite. |
| P1 | Test recovery, corrupt cached data and a new download started during cancellation. | Completed. The parser and downloader passed 78 checks. See [Android test results](VALIDATION.md) for additional scenarios. |
| P1 | Report a PDF as saved only after writing it back to the selected Android document. | PdfCraft tablet2 waits for the document provider to complete the write. A rejected write leaves changes marked as unsaved. Other editors still need the same workflow tested. |
| P2 | Improve touch targets, keyboard handling, rotation and multi-window support. | In progress. PdfCraft 0.9.2-tablet2 has larger primary controls and scrollable toolbars for narrow windows. Other dialogs and editors still need work. The target is at least 48 dp, following [Android accessibility guidance](https://developer.android.com/guide/topics/ui/accessibility/views/apps-views). |
| P2 | Measure startup time, memory use, redraws and power consumption with large documents, previews and background tasks. | Profiling on the Tab S9 is still pending. There are no measured speed or battery savings yet. |
| P2 | Reduce native library size and measure the impact on filters and exports. | The APKs total 470.11 MiB. Nearly all of that comes from `.so` files, including embedded data. Changing icons alone would have little impact. PhotoCraft and VectorCraft already use ThinLTO and one codegen unit. Further changes need benchmarks. |
| P2 | Finish testing saves, S Pen input, audio and resuming from the background in all 12 editors. Automate release checks. | Gestures were tested in five editors on an emulator. Physical tablet tests and complete workflows are still pending. |

Rendering 13 cards now takes 13 package queries instead of 26. The effect on overall app speed has not been measured. The first round of changes focused on Craft Hub. The second updated the PdfCraft tablet toolbars and stopped copying all page labels on every frame. The other 11 editors remain on `touch1`.

## What's included

**PdfCraft 0.9.2-tablet2** adds larger tabs, close buttons and primary tools, a scrollable mode bar and document navigation at the bottom. In a narrow window, swipe along the toolbar to reach more tools. You can enter a page number or zoom percentage directly. [Changes and build instructions](android-port/README.md).

This update also fixes saving back to Android documents. PdfCraft reports success only after writing to the selected destination. The PDF properties dialog and some other desktop dialogs still need work in narrow windows.

The **touch1** release brings the same gestures to all 12 editors. Pan with one finger. Hold for about half a second and drag to select content or use the active tool. Use two fingers to zoom and pan at the same time. Short taps and immediate S Pen input still work. Choose **Refresh → Update all** to update. [Implementation details and source patches](android-port/README.md).

The suite includes CADCraft, DeckCraft, DesignCraft, EffectCraft, FilmCraft, GridCraft, LightCraft, PdfCraft, PhotoCraft, SoundCraft, VectorCraft and WordCraft. These are experimental community ARM64 ports. Check functionality and touch controls on your own tablet. See [APK-NOTES.txt](APK-NOTES.txt) for details.

The standalone ArtCraft AI app and the original desktop ArtCraft Launcher have no Android APK in this suite. Craft Hub is an independent native Android launcher inspired by [ArtCraft Launcher](https://github.com/storytold/craft-launcher). It retains the visual style and permitted app icons, excludes the protected ArtCraft logo and has no official affiliation with the ArtCraft team.

## How updates work

Craft Hub updates apps from **published APKs**. It does not compile source code from Git. The maintainer builds the new APKs, increments their `versionCode`, updates the catalog with the included tool and publishes the APKs and catalog together on `main`. Craft Hub offers the new versions at its next check.

- [Build and publication guide](BUILDING.md)
- [Catalog and exact checksums](catalog.json)
- [Source revisions for the distributed apps](sources.json)
- [Verification results and test coverage](VALIDATION.md)
- [Licenses and attribution](ATTRIBUTION.md)

In **Source**, you can choose a different public GitHub repository with the same catalog format on its `main` branch. Its APKs must use the same trusted signing key as this suite. Craft Hub downloads over HTTPS and verifies file size, SHA-256, package ID, version code and signature before installation. It never offers downgrades. If an installed app has a different signature, Craft Hub leaves the app and its data intact.

The SHA-256 fingerprint of the public signing certificate is `f28bb27cd24137bb5f89af5dc377c6f67dbf214e9b9f5125b7fb14af1bce536e`.
The repository contains neither the private signing key nor its password.
