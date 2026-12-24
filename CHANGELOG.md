# Changelog

## Unreleased

- Rust build research (2026-12-23): add `docs/RUST-BUILD-OPTIONS-RESEARCH.md`, from awesome-rust and upstream
  documentation, with build options, adoption evidence, platform and licensing tradeoffs, validation needs and a
  learning path. README and the Batisseur skill link to it. Research only; routing, packs and dependencies unchanged.

- Lessons from QUASAR rounds 2 and 3 (2026-12-20): new `docs/ANDROID-VOICE-AND-AI.md` (recordings that survive
  interruptions, speech model choice, AI edits with review and undo, Termux tools). `docs/ANDROID-WIDGET.md` replaces
  "no bitmaps" with the Android 17 memory cap and adds lens glass from a picked picture, frosted tint and size-aware
  content. The checklist adds frosted inner pages and the vivo window-blur finding. Docs only; packs unchanged.

- Lessons from shipping Mindbook 0.3-0.4 (2026-12-16): new `docs/RELEASE-AND-INSTALL-LESSONS.md` (static musl,
  curl-pipe installers, no-systemd hosts, service PATH, tool probes, second-machine test in podman, owner-run publish
  with privacy and secret scans, Android crash and theme rules, polling alerts, safe README screenshots) and
  `docs/AGENT-COCKPIT-RESEARCH.md` (Orca vs Herdr measured, features worth copying, Herdr API notes). SKILL.md and
  README point to both.

- Owner rule (2026-12-16): every Android build uses Google's `android` CLI and the official Android skills. New
  `docs/ANDROID-CLI-AND-SKILLS.md` (shared copy of all 44 skills in ../android-skills, job-to-skill table,
  CLI commands in place of raw adb, seen working on a device); SKILL.md points every Android pack at it; android-phone,
  android-tablet and android-tv list the CLI and skills pages in official_references.

- Owner rule (2026-12-15): Linux services never replace themselves; new `update-notice` verifier on daemon-linux
  0.1.1 (daily check, notice in log and status, owner-run `update` command with health check and rollback). BuildBench
  v0 expectations for daemon-linux and security-audit updated. Guide section in `docs/APP-SELF-UPDATE.md`.

- Owner rule extended (2026-12-15): every Linux app updates itself from its GitHub releases too. `store-free-self-update`
  added to linux-desktop-gui 0.1.2, linux-kiosk-touch 0.1.1 and cli-linux 0.1.1 (daemon-linux left out: a service
  replacing itself is an owner-run change); BuildBench v0 expectations updated. `docs/APP-SELF-UPDATE.md` gains a
  Linux section from Snipt 1.5.0.

- Owner rule (2026-12-15, permanent until the owner says otherwise): every Android app updates itself from its GitHub
  releases. New verifier `store-free-self-update` on android-phone 0.2.1, android-tablet 0.1.1 and android-tv 0.1.1;
  BuildBench v0 expectations for android-tv and android-tablet updated to match. `docs/APP-SELF-UPDATE.md` gains the
  Snipt phone lessons (download on Install, unknown-apps grant, USER_ACTION_REQUIRED, notice instead of reopen, Play
  builds drop it); `minimal-permissions` and the Android checklist allow INTERNET only for the updater.

- Fix (from a Codex Sol 6.1 review, 2026-12-11): a non-UTF-8 argument made the CLI panic (exit 101); it is now an
  error (exit 2). `--help` showed v0.2.0; it now shows the Cargo version. `ipados-tablet` pack 0.1.1 accepts
  `keyboard_first` (keyboard was listed as an input but no profile allowed it). Tests added for all three.
  BuildBench v0 still 16/16; tt-1.1.0 pins unchanged.
- Docs: Android checklist restores the noted stay-awake value instead of 0; self-update guide states LiQuiD's retry
  exactly and keeps an update found while the user was away.

## Unreleased (docs)

