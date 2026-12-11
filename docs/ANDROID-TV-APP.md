# Android TV and Fire TV app guide (batisseur reference for android-tv)

Use after `batisseur route` selects android-tv. Learned building LiQuiD 1.0 to 1.7 (2026-12-10/11), an ad-free home
screen: https://github.com/Tariq-Anjum/LiQuiD. Devices: Fire TV Cube 2nd gen and Fire TV Stick 4K Max 1st gen
(both Fire OS 7, Android 9 base; the stick is 32-bit), Xiaomi Mi Box S (Android TV 9).
Labels: [V] seen on a real TV, [E] emulator only, [U] not yet tested.
Design rules for the screen itself (glass, focus, sizes): verre `docs/TV-RULES.md`.
Updates without a store: [APP-SELF-UPDATE.md](APP-SELF-UPDATE.md).

## 1. Build shape
- LiQuiD is plain Java with Android Views, no libraries, minSdk 28, about 4,200 lines; it builds with the SDK alone.
  The pack's compose-tv candidate is fine for ordinary apps; for a home screen, Android 9 support and size mattered more.
- Check the minimum Android of every UI library before choosing it: the open-source "liquid glass" libraries checked
  2026-12-10 needed Android 13, which no Fire TV has. Draw the effect yourself (verre TV-RULES).
- Manifest: categories LAUNCHER and LEANBACK_LAUNCHER, a banner drawable, and `uses-feature` leanback and
  touchscreen with `required="false"`, so both Fire TV and Android TV list the app [V].
- One release key for life; back it up off the machine; never commit it. Never change the app id: an early working
  name stays forever (LiQuiD is still `local.foyer`).
- Each permission needs a written reason. LiQuiD: network state, internet, read storage (own photos), install packages.

## 2. Remote control
- Every control reachable with arrows, OK and Back; a menu keeps the focus until it closes; long menus scroll (8 rows).
- A chosen tile grows; give the row side padding so the grown tile and its border are not cut at the screen edge [V].
- Blind remote key sequences drift (input lag, focus starting on the ticked row). Press one key, take a screenshot,
  check, then the next.

## 3. Becoming the home screen
### Fire TV [V]
- There is no setting to choose a home app. `cmd package set-home-activity` is ignored; Amazon's launcher cannot be
  disabled (it hosts Settings) or killed ("Cannot kill protected package"). On Fire OS 7 an accessibility service never
  receives the HOME key.
- Android 9 stops other apps from opening for 5 s after Home (APP_SWITCH_DELAY_TIME), so a plain "open my app when
  Amazon's screen appears" takes about 5 s.
- What works: an accessibility service watches window changes; when Amazon's home window appears it registers
  `ConnectivityManager.registerNetworkCallback(request, PendingIntent)`. While a network is up the system itself sends
  that PendingIntent, and the 5 s check accepts the system as sender. Gate test: median 265 ms over 70 real presses,
  slowest 845 ms (coming from Prime Video). No global setting changes; only ACCESS_NETWORK_STATE.
- It needs a network: keep a fallback (cover Amazon's screen with your own picture and start again when the 5 s pass).
- One window event is not enough: check that your screen really came in front and retry. Ignore an Amazon event
  that arrives after your screen already has focus (it covered our own screen). Ignore Alexa, the keyboard and toasts.
- After the app updates itself, Amazon's home is already in front and no window change comes: open Home from a
  `MY_PACKAGE_REPLACED` receiver.
- If the accessibility XML changes between versions, Fire OS keeps the old abilities after an update: switch the
  service off and on from the computer (`settings put secure enabled_accessibility_services`).
- Rejected: LauncherApps.startMainActivity (runs as the caller), the app connecting to the TV's own adb port (far too
  much power), root, disabling Amazon's launcher. A global alarm setting (`min_futurity=0`) works but changes every
  app's alarms; keep it only as a journaled last resort.
