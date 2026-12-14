# Updating an app without an app store

**Owner rule (permanent, 2026-12-15):** every Android app (phone, tablet, TV) and every Linux app (desktop GUI, kiosk,
CLI) we build updates itself from its GitHub releases, until the owner says otherwise or the app is listed in a store
or distro repository (then that build drops it). batisseur enforces it as the `store-free-self-update` verifier on
the android-phone, android-tablet, android-tv, linux-desktop-gui, linux-kiosk-touch and cli-linux packs.
Linux services (daemon-linux) never replace themselves (a persistent-service change the owner runs); they follow the
`update-notice` rule instead (owner rule, 2026-12-15): tell, and let the owner update with one command.

From LiQuiD 1.4 to 1.5 (2026-12-11, Android TV) and Snipt 1.4.0 to 1.4.1 (2026-12-15, phone, Tauri + Kotlin plugin).
Checked end to end on a Fire TV Stick and on a vivo phone with Android 16 (test builds updated themselves from live GitHub).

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

## Phone lessons (Snipt 1.4.x, Android 16)
- Check reads only the release JSON; download the APK only after the user taps Install (mobile data), then run the
  same checksum, package and versionCode checks.
- Without the "install unknown apps" grant, open `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` with `package:<pkg>` and
  tell the user to come back and tap Install again (`PackageManager.canRequestPackageInstalls()`).
- Android 12+ installs a self-update **without asking** when the app holds REQUEST_INSTALL_PACKAGES. Set
  `SessionParams.setRequireUserAction(USER_ACTION_REQUIRED)` (API 31+) so the user always confirms ("Update this app?").
- The commit PendingIntent must be `FLAG_MUTABLE` on an explicit receiver (Android adds the result to it).
- A phone app cannot reopen itself after the update: starting an activity from `MY_PACKAGE_REPLACED` is a blocked
  background start. Post a notification "<App> X is installed. Tap to open" instead (it works and opened the app).
- With a WebView UI, do the network part natively; the WebView CSP keeps no network hosts.
- Errors from the native side must be plain sentences: the UI shows them as they are.
- Before going online, update the privacy policy, README and any "no internet" wording in the app and store notes.
- Play forbids self-updating apps: a Play build leaves out the updater and its two permissions.

## Linux apps (Snipt 1.5.0, Tauri desktop)
- Same release: a `<app>-linux-<arch>.tar.gz` bundle that carries its own user-scoped installer, plus `SHA256SUMS`.
- Check `releases/latest` after each start (GUI) or with an `update` command (CLI); offer, never install unasked.
- Use the system `curl` instead of an HTTP library: `--proto =https --proto-redir =https --tlsv1.2 --max-redirs 5
  --max-filesize N`, and only start from github.com / api.github.com URLs. Check SHA-256 in-process.
- Install with the bundle's own installer into ~/.local (no sudo, no root), never touching user data.
- Only update a copy that runs from the installed path (~/.local/bin/<app>); for any other copy (dev build, distro
  package) say how to update instead. After a self-update Linux reports the running file as `<path> (deleted)`.
- Offer "Restart now": start the installed binary a second later through `sh -c 'sleep 1; exec "$0"'`, then quit.
- Test without touching the real install: run the install step with `HOME` set to a temp directory against the
  live release (Snipt: `cargo test -p tauri-plugin-telephony -- --ignored live_update`).

## Linux services (update-notice)
- At most once a day, check `releases/latest` (same curl and host rules as the Linux apps). No download.
- When a newer version exists, write one line to the log and show it in the status output
  ("<service> X is available; run <service> update"). Never install on its own.
- `<service> update` (run by the owner): download the bundle, check SHA256SUMS, keep the current binary as
  `<name>.old`, install user-scoped (no sudo), `systemctl --user restart <unit>`, wait for it to be active and pass
  its health check; if not, put `<name>.old` back, restart again and say the update was rolled back.
- Test: a test build with a lower version shows the notice; `update` reaches the new version healthy; a deliberately
  broken bundle in a local test release rolls back.

## Other makers' apps (add-ons)
- Same flow, but take the hash from the release asset's `digest` field (`sha256:<64 hex>`); no SHA256SUMS needed.
- Choose the asset that fits the device's CPU type.

## Tests
- Emulator: install the previous public release, let it update from live GitHub, check settings are kept.
- Device: install a test build with a lower version (LiQuiD used "1.3.9") and let it update itself.
- Two-step trick when the newest public release is the same version: give the test build the public versionName with
  a versionCode between the public one and the next release, install it with adb (data kept), publish the next
  release, then let the test build update itself. `adb install -r` of the new build also fires MY_PACKAGE_REPLACED.
- Release notes must say when an update needs the computer (for LiQuiD: when the accessibility XML changed).
