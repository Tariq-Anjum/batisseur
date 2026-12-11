# Updating an app without an app store

From LiQuiD 1.4 to 1.5 (2026-12-11), a sideloaded Android TV app; the same works for any sideloaded Android app.
Checked end to end on the emulator against live GitHub, and on a Fire TV Stick (a test build updated itself).

## Release side
- Each release has a `vX.Y` tag, the APK, and a `SHA256SUMS` file listing the APK's hash.
- versionCode goes up every release. Let the publish script read the tag from versionName, so they never disagree.
- Always the same signing key: Android refuses an update signed with another key. Settings survive an update.

## App side
- Check `https://api.github.com/repos/<owner>/<repo>/releases/latest` once per start. If it failed (network not up
  yet), allow another check at the next start of the screen after two minutes. No background service, no timers.
- If the user leaves the screen while the download runs, keep the result and offer it when they come back.
- Only https, only github.com, api.github.com and *.githubusercontent.com. Follow redirects yourself and check
  each hop.
- Download, compute SHA-256, compare with SHA256SUMS; read the downloaded APK with `getPackageArchiveInfo` and offer
  it only when its versionCode is higher than the installed one. Anything unreadable counts as "not newer".
- Install through a `PackageInstaller` session after the user chooses Install. Android asks once more: on
  `STATUS_PENDING_USER_ACTION` start the intent it hands back. `STATUS_FAILURE_ABORTED` means Cancel, not an error.
- Manifest: `REQUEST_INSTALL_PACKAGES`. The user must also allow the app to install apps; on a TV the installer script
  sets it once with `adb shell appops set <pkg> REQUEST_INSTALL_PACKAGES allow` (the TV still asks before each update).
- Add a `MY_PACKAGE_REPLACED` receiver for anything that must happen after the update (LiQuiD reopens its home screen).
- A menu item "Updates" with the first lines of the release notes lets users check by hand.

## Other makers' apps (add-ons)
- Same flow, but take the hash from the release asset's `digest` field (`sha256:<64 hex>`); no SHA256SUMS needed.
- Choose the asset that fits the device's CPU type.

## Tests
- Emulator: install the previous public release, let it update from live GitHub, check settings are kept.
- Device: install a test build with a lower version (LiQuiD used "1.3.9") and let it update itself.
- Release notes must say when an update needs the computer (for LiQuiD: when the accessibility XML changed).