### Android TV [V]
- Google's home (`com.google.android.tvlauncher`) has HOME priority 2, so Android picks it before any preferred home
  and `set-home-activity` cannot win. The installer switches it off (`pm disable-user --user 0`) once the helper runs;
  uninstall switches it back on. Vendor home screens (Xiaomi PatchWall) likewise. Checked across a reboot.
- Keep the helper watching Google's home screen too, as a fallback.

## 4. Pressing system Settings for the user (LiQuiD's HDR button)
- Amazon lets no app open its Display pages directly. An accessibility walk opens Settings and presses each row.
- Amazon's first page takes `ACTION_CLICK`; its Display pages accept a click and ignore it, so tap the row's centre
  with a gesture (`canPerformGestures`). Wait until the row stops moving first: a tap during the slide-in hits the
  row beside it.
- Match row names loosely: "Display & Audio", "DISPLAY AND AUDIO", "Display & Audio, 5 of 13" and the US
  "Display & Sounds" are the same row; "Display" is not.
- Stop where a row is missing, and when anything else comes in front. Never press the final Confirm: the user decides.
- TVs differ: the Cube needed Confirm, the stick kept the new mode without it; the Cube offers only Adaptive and Always
  HDR. HDR is Fire TV only: hide the button elsewhere.

## 5. Other people's apps and services
- Icon packs made for other launchers (Projectivy, Nova) declare standard intent actions and an `appfilter.xml`.
  Read it; when an app version is missing from it, look for a picture named like the app ("Sony LIV" finds sonyliv);
  the pack's `drawable.xml` lists every picture for choosing one by hand.
- Never ship someone else's APK without a licence that allows it (Projectivy Icon Pack has none). Download it from the
  maker's GitHub release and check the SHA-256 that GitHub lists as the asset's `digest`.
- Pick the APK for the CPU: 32-bit sticks need armeabi-v7a.
- No account services first: weather from Open-Meteo (send only the chosen place; refresh 30 min, show up to 3 h old).
- Accounts that fail: Reddit blocks unapproved apps; Google Photos' Ambient API needs an own Cloud project and app
  verification. Instead the phone sends photos with LocalSend; the TV app reads Download, Pictures and DCIM two
  folders deep and skips cache and thumbnail folders (Amazon keeps sale pictures in Pictures/SaleImageCache).
- Children: internet wallpaper searches are not reliably safe; draw kids' scenes inside the app.
- Apple's aerial videos: Apple's server uses Apple's own root certificate, which Android does not list; trust that root
  for that host only. HEVC is about 40% smaller; older Fire TVs only decode H.264. Resume downloads, cap disk use,
  play only while Home shows so apps get the video decoder back.
- New TVs: hide the vendor's helper apps by default; an app the user unhides stays visible.

## 6. Testing and debugging
- Wireless adb: the user turns on ADB debugging and accepts "Always allow"; then `adb connect <ip>:5555`. With several
  TVs pass `-s <serial>`; let scripts take the device as environment variables (DEV, SERIAL).
- Fire TV screenshots and screen recordings cannot capture the video layer (it comes out black): film video features
  with a phone.
- Emulator for logic, layout and the update flow [E]; the Home trick, HDR walk and decoders only on real TVs.
- Record per TV: model, OS build, CPU type, app version, free storage and memory before and after.
- Still to test on each new TV: Wi-Fi off, sleep, reboot, Home during playback.

## 7. Cleaning up a TV (owner-run script)
- Switch system apps off (`pm disable-user`), never uninstall them; journal each change and provide `undo`.
- Never touch on Fire TV: Prime Video, Appstore, WebView, Amazon's launcher, Settings, keyboard, Bluetooth, setup,
  device control, sign-in. Keep Alexa when the voice remote is used.
- Remove user-installed apps only after asking, per TV; keep an APK copy of sideloaded apps; store apps need none.
- Free storage with `pm trim-caches`; never `pm clear` without the owner's yes. Seen: 1.5 to 2.2 GB free on the stick.
- Separate lists for Fire TV and Android TV (vendor tracking, such as Xiaomi analytics, off by default there).
