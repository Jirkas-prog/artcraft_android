# Build verification

## PdfCraft 0.9.2-tablet2 — October 19, 2026

- Release `16779522` uses the same signing certificate as the previous APK. Checks across all 12 editors reconfirmed signatures, versions, ARM64 architecture, native dependencies and 16 KB ELF alignment. The new PdfCraft APK has SHA-256 `12edb01bc5ab16b62ecf5fb4dbc7c6b6f32b14b2953136aabcb5a87ff8372554`.
- Four tests exercised the actual egui layout and shared gesture filter. They checked 48-point touch targets, access to the last tool at widths from 240 to 1200 points, text field height, scrolling a toolbar without clicking and a short tap on a button. A deliberately broken variant with a plain horizontal row failed as expected because the last button was out of reach. The tests passed in a clean target directory. The broken variant used a separate build directory.
- The write callback test covered missing initialization, a private file, successful and rejected provider writes, an unknown status, a failed call and a retry after restoring the callback. Both new Rust modules passed formatting checks and Clippy with warnings treated as errors.
- All 78 Craft Hub parser and downloader checks passed again after the catalog update. Rerunning the porting script did not duplicate the modules or the callback.
- The ARM64 APK ran in an isolated Android 15 (API 35) environment with ARM64 translation. Tests used 1600 × 1000, 1000 × 1600 and a narrow 600 × 900 window, all at 240 dpi. They covered scrolling both bars to their last tools, Read mode, advancing a page, entering page 3 and 150% zoom, fitting the page, opening the side panel menu and rotating the device. A pinch zoomed and panned the document at the same time. Holding and dragging selected text.
- The tests exposed a bug in the original wrapper. **Save** marked the document as saved while the file opened through Android remained unchanged. After the fix, the highlight appeared in the original PDF and its SHA-256 matched the working copy. When the test deliberately made the destination unusable, the provider returned `EISDIR`. The app displayed an error, retained the unsaved-changes flag and prompted before closing. Restoring the destination and retrying **Save** produced matching files.
- **Save As** created a new PDF in Downloads through the system picker. After a further edit, **Save** updated the new destination through its content URI. The destination and working copy had matching SHA-256 digests. After the process stopped and the original file was reopened from Downloads, all three highlights were still visible.
- Android stopped the process when the test revoked special file access. On restart, the app offered recovery and restored the second, unsaved highlight. This case does not cover every type of crash. The inspected log contained no AndroidRuntime error.
- The public catalog and the complete APK downloaded from GitHub matched version `16779522`, a size of 39,707,515 bytes and the expected SHA-256. In the emulator, Craft Hub 1.0.2 offered an update from `16779521`, downloaded the public APK and installed `16779522` after system confirmation. Android listed `cz.jirkas.crafthub` as the installer and the Hub card showed the current version.

Only PdfCraft and the catalog changed in this release. The other 11 editors remain on `touch1`. The desktop PDF properties dialog still does not fit in a 400 dp window. Other dialogs and editors also need work. Performance and power consumption have not been measured on a physical Galaxy Tab S9. Atomic file replacement cannot be guaranteed across all Storage Access Framework (SAF) providers.

## Craft Hub 1.0.2 — October 19, 2026

- The parser and production downloader passed 78 automated checks. New cases covered resuming truncated or timed-out transfers, the correct HTTP 206 range, a server ignoring Range and returning 200, an incorrect Content-Range, a corrupt cached prefix or complete file, canceling a blocked read and starting a replacement download at the same time. Existing security and signature checks remained in place.
- A controlled transfer retained all but the last byte. The next request read exactly one byte from the network and the complete file matched the expected SHA-256. A complete verified copy needed no further network request. This measured bytes transferred in the test. Network speed on the tablet was not measured.
- A request to the public GitHub source for bytes 0–1023 returned HTTP 206 and exactly 1,024 bytes.
- In an isolated Android 15 (API 35) emulator, uninstalling GridCraft outside Craft Hub changed the installed count from 12 to 11 on returning to the same activity, without a manual catalog refresh.
- The test dismissed the Android installation prompt and then canceled the paused queue. Cancellation removed the partial APK placed in the cache for the test, preserved the rest of the cache and left the app responsive.
- With the network unavailable and the process stopped, the queue record and 6,279,614 bytes of the 12,559,228-byte GridCraft APK survived. After connectivity returned, resuming completed the download, verification and confirmed installation from the public catalog. Android listed `cz.jirkas.crafthub` as the installer of version `16779265`.
- `apksigner` verified release APK `10002` and confirmed that its certificate matched the previous release. Test APK `9998`, built from the current source, was used only for the self-update check and is excluded from the catalog.
- In the emulator, tapping **Update** on the Hub card upgraded test build `9998` to public release `10002`. After reopening, Craft Hub showed 1.0.2 as current. The queue was empty, the installation session had been removed and Android listed Craft Hub itself as the installer. The inspected log contained no AndroidRuntime error.
- The public catalog listed Hub 1.0.2. The complete 936,875-byte APK downloaded from GitHub matched SHA-256 `e5016c3184835bc992d63d5fb24351b23c923b71cff5346315a6dc328cc70a3c`.

