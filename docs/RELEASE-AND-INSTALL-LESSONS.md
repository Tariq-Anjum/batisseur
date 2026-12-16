# Release and install lessons

Hard-won rules from shipping Mindbook (Rust server + plain-Java Android app, 2026-12). Each one broke something
real once. Read before you publish a Linux program, an installer or an Android app.

## Linux program and installer

| Rule | Why (what broke) |
| --- | --- |
| Release a **static musl** build (`--target x86_64-unknown-linux-musl`) and check `file` says *static*. | A glibc build from a rolling distro needed GLIBC_2.39 and failed on Ubuntu. |
| A `curl \| bash` installer must not trust the current folder. Use local files only when `BASH_SOURCE[0]` is a real file. | Piped from curl, the script picked up a Cargo.toml in whatever folder the user stood in. |
| Detect systemd before using it: `command -v systemctl && systemctl --user show-environment`. Without it, install, explain how to start by hand, exit 0. Guard `--remove` too. | A fresh container (no systemd) died half-way with "systemctl: command not found". |
| Never test `--remove` with a fake `HOME`: `systemctl --user` ignores `HOME` and talks to the real user manager. | The test disabled the owner's real service. |
| Do not assume helper tools exist. Probe (`rg`, `age`, `rclone`, `herdr`) and fall back or say in plain words what to install. | Search needed ripgrep and failed with "No such file or directory" on a fresh machine. |
| A login service has a short PATH. Add known per-tool folders (`~/.local/bin`, `~/.cargo/bin`, `~/.pi/agent/bin`, `~/.opencode/bin`, `~/.bun/bin`) at start, before threads. | Agent CLIs installed in their own folders were invisible to the service. |
| Map "not found" errors to a sentence naming the missing tool and where to get it. | Users saw raw `os error 2`. |
| Test the one-liner on a **second machine**: `podman run --rm --network=host ubuntu:24.04`, a new non-root user, the published URL; then the new bundle mounted read-only. Use a different port from the host's own copy. | Found three bugs no local test showed. A shared port made a check hit the host's copy instead. |

## Publishing (owner rules)

- Publishing is owner-run: a script under the owner's docs with a `--yes` flag (the `!` prompt cannot answer `read`).
  Agents prepare it; the owner runs `! bash <script> --yes`.
- Before any public push: `git grep` for host paths, owner email, private IPs; then **betterleaks** on exactly the
  files git will publish. Commit with the GitHub noreply address.
- Release notes live in a file per version and feed both the GitHub release and the app's update dialog.
- Every public repo: pull requests **collaborators only**, issues on, README section "Questions, ideas or problems?"
  saying reports and requests go through Issues and only the owner changes the code.

## Android

| Rule | Why |
| --- | --- |
| Touch window bars only after the decor exists (`getWindow().getDecorView()` first). | `getInsetsController()` crashed in `onCreate` before `setContentView`. |
| Pick the dialog theme from the app's own light/dark choice (`Theme_DeviceDefault_Light_Dialog_Alert` or the dark one). | Dark dialogs over a light app. |
| Terminal views stay dark in every theme. | Agent TUIs draw dark backgrounds with 256-colour codes; on light they become unreadable. |
| If the test phone is screen-locked, do not try to bypass it: use the emulator with `adb reverse tcp:PORT tcp:PORT` and link to `127.0.0.1`. | The real phone was locked overnight. |
| Drive UI tests with `uiautomator dump` and tap by text or content-description, not fixed coordinates. | Layouts move between builds and screen sizes. |
| Notification replies: `RemoteInput` + a `BroadcastReceiver`, `goAsync()`, then replace the notification with the result. | Tested end to end: the typed answer reached the agent. |

## State changes from polling

When you sample a state every N seconds, a short job can go straight from *idle* to *done* between two looks.
Alert on "reached done" (any previous state that is not done), not only on "working → done".

## Screenshots for a public README

Never show real agent names, paths or notes. Run a demo copy with its own HOME/state, a canned stand-in for the
backend CLI on PATH (a 10-line shell script returning fixed JSON), and point the emulator and a headless browser at
it. In Marionette, wait inside the page (`ExecuteScript` returning a Promise) instead of sleeping in the driver.
