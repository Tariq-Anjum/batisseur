# Android app build checklist (batisseur reference for android-phone)

Use after `batisseur route` selects android-phone. Each line is a gate with a check. Package id is `<pkg>`.
adb lives at /mnt/MD/AI-tools/android-sdk/platform-tools/adb (not on PATH): `ADB=/mnt/MD/AI-tools/android-sdk/platform-tools/adb`.
Items marked [U] are from Android docs knowledge and must be re-verified against current docs when implemented.

## 1. Device ready (before any on-device test)
- `$ADB devices -l`: exactly one device, state "device" (not unauthorized/offline). Several: always pass `-s <serial>`.
- Stay awake while plugged in (so long tests do not lock): `$ADB shell svc power stayon true` (USB/AC/wireless),
  or `$ADB shell settings put global stay_on_while_plugged_in 3` (3 = AC+USB). Restore at the end: `settings put global stay_on_while_plugged_in 0` [U].
- Confirm awake and unlocked: `$ADB shell dumpsys power | grep -E 'mWakefulness|Display Power'`; wake with `input keyevent KEYCODE_WAKEUP`.
  A secure lock screen still blocks UI tests: owner unlocks or uses a test profile.
- Install: `$ADB install -r app-debug.apk`; launch: `$ADB shell monkey -p <pkg> -c android.intent.category.LAUNCHER 1`.
- Always record: device model, Android version (`getprop ro.build.version.release`), targetSdk, app versionName.

## 2. Permissions (minimal-permissions verifier)
- List requested: `$ADB shell dumpsys package <pkg> | grep -A40 'requested permissions'`. Every one needs a one-line reason in the repo.
- SMS: READ_SMS, SEND_SMS, RECEIVE_SMS, RECEIVE_MMS, RECEIVE_WAP_PUSH are runtime/restricted; Play only allows them for the default SMS
  handler or narrow exceptions [U]. Offline app: no INTERNET, `android:allowBackup="false"`, no READ_CONTACTS unless a feature needs it.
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

## 5. RemoteInput (reply from notification)
- Build the reply action with RemoteInput + PendingIntent; for RemoteInput the PendingIntent must be FLAG_MUTABLE on Android 12+ [U].
- Check: post a test notification, reply from the shade, confirm the receiver gets the text (logcat tag of our own receiver, not message body).

## 6. Biometric
- androidx.biometric BiometricPrompt. Authenticators: BIOMETRIC_STRONG, optionally with DEVICE_CREDENTIAL (that combination is not supported on
  API 28-29 [U]). Gate app open and sensitive actions, not every screen. Provide a PIN fallback if no biometrics are enrolled.
- Check on device with enrolled fingerprint: success, cancel, 5 failures lockout, app backgrounded mid-prompt.
- Vault, attempt ids, abort, backup and delete rules: `ANDROID-SENSITIVE-DATA.md`.

## 7. Home-screen widgets
- AppWidgetProvider or Glance. `updatePeriodMillis` has a 30-minute floor [U]; prefer update-on-event over timers (idle-frame-budget).
- Provide a preview image, resizable layouts, solid fallback colours (no blur in RemoteViews), and tap target >= 48dp.
- Check: add the widget, resize, reboot device, rotate, toggle dark mode; no crash in `$ADB logcat -b crash`.
- Data path, launch token, vault gating, timed rows, animation: `ANDROID-WIDGET.md`.

## 8. Ship gates (run the batisseur verifiers, see APP-VERIFIERS.md)
- idle-frame-budget, jank-budget, memory-budget: `$ADB shell dumpsys gfxinfo <pkg>`, `dumpsys meminfo <pkg>`.
- edge-to-edge-insets, predictive-back (targetSdk >= 36), touch-targets 48dp, reduced-transparency, font scale 1.3.
- Build artefacts: signed release APK/AAB, SHA256SUMS, versionCode bumped, same version on every platform (synchronized-release).
- Restore device settings changed in section 1 and report what was run and the result.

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
  prompt was not accepted; replug and accept it on the phone.