No performance measurements were taken on a physical Galaxy Tab S9. The README tracks proposed editor optimizations separately. This release did not change the editor binaries.

## Touch controls in touch1 — October 18, 2026

- All 12 Android wrappers received a higher `versionCode` and a `-touch1` version suffix. See [android-port/release.json](android-port/release.json) for the exact values. The signing certificate stayed the same so existing installations could be updated.
- The shared gesture recognizer passed 11 automated tests, `cargo fmt --check` and Clippy with warnings treated as errors. Tests covered tapping, panning without a button press, the 500 ms hold threshold, simultaneous zoom and pan, transitions between one and two fingers, cancellation, focus loss, invalid coordinates and pen input.
- Two regression tests also ran against temporarily restored faulty implementations. One counted the initial movement twice. The other made the selection jump to the midpoint between two fingers. The tests caught both faults. The final tests passed in a clean build directory.
- The actual ARM64 APKs ran on an Android 15 (API 35) Google APIs x86_64 emulator with ARM64 translation in a 1600 × 1000 window at 240 dpi. A separate test instrument delivered touch events. Testers checked the results in the rendered app.
- **PdfCraft** panned without selecting text, zoomed from 38% to 60% while panning and selected text after a hold.
- **GridCraft** scrolled without changing the active cell, zoomed smoothly from 100% to 160% while panning and selected a range after a hold.
- **CADCraft** panned the sample drawing. A combined 1.3× zoom and pan placed the reference point at the expected coordinates (548, 558). Holding selected 21 objects.
- **WordCraft** panned the document, zoomed from 100% to 130% while panning and selected 17 words after a hold.
- **PhotoCraft** panned without leaving a mark while the brush was active. A combined zoom and pan placed the reference point at the expected coordinates (612, 543). After the rectangular selection tool was activated, holding and dragging created a selection.
- **DeckCraft and DesignCraft** installed and rendered their start screens. Visual checks for EffectCraft, FilmCraft, SoundCraft, VectorCraft and LightCraft were incomplete. The emulator started showing a black screen and reporting `invalid color buffer` errors from the graphics backend. It then stopped rendering GridCraft, which had passed earlier. A running process alone does not establish that the UI works. These five editors passed build and APK checks, but their gestures still need testing on a device.
- [android-port/verification.json](android-port/verification.json) records the final APK checks for signatures, versions, SHA-256, ARM64, complete native dependencies and at least 16 KB alignment for all ELF LOAD segments. The script rejects incomplete suites.

The public catalog excludes the test instrument. Tests used synthetic documents and no user files. The full upstream CI suites were not run for all apps. Testing on a physical Galaxy Tab S9 with an S Pen is still pending. Holding activates the current tool. To select content in a graphics editor, choose a selection tool first.

## Original Craft Hub 1.0.1 release — October 18, 2026

The following checks cover the original launcher release, Craft Hub 1.0.1 (`10001`), built with Android SDK 35.

### Completed checks

- The production catalog parser and downloader passed 48 automated checks covering invalid addresses, redirects, signing certificate fingerprints, duplicates, numeric ranges, deeply nested JSON, self-update ordering, downgrades, incorrect hashes or sizes, cancellation and file cleanup.
- The launcher was built and its signed release APK checked with Android SDK `apksigner` and `aapt2`.
- All 13 APKs were checked for size, SHA-256, package name, version and a shared signing certificate. The 12 editors use ARM64 native libraries. Their builds included dependency and 16 KB ELF alignment checks.
- The launcher ran in an isolated Android 15 (API 35) AOSP ATD x86_64 emulator. AndroidRuntime logged no app crash.
- The layout displayed three, two and one column at 1600 × 1000, 1000 × 1600 and 800 × 1000 respectively, at 240 dpi. The test included rotating the device while the app was running.
- The app used a saved catalog when offline, rejected an invalid source and prevented installation of ARM64 apps on a device without ARM64 support.
- The app explained the missing installation permission. On an ATD image without the Settings app, it also displayed a fallback information dialog.
- Denying notification permission did not prevent the queue from starting. After an HTTP error, the queue survived a process restart and could be canceled. This test supplied a cached catalog to the emulator and left the distributed APK unchanged.
- **Self-update from 0.9.9 (`9999`) to 1.0.1 (`10001`) used the public catalog and APK in this repository.** Tapping **Update all** started the download and installation through Craft Hub. Android listed `cz.jirkas.crafthub` as the installer. After reopening, the app was current, the queue was empty and the saved installation session was gone. Android required no additional confirmation in this configuration.
- All 13 public APK URLs returned HTTP 200 and the expected file size. The complete launcher APK downloaded from its public URL matched the catalog SHA-256 of `7d7ccd9bad93bb48785f26b249673bc3cb61b8d3a002d6c3eca1f405518831ea`.

### Scope and limitations

Testing on an x86_64 emulator does not establish how the suite behaves on a Galaxy Tab S9. Touch input, the S Pen, graphics drivers, file handling, audio and the workflows of the 12 native apps still need testing on a physical tablet. First-time installation and system prompts can differ between Android and Samsung One UI. See [APK-NOTES.txt](APK-NOTES.txt) for details about the ports.

Test build `0.9.9` was used only to check the upgrade path to the released APK. The public catalog excludes it. Craft Hub does not require root access.
