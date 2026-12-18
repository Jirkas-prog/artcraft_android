# Building and publishing

## Craft Hub

Craft Hub is a native Java app that uses only the Android SDK. It requires no external runtime libraries, Gradle, WebView or server. To build it, install Python 3.11 or later, JDK 17 or later, Android SDK Platform 35 and Build Tools 35.0.0. Set `ANDROID_HOME` to the SDK directory.

```bash
export ANDROID_HOME=/opt/craft-android/sdk
export CRAFT_SIGNING_KEY=/path/outside/repository/artcraft-builder.jks
export CRAFT_SIGNING_PASSWORD_FILE=/path/outside/repository/.keystore-password
python3 tools/build_launcher.py
```

The password file contains the keystore password. The private key uses the same password. The build writes the APK to `build/`, which Git ignores. **Use the same signing key as the published APKs.** A new key would prevent updates to existing installations. The build keeps the password out of command-line arguments and logs.

The launcher version lives in `launcher/version.json`. Increment `versionCode` and update `versionName` for every published build. To test an upgrade, you can build an older version with `--version-code 9999 --version-name 0.9.9`. Keep that test build out of the published catalog.

## Tests

```bash
sudo apt-get install libandroid-json-java  # host JVM tests only
python3 tools/test.py
```

The tests run the production parser and downloader against controlled responses. They cover invalid sources and redirects, numeric ranges, an untrusted signature, duplicates, self-update ordering, downgrade attempts, corrupt or truncated APKs, HTTP Range requests, servers that ignore Range, verification of the full file including the cached prefix, cancellation of a blocked read and an immediate replacement download. The app contains no test HTTP server or exception to HTTPS validation.

Before release, test the Android workflow as well. Check first-time installation, denied permissions, accepting and canceling the system installer, moving the app to the background, restarting, updating multiple apps and updating Craft Hub from an older APK. Host tests cannot exercise the Android installer.

## Suite APKs and catalog

The Craft apps were built from the revisions in `sources.json` using the community [artcraft-android builder](https://github.com/MostafaXS1/artcraft-android). The original builds and development environment are maintained separately. This repository hosts the finished APKs and the launcher source.

You can reproduce the `touch1` changes using [android-port/apply.py](android-port/apply.py), the shared gesture module and the individual canvas patches. See [android-port/README.md](android-port/README.md) for builder integration and tests. Increment `[package].version` in the Android wrapper. The version of `cargo-apk2` used here rejects `version_code` and `version_name` specified directly in Android metadata.

### Import signed APKs

```bash
python3 tools/publish_catalog.py /path/to/new-apks
python3 tools/publish_catalog.py build/craft-hub-10002.apk
python3 tools/test.py
```

The tool verifies signatures, metadata and CPU architecture. It copies each APK to `apk/<app>-<versionCode>.apk` and generates `catalog.json`, `SHA256SUMS.txt` and the embedded offline catalog. It rejects a different signing certificate, downgrades and changes to a previously published version code. Keep the package ID unchanged across updates. Before rebuilding a Craft APK, increment the Android wrapper version so `cargo-apk2` generates a higher `versionCode`.

Publish the catalog and new APKs to `main` in **one commit** so that every link works as soon as the catalog appears. Older files keep their original paths so previously downloaded catalogs still work. Each APK is under 100 MiB and stored directly in Git. These files are not Git LFS pointers. Retaining past binaries increases the repository size over time. Substantially larger APKs would require changes to the catalog, downloader and size limits to support release assets.

For each new Craft Hub release, update the direct download link in the README too. Stage the reviewed files with `git add`, commit with `git commit` and publish with `git push origin main`. The script does not push changes.

Keep keystores, passwords, access tokens and private document contents out of Git. The `.gitignore` file covers common signing filenames. Store the key outside the working copy.