- Add `docs/ANDROID-TV-APP.md` (Fire TV and Android TV home-screen apps: build shape, remote, becoming Home on
  each platform, driving Settings, other makers' apps and services, TV testing, owner-run clean-up) and
  `docs/APP-SELF-UPDATE.md` (GitHub-release updates with checksum and versionCode checks), from LiQuiD 1.0 to 1.7.
  Linked from README and `skill/batisseur/SKILL.md`. Packs, BuildBench v0 and tt-1.1.0 pins unchanged.
- Add missing general lessons from the Snipt 1.2.0 results and pending issues: adb permission/listener grants for tests,
  notification-action ids, release signing and upgrade test, realistic-size migration test, real-shape parser tuning,
  UI/UX checks (new build checklist §8a), PIN back-off migration, aggregates under lock, private test data, widget snapshot
  field loss and fail-closed lookup (both labelled unverified on device), and two fix-loop failure modes.
- README now labels 0.4.0 as the program version (`Cargo.toml`) and 0.4.3 as the docs version (0.4.1 to 0.4.3 docs only).
  `Cargo.toml` was not changed.

## 0.4.3 (docs)

- Add `docs/ANDROID-SENSITIVE-DATA.md` (at-rest encryption, unlock attempts and single native abort, held-secret
  expiry, identity-based encrypted backup/restore, delete reservations, default-SMS-role limits, leakage, simplify rule),
  `docs/ANDROID-WIDGET.md` (RemoteViews data path, launch token, IPC field tracing, vault gating, timed rows, layout,
  one-shot animation) and `docs/AGENT-FIX-LOOP.md` (design/implement/review roles, task and chain templates, round caps,
  failure modes, convergence data), from the Snipt 2026-12-01/02 vault, widget and companion rounds.
- `docs/ANDROID-BUILD-CHECKLIST.md`: Tauri build environment, serialized cargo builds, APK path, gradlew mode,
  duplicate wireless adb transport; links to the new docs. Linked from `skill/batisseur/SKILL.md`.
- Frozen BuildBench v0 and tt-1.1.0 pins/provenance unchanged.

## 0.4.2 (docs)

- Add `docs/MCP-TOOL-SERVER-CHECKLIST.md` (tool surface, workspace binding, pinned deps, folder guard, run limits,
  protocol and test gates) from the 2026-12-02 Code Mode bridge build; linked from `skill/batisseur/SKILL.md`.
- Frozen BuildBench v0 and tt-1.1.0 pins/provenance unchanged.

## 0.4.1 (docs)

- Add `docs/ANDROID-BUILD-CHECKLIST.md` (device prep incl. stay-awake, permissions, default-SMS role,
  notification listener, RemoteInput, biometric, widgets, ship gates) and `docs/ANDROID-RE-RESEARCH.md`
  (legal gate, untrusted-data rules, aapt2 → apktool --no-src → jadx → kuna → ghidra tool ladder),
  from the Snipt 2026-11-30 research of rea, Apktool, kuna, Ghidra and CLI-Anything.
- Frozen BuildBench v0 and tt-1.1.0 pins/provenance unchanged.

## 0.4.0

- Add `ios-phone` and `ipados-tablet` packs (SwiftUI Multiplatform + advisory `swiftui-rust-ffi`
  candidate) with complete example intents.
- Add the advisory `swiftui-rust-ffi` framework candidate to `macos-desktop` (pack version 0.1.1).
- Add ship-grade app verifiers (`idle-frame-budget`, `jank-budget`, `memory-budget`,
  `minimal-permissions`) to `android-phone` (0.2.0), `ios-phone`, and `ipados-tablet`, with
  `docs/APP-VERIFIERS.md` reference card linked from `skill/batisseur/SKILL.md`.
- Frozen BuildBench v0 and tt-1.1.0 pins/provenance unchanged.

## 0.3.0

- Add the `phone` target form factor and the `android-phone` pack (Compose adaptive UI, Tauri 2
  WebView alternative) with a complete example intent.
- Add the advisory `tauri-webview` framework candidate to `android-phone` and `linux-desktop-gui`
  (pack version 0.1.1).
- Frozen BuildBench v0 and tt-1.1.0 pins/provenance unchanged.

## 0.2.0

- Prebuilt static Linux x86_64 release binary with SHA-256 checksum, published by a tag-triggered
  release workflow; `install.sh` installs it to `~/.local/bin` after checksum verification.
- `--version` reads the crate version.
- Add the `linux-desktop-gui` pack (Rust + Slint, GTK 4 alternative) and a complete example intent;
  frozen BuildBench v0 unchanged.

## 0.1.0

- Experimental typed routing with a pinned tt-1.1.0 selection contract.
- Eight conservative platform packs, explained scoring and explicit abstention.
- Advisory workflow plans with separate permission gates.
- Input/output schemas, frozen 16-case BuildBench, and CLI regression tests.
