<div align="center">

<img src="docs/assets/banner.svg" alt="batisseur banner" width="720">

# batisseur

**A small command-line helper that looks at what software you want to build and suggests the best starting setup for it.**

![Status](https://img.shields.io/badge/status-experimental-orange?style=for-the-badge)
![Version](https://img.shields.io/badge/version-0.4.0-blue?style=for-the-badge)
![Rust](https://img.shields.io/badge/Rust-CLI-000000?style=for-the-badge&logo=rust&logoColor=white)
![Platform](https://img.shields.io/badge/Linux-64--bit-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

## 🧱 What is this?

Say you want to build an app: a phone app, a TV app, a Linux tool or a browser add-on. You describe your idea in a short, structured file. batisseur reads it and recommends which "pack" (a ready-made set of tools and checks for one kind of app) fits best.

It always shows why it chose that pack. If your description is missing something, or two choices look equally good, it says so instead of guessing. It also tells you if the plan needs permissions you have not given.

```mermaid
flowchart LR
    A["Your idea file"] --> B["validate: is it complete?"]
    B --> C["route: score the packs"]
    C --> D["Best pack and why"]
    C --> E["Need more information"]
    C --> F["Permission gaps"]
```

> [!NOTE]
> It only gives advice. It does not build anything, run any plan or save any state.

## 👥 Who is it for?

- People planning a new app who want a second opinion on the starting setup.
- Developers and AI assistants that need a clear, repeatable way to pick a platform.

## ✨ What can it do?

| | Feature |
|---|---|
| 📦 | List the 12 built-in packs (Android phone, Android tablet, Android TV, iPhone, iPad, Linux desktop app, Linux command line tool, Linux background service, Linux touch kiosk, macOS app, browser extension, web app). |
| ✅ | Check that your description file is complete. |
| 🎯 | Recommend a pack and explain the score. |
| ❓ | Say "I need more information" when your description is unclear. |
| 🔐 | Report permission gaps separately from the recommendation. |

## 🚀 How to start

1. Install the ready-made program for Linux (64-bit). Download `install.sh` from this repository, then run:

   ```sh
   sh install.sh
   batisseur --version
   ```

   It installs into `~/.local/bin` and needs no admin rights. You can also download the program and its checksum file from the Releases page of this repository.

2. See the available packs:

   ```sh
   batisseur packs list
   batisseur packs show android-tv
   ```

3. Try an example description, from the `examples/` folder:

   ```sh
   batisseur validate examples/android-tv.json
   batisseur route examples/android-tv.json --json
   ```

## 📍 Current status

> [!WARNING]
> Experimental. Program version 0.4.0 (the `Cargo.toml` package version). Docs version 0.4.3 (0.4.1 to 0.4.3 changed docs only). It works and is tested, but expect changes. Its suggestions are careful starting points, not proof that an app is built or verified.

## 🧭 Need more detail?

- [`docs/SPEC.md`](docs/SPEC.md): how the routing works.
- [`docs/APP-VERIFIERS.md`](docs/APP-VERIFIERS.md): quality checks for finished apps.
- [`docs/ANDROID-BUILD-CHECKLIST.md`](docs/ANDROID-BUILD-CHECKLIST.md): Android build steps and checks.
- [`docs/ANDROID-SENSITIVE-DATA.md`](docs/ANDROID-SENSITIVE-DATA.md), [`docs/ANDROID-WIDGET.md`](docs/ANDROID-WIDGET.md), [`docs/ANDROID-VOICE-AND-AI.md`](docs/ANDROID-VOICE-AND-AI.md), [`docs/ANDROID-RE-RESEARCH.md`](docs/ANDROID-RE-RESEARCH.md): Android topics.
- [`docs/ANDROID-TV-APP.md`](docs/ANDROID-TV-APP.md): TV apps for Fire TV and Android TV (from LiQuiD).
- [`docs/APP-SELF-UPDATE.md`](docs/APP-SELF-UPDATE.md): updating an app without an app store.
- [`docs/AGENT-FIX-LOOP.md`](docs/AGENT-FIX-LOOP.md): how several AI models can work together.
- [`docs/MCP-TOOL-SERVER-CHECKLIST.md`](docs/MCP-TOOL-SERVER-CHECKLIST.md): safe design of local tool servers.
- [`docs/ANDROID-CLI-AND-SKILLS.md`](docs/ANDROID-CLI-AND-SKILLS.md): build and test Android apps with Google's `android` tool and official skills.
- [`docs/RELEASE-AND-INSTALL-LESSONS.md`](docs/RELEASE-AND-INSTALL-LESSONS.md): what broke when shipping a real app, and the rule that prevents it.
- [`docs/AGENT-COCKPIT-RESEARCH.md`](docs/AGENT-COCKPIT-RESEARCH.md): what a phone and desktop control room for AI agents needs.
- [`docs/RUST-BUILD-OPTIONS-RESEARCH.md`](docs/RUST-BUILD-OPTIONS-RESEARCH.md): Rust build options by software type, tradeoffs, learning path and adoption evidence from awesome-rust and upstream docs.
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each version.

## 💬 Questions, ideas or problems?

[Open an issue](https://github.com/Tariq-Anjum/batisseur/issues) to report a problem or ask for a feature. batisseur is made and looked after by one person, so only the owner changes the code; pull requests are switched off, and good ideas from issues are added with credit.

## 📄 License

See the [`LICENSE`](LICENSE) file.

## 🛠️ For developers

<details>
<summary>Build, test and folder layout</summary>

- Written in Rust. Build and test (dependencies must already be in your Cargo cache; the repo is set to work offline):

  ```sh
  cargo build --locked --offline
  cargo fmt --check
  cargo clippy --all-targets -- -D warnings
  cargo test
  cargo run -q -- bench
  ```

- `route` returns `needs_information` for incomplete input or close scores. Check `risk_gate.status` separately: a chosen route may still need permissions. `validate` checks completeness only, not feasibility.
- The task types come from the pinned tisserand taxonomy (tt-1.1.0). Platform and interaction fields narrow the choice within a type and never replace it.
- Folders: `src/` (routing library and CLI), `contracts/` (taxonomy and maps), `schemas/` (JSON Schema 2020-12), `packs/`, `examples/`, `bench/` (16-case benchmark), `tests/`, `skill/batisseur/` (optional skill, not installed by this project).

</details>
