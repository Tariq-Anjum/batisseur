# App Verifier Reference (Ship-Grade Checklist)

When `batisseur route` emits `required_verifiers` for mobile or desktop GUI packs (`android-phone`, `ios-phone`, `ipados-tablet`, `macos-desktop`, `linux-desktop-gui`), treat each verifier as a concrete engineering gate—not a prose label.

| Verifier | Design & Engineering Rule | How to Verify on Real Hardware |
|---|---|---|
| `idle-frame-budget` | **0 FPS when idle.** Never run infinite CSS keyframes, timers, or compositor loops on static reading screens (burns battery on 90/120 Hz LTPO panels). Keep ambient glass/glow gradients static or transition-only. | Android: leave app open 10 s untouched, run `adb shell dumpsys gfxinfo <pkg>` — `Total frames rendered` must not climb while idle. Apple: Instruments Core Animation FPS = 0 when idle. |
| `jank-budget` | Hold **≤ 1% janky frames** and GPU p95 within display budget (≤ 8.3 ms @ 120 Hz, ≤ 11.1 ms @ 90 Hz, ≤ 16.7 ms @ 60 Hz). Virtualize long lists; cap simultaneous blurred surfaces (≤ 3 chrome layers, never per-row `backdrop-filter`); auto-degrade blur in power-save / reduced-transparency. | Android: `adb shell dumpsys gfxinfo <pkg>` after scrolling a 10k-row list. Apple: Instruments Hitch Time Ratio < 5 ms/s. |
| `memory-budget` | Keep PSS lean (target ≤ 150 MB for WebView+Rust shells, ≤ 80 MB native), release temporary media caches on error, avoid loading full datasets into UI state (use keyset paging, never `OFFSET`). | Android: `adb shell dumpsys meminfo <pkg>` (`TOTAL PSS`, `Native Heap`, `Graphics`). Apple: Xcode Memory Gauge / Instruments Allocations. |
| `minimal-permissions` | Request only permissions strictly needed for core function. Offline apps must ship with **no `INTERNET` permission**, no cloud auto-backup (`android:allowBackup="false"`), no unrequested `READ_CONTACTS`/location, and self-hosted fonts/assets (no CDN leaks). | Android: `adb shell dumpsys package <pkg>` — inspect `requested permissions` and `pkgFlags` (no `INTERNET`, no `ALLOW_BACKUP`). Apple: Privacy Manifest + zero `URLSession` calls. |
| `edge-to-edge-insets` / `safe-area-insets` | Content and floating docks respect status bar, camera cutout, and gesture/home indicator without clipping or text bleed-through. | Test on real phone in portrait + keyboard open + gesture nav. |
| `predictive-back` | Register back-stack handlers only when an overlay/detail view is open; unregister at root so system back-to-home works (mandatory Android 16+ / targetSdk ≥ 36). | Swipe back from modal → detail → root → home. |
| `touch-targets` & `one-handed-reach` | Primary actions ≥ 44×44 pt (iOS) / 48×48 dp (Android); frequent navigation in bottom thumb zone. | Inspect tap bounds and thumb-reach layout on phone. |
| `reduced-transparency` & `dynamic-type` | Respect OS Reduce Transparency, Low Power Mode, and text scaling without clipping or overlapping lines. | Toggle OS accessibility / text scale / battery saver and verify fallback to crisp solid surfaces. |
| `split-view-multitasking` / `window-resize` / `keyboard-shortcuts` | Adaptive `NavigationSplitView` / multi-pane layout on tablet & desktop; full keyboard navigation (`⌘K`, `⌘1–4`, Esc) without pointer lock-in. | Resize window across compact/regular widths and drive core flows keyboard-only. |
| `synchronized-release` (permanent policy) | **All platform targets of an app must be updated and released together** (e.g., Android + Linux + Apple binaries, GitHub Release tag, `SHA256SUMS`, store docs, and local installs stay on the exact same version). Never bump or ship one platform while leaving another on an older version. | Verify `gh release view <tag>` contains every target artifact + `SHA256SUMS`, and all version strings in repo match. |

### Quick Android Device Audit One-Liner (No PII Dumped)
```sh
adb shell dumpsys package <pkg> | grep -E "versionName|targetSdk|INTERNET|ALLOW_BACKUP"
adb shell dumpsys meminfo <pkg> | grep -E "TOTAL PSS|Native Heap|Graphics"
adb shell dumpsys gfxinfo <pkg> | grep -E "Total frames|Janky frames|percentile"
adb shell dumpsys dropbox | grep -i <pkg> | tail -n 5
```
