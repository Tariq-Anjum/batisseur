# Android CLI and Android skills (batisseur reference for every Android pack)

Owner rule (2026-12-16): use Google's `android` CLI and the official Android skills whenever building for Android.
Sources: https://developer.android.com/tools/agents/android-cli, https://developer.android.com/tools/agents/android-skills,
https://developer.android.com/tools/agents/android-skills/browse (read 2026-12-16; CLI 1.1.17205650).

## Where things are
- CLI: `/usr/local/bin/android` (installed by the owner). `android info` shows the SDK it uses (here ~/Android/Sdk;
  the workspace SDK is ../android-sdk, pass `--sdk=` when a build needs that one).
- Skills (vendor-managed, Google LLC): one shared copy of all 44 in `../android-skills/skills/<id>/SKILL.md`.
  Installed with `android skills add --all --project=../android-skills`;
  update with `android skills update --all --project=../android-skills`. Never edit them in place
  (an update overwrites them); copy and rename to customise.
- Harness bindings: only `android-cli` is linked into each harness skill folder (~/.claude/skills, ~/.codex/skills,
  ~/.pi/agent/skills, ~/.agents/skills, ~/.config/opencode/skills); agy reads AGENTS_GLOBAL.md. The other 43 load on
  trigger from the table below (owner rule "never preload": 44 descriptions in every session would cost ~6k tokens).

## Which skill for which job (load the SKILL.md by path when the job comes up)
| Job | Skill |
|---|---|
| Any build, install, run, screenshot, UI tree, tap/type, APK analysis, docs lookup | `android-cli` |
| Insets, system bars, keyboard (edge-to-edge-insets verifier) | `edge-to-edge` |
| Phones, tablets, foldables, window sizes, keyboard and mouse | `adaptive` |
| Back gesture, predictive back (predictive-back verifier) | `navigation-event`, `navigation-3` |
| Manifest, permissions, exported components (minimal-permissions verifier) | `android-permissions-security`, `android-intent-security` |
| Jank, frame time, memory, startup (idle-frame, jank, memory verifiers) | `android-profiler`, `jetpack-compose-performance` |
| ANRs, main-thread work | `anr-audit-and-fix` |
| Release size, shrinking | `r8-analyzer` |
| Tests | `testing-setup` |
| Let AI agents and voice call into the app | `appfunctions` |
| Home-screen widgets | `glance-canonical-layouts`, `glance-appwidget-updates-and-memory` (with `docs/ANDROID-WIDGET.md`) |
| TV | `leanback-to-compose-tv-migration` (with `docs/ANDROID-TV-APP.md`) |
| Gradle upgrades, XML to Compose | `agp-9-upgrade`, `migrate-xml-views-to-jetpack-compose` |
| Play Store policy or billing | `play-policy-insights`, `play-billing-library-version-upgrade` |
| On-device AI | `ml-kit-genai-decision` first, then the `ml-kit-genai-*` / `litert-*` it points to |
| Anything else | `android skills find <word>`, then load from the shared folder |

Most skills assume Kotlin, Compose and Gradle. For the SDK-only Java apps (LiQuiD, Mindbook) use them for the rules and
checks, not as a reason to rewrite in Compose; that is an owner decision.

## CLI in place of raw adb (seen working on vivo V2309, Android 16, 2026-12-16)
- Several devices attached: always `--device=<serial>` (`adb devices` lists them; wireless debugging often shows the same
  phone twice, once by IP and once by mDNS name).
- Install: `android install --device=<serial> --apks=dist/App.apk` (incremental; data kept).
- UI tree: `android layout --device=<serial> --flat` (JSON with text, content-desc, bounds and center). It worked when
  `uiautomator dump` failed on an animated screen. First use installs a small layout helper app on the device.
- Tap or type by selector: `android input tap|text|key|swipe|scroll --device=<serial> <target>`.
- Screenshot: `android screen capture --device=<serial> --output=shot.png`; `--annotate` numbers the elements and
  `android screen resolve` turns `#N` into coordinates.
- APK facts (size, permissions, versions): `android analyze dist/App.apk`. Docs: `android docs <words>`.
- Usage data: the CLI reports command names to Google (not values or paths). Add `--no-metrics` to a command to turn it off.
