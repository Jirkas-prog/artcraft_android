# Touch controls for the Android ports

PdfCraft **0.9.2-tablet2** builds on the shared `touch1` gestures. The Android interface has larger tabs and close buttons, a scrollable mode bar and document navigation at the bottom in place of the long right-hand toolbar. Primary touch targets measure 48 points at the default UI scale. Reducing the scale also makes the targets smaller. Swipe horizontally along a toolbar to reach additional tools. The first button on the bottom bar opens the side panel selector.

You can still enter a page number and an exact zoom level. PdfCraft now copies the page labels only when you submit a page number, instead of on every frame. Tabs retain their existing switching, reordering and unsaved-change checks. The layout changes apply to the main Android controls in PdfCraft. Other editors and some dialogs still use their original layouts.

This release also fixes how PdfCraft saves Android documents. After saving the working copy, the shared save routine calls the Android document provider. PdfCraft displays **Saved** and clears the unsaved-changes flag only after the provider confirms the write. If the provider rejects the write, PdfCraft reports the error and keeps the changes so you can retry or use **Save As**. This applies to files opened through Android, files selected in the app and new destinations. Providers that use the Storage Access Framework (SAF), including remote providers, cannot all guarantee atomic replacement. Recovery after an interrupted write depends on the provider.

All 12 Craft APKs use the same `touch1` gesture recognizer.

- A short tap acts as a click.
- Drag one finger to pan. Moving more than 8 points within the first 500 ms starts a pan. That gesture cannot turn into a selection.
- Hold for at least 500 ms to start a left-button drag. Use it to select text, cells or objects, or to apply the active tool.
- With two fingers, change the distance between them to zoom and move their midpoint to pan. Lifting one finger does not start a selection.
- The S Pen and mouse respond immediately. The app also receives pen pressure.

Panning stops at the boundaries of the document and its panel. If there is no more content in that direction, the view stays at the edge.

## Build

See `../sources.json` for the base revisions of the apps and builder. The versions in `release.json` refer to the **Android wrappers**. The upstream library versions remain unchanged. Incrementing the wrapper patch version raises the Android `versionCode` by one. The `-touch1` suffix identifies the gesture changes. `cargo-apk2` rejects manually specified `version_code` and `version_name` in the Android metadata.

Run this command after the builder generates the launcher and copies the vendored libraries, before compiling and signing.

```bash
python3 /path/to/artcraft_android/android-port/apply.py "$ROOT" "$APP"
```

Set `$ROOT` to the root directory of the community builder and `$APP` to an app ID such as `photocraft`. Keep the existing builder integration fixes, especially SoundCraft playback initialization, and use the same private signing key.

The script performs four steps.

1. Check and apply the matching UI patch from `patches/`. Stop if the source differs from the expected content.
2. Distinguish pen input from finger input in the winit Android backend. Disable immediate conversion of finger touches to left-button presses in egui-winit.
3. Add the shared `gestures/android_touch.rs` module and its raw input hook to the generated Android wrapper.
4. Set the Android wrapper version from `release.json`.

For PdfCraft, the script also copies `tablet/pdf_chrome.rs`, `tablet/tablet_layout.rs` and `saving/save_bridge.rs` into the UI crate and registers the Android write callback. The patch in `patches/pdfcraft.patch` enables the tablet toolbars and write confirmation on Android only. Desktop builds keep the original toolbars and save behavior.

You can rerun the script safely. PhotoCraft and VectorCraft use copies of their custom adapters in `source/<app>/apps/<app>-android`. The other editors use a generated shell in the same directory layout. PdfCraft and LightCraft already support simultaneous panning and zooming, so only the shared input handling is needed for their main canvases.

Build the ARM64 release with NDK r28c and 16 KB ELF alignment, as in the original release. Import the finished APKs with `../tools/publish_catalog.py`. Never reuse a published path or `versionCode` for different content.

## Verification

```bash
cargo test --locked --manifest-path android-port/gestures/Cargo.toml
cargo clippy --locked --manifest-path android-port/gestures/Cargo.toml --all-targets -- -D warnings
cargo test --locked --manifest-path android-port/tablet/Cargo.toml
cargo clippy --locked --manifest-path android-port/tablet/Cargo.toml --all-targets -- -D warnings
cargo test --locked --manifest-path android-port/saving/Cargo.toml
cargo clippy --locked --manifest-path android-port/saving/Cargo.toml --all-targets -- -D warnings
python3 tools/test.py
python3 android-port/tests/verify_release.py /path/to/builder/output
```

The gesture test crate uses the same source as the APKs. It checks taps, pans, hold timing, transitions between one and two fingers, cancellation, focus loss, invalid coordinates and pen input. A test using a real `egui::InputState` checks simultaneous zooming and precise panning with no button pressed.

The `tablet` crate tests the same scrollable row used in the APK at widths of 240, 360, 600 and 1200 points. Integration tests send events through the production gesture filter. Dragging scrolls the tools without clicking, while a short tap activates the button.

`tests/GestureProbe.java` is a separate test instrument for an **isolated emulator**. The distributed apps do not include it. Build it with `python3 android-port/tests/build_probe.py`. Git ignores the resulting `build/gesture-qa.apk`. After installing it on the test emulator, you can run a pinch gesture with this command.

```bash
adb -s emulator-5554 shell am instrument -w -e mode pinch -e x 900 -e y 600 -e dx -100 -e dy -100 -e scale 1.6 cz.jirkas.craftgestureprobe/.GestureProbe
```

The available modes are `tap`, `swipe`, `hold` (650 ms before dragging) and `pinch`. Coordinates are physical pixels and must lie within the content under test. The probe only delivers input. Check the app's response separately.
