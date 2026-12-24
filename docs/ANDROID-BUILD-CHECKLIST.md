# Android app build checklist (batisseur reference for android-phone)

Use after `batisseur route` selects android-phone. Each line is a gate with a check. Package id is `<pkg>`.
adb is in the SDK's platform-tools (often not on PATH): `ADB=$ANDROID_HOME/platform-tools/adb`.
Items marked [U] are from Android docs knowledge and must be re-verified against current docs when implemented.

## 1. Device ready (before any on-device test)
- `$ADB devices -l`: exactly one device, state "device" (not unauthorized/offline). Several: always pass `-s <serial>`.
- Stay awake while plugged in (so long tests do not lock): first note the current value with
  `$ADB shell settings get global stay_on_while_plugged_in`, then `$ADB shell svc power stayon true` (USB/AC/wireless),
  or `$ADB shell settings put global stay_on_while_plugged_in 3` (3 = AC+USB). Restore the noted value at the end:
  `settings put global stay_on_while_plugged_in <noted value>` [U].
- Confirm awake and unlocked: `$ADB shell dumpsys power | grep -E 'mWakefulness|Display Power'`; wake with `input keyevent KEYCODE_WAKEUP`.
  A secure lock screen still blocks UI tests: owner unlocks or uses a test profile.
- Install: `$ADB install -r app-debug.apk`; launch: `$ADB shell monkey -p <pkg> -c android.intent.category.LAUNCHER 1`.
- Always record: device model, Android version (`getprop ro.build.version.release`), targetSdk, app versionName.

## 2. Permissions (minimal-permissions verifier)
- List requested: `$ADB shell dumpsys package <pkg> | grep -A40 'requested permissions'`. Every one needs a one-line reason in the repo.
- SMS: READ_SMS, SEND_SMS, RECEIVE_SMS, RECEIVE_MMS, RECEIVE_WAP_PUSH are runtime/restricted; Play only allows them for the default SMS
  handler or narrow exceptions [U]. Offline app: INTERNET and REQUEST_INSTALL_PACKAGES only for the GitHub self-updater (owner rule, `docs/APP-SELF-UPDATE.md`), `android:allowBackup="false"`, no READ_CONTACTS unless a feature needs it.
- Test shortcut (device with USB debugging; unverified on device [U]): grant a runtime permission with `$ADB shell pm grant <pkg> <permission>`;
  enable a listener with `$ADB shell cmd notification allow_listener <pkg>/<service>`. Still test the real in-app grant flow once.
- Request in context (when the user taps the feature), handle denial and "don't ask again" with a settings deep link.

## 3. Default-SMS role (only if Snipt-style apps replace the system SMS app)
- Request with RoleManager ROLE_SMS (`android.app.role.SMS`), not the old Telephony intent [U].
- Manifest must declare (all four, or the role is not offered) [U]: receiver SMS_DELIVER with permission BROADCAST_SMS; receiver
  WAP_PUSH_DELIVER with BROADCAST_WAP_PUSH; activity for ACTION_SENDTO (sms:, smsto:, mms:, mmsto:); service for
  ACTION_RESPOND_VIA_MESSAGE with SEND_RESPOND_VIA_MESSAGE.
- As default app we must write sent/received messages to the Telephony provider ourselves.
- Check: `$ADB shell cmd role get-role-holders android.app.role.SMS` shows <pkg>; send and receive a test SMS between two test SIMs.
- Roll back plan: owner can pick the old app again in Settings; document it in INSTALL notes.

## 4. NotificationListenerService
- Service with `android.permission.BIND_NOTIFICATION_LISTENER_SERVICE` and the listener intent-filter. The user grants "Notification access"
  in Settings; no runtime dialog exists. Show an explanation screen first, then deep link `Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS`.
- Check enabled: `$ADB shell settings get secure enabled_notification_listeners` contains <pkg>/<service>.
- Treat notification text as private: never log it, never send it off-device, redact in crash reports.
- Battery: no polling, no foreground service for it; the system binds the listener.
- Notification actions (Mark read, Delete, Reply): keep "stale" (item already gone) apart from "error" in the handler. Conflating them made actions silently not apply in the app (Snipt 1.2.0). Snipt used one notification id per conversation; that is a Snipt choice, not a rule. Check each action from the shade, app closed and open.

## 4a. Voice notes and AI edits
- Recording, speech models, AI proposals with review and undo, Termux tools: `ANDROID-VOICE-AND-AI.md`.

## 5. RemoteInput (reply from notification)
- Build the reply action with RemoteInput + PendingIntent; for RemoteInput the PendingIntent must be FLAG_MUTABLE on Android 12+ [U].
- Check: post a test notification, reply from the shade, confirm the receiver gets the text (logcat tag of our own receiver, not message body).

## 6. Biometric
- androidx.biometric BiometricPrompt. Authenticators: BIOMETRIC_STRONG, optionally with DEVICE_CREDENTIAL (that combination is not supported on
  API 28-29 [U]). Gate app open and sensitive actions, not every screen. Provide a PIN fallback if no biometrics are enrolled.
- Check on device with enrolled fingerprint: success, cancel, 5 failures lockout, app backgrounded mid-prompt.
- Vault, attempt ids, abort, backup and delete rules: `ANDROID-SENSITIVE-DATA.md`.

## 7. Home-screen widgets
- For glass, follow [launcher contrast and wallpaper tests](ANDROID-WIDGET.md#6-layout-and-look).
  For clear glass, keep refraction on app-owned layers and omit blur. Test moving text behind controls. For an actual wallpaper
  inside the app, verify a translucent first frame, FLAG_SHOW_WALLPAPER, theme switching and
  scrolling without trails. A colour palette alone cannot mirror the picture.
- Clear glass is for the home page. Browse panels, sheets, settings and editors are frosted so text behind cannot be read.
  Do not trust window blur for this: one vivo phone left the wallpaper sharp although blur was reported as on. Test on the
  phone, use a strong tint, and go near-solid when `isCrossWindowBlurEnabled` is false.
- AppWidgetProvider or Glance. `updatePeriodMillis` has a 30-minute floor [U]; prefer update-on-event over timers (idle-frame-budget).
- Provide a preview image, resizable layouts, solid fallback colours (no live blur in RemoteViews), and tap target >= 48dp.
- Check: add the widget, resize, reboot device, rotate, toggle dark mode; no crash in `$ADB logcat -b crash`.
- Data path, launch token, vault gating, timed rows, animation: `ANDROID-WIDGET.md`.

## 8. Ship gates (run the batisseur verifiers, see APP-VERIFIERS.md)
- idle-frame-budget, jank-budget, memory-budget: `$ADB shell dumpsys gfxinfo <pkg>`, `dumpsys meminfo <pkg>`.
- edge-to-edge-insets, predictive-back (targetSdk >= 36), touch-targets 48dp, reduced-transparency, font scale 1.3.
- Build artefacts: signed release APK/AAB, SHA256SUMS, versionCode bumped, same version on every platform (synchronized-release).
- Restore device settings changed in section 1 and report what was run and the result.
- Release signing: sign with the same certificate as the previous release (a different one blocks in-place upgrade); bump versionCode;
  test `install -r` of the new APK over the previous release APK with data present.
- Schema migrations: test on a copy of a realistic, full-size previous-version database (Snipt: about 10,000 messages), check no rows lost and time taken.
- Parsers and rules: tune on real, masked message shapes, not only synthetic ones (synthetic held-out set 86% before tuning, real shapes still needed fixes).
  Keep real private samples outside the repo; the owner decides when to delete them.

## 8a. UI and UX checks
- Text contrast ≥ 4.5:1 in every theme (Snipt darkened Light-mode text); screenshot each theme on a device (unverified on device for 1.2.0).
- Open every text input with the keyboard up: the field and its actions must stay visible (Snipt keyboard fix, device-verified).
- Design option for suitable tabs: hide a tab or section while it is empty, but keep a visible way to add content, since a hidden tab can be hard to find. Time-limited tabs (e.g. OTP for 15 minutes) say when they expire.
- Swipe and long-press actions are configurable, multi-select has a visible selection bar, and any action that replaces a system app warns first (see §3).

## 9. Build and install (Tauri 2 + Rust core)
- Set the toolchain explicitly in the build command: `JAVA_HOME=<jdk-21> ANDROID_HOME=<sdk> NDK_HOME=<sdk>/ndk/<ver>
  npx tauri android build --apk --target aarch64` (agents and chain scripts do not inherit your shell profile).
- Shared machine: cap and serialize Rust builds, `CARGO_BUILD_JOBS=6 flock <shared>/cargo.lock <cargo or tauri cmd>`, for
  every build and `cargo test`; Gradle `-Xmx2g`, `org.gradle.workers.max=4`. Why: parallel Android builds caused an OOM.
- APK: `src-tauri/gen/android/app/build/outputs/apk/universal/release/app-universal-release.apk` (debug:
  `.../universal/debug/app-universal-debug.apk`). Copy it to `dist/<App>-arm64-v<version>.apk` before the next build.
- The Tauri build flips the file mode of `src-tauri/gen/android/gradlew`: revert it (`git checkout -- <path>`) and
  exclude it from commits.
- Upgrade in place with `$ADB install -r <apk>` (keeps data); check the output says "Success" before any device test.
- Wireless debugging adds a second transport for the same phone (`adb-<serial>-<id>._adb-tls-connect._tcp`), so plain
  `adb` fails with "more than one device": pass `-s <serial>` or `$ADB disconnect <that name>`.
- "no devices" while the phone is plugged in: USB is in charging/PTP mode with USB debugging off, or the authorization
  prompt was not accepted; replug and accept it on the phone. If the link keeps dropping, try another cable, port or USB mode.
