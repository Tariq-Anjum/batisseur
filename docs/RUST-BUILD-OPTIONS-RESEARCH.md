# Rust software build options

Research date: 2026-12-23. Starting point: Tariq's request to study
[awesome-rust](https://github.com/rust-unofficial/awesome-rust) and make Rust a
forward build choice. This is a researched option list for planning, not a new
router pack or a dependency manifest.

## Findings and direction

**Fact, local:** Batisseur is already Rust. Its `cli-linux` and `daemon-linux`
packs use Rust; `linux-desktop-gui` uses Rust + Slint with GTK and Tauri
alternatives. Android phone uses Compose with Tauri as an advisory alternative;
Apple packs offer a SwiftUI + Rust bridge. The kiosk pack currently uses Qt/QML,
and the web pack uses web standards. Read the actual pack before choosing.

**Vendor reports:** Google describes production Rust use in Android, including
system software and selected application components, in its
[2025-11-13 engineering report](https://blog.google/security/rust-in-android-move-fast-fix-things/).
AWS's [2018 Firecracker announcement](https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless/)
documents a Rust implementation used for Lambda and Fargate. The AWS source is
historical adoption evidence, not a current platform-support matrix. These are
concrete examples; they do not establish that every large developer has adopted
Rust, or that every kind of application benefits equally.

**Recommendation:** consider Rust first for new local tools, background services,
parsers, and reusable application logic. Keep a working implementation unless a
measured problem justifies replacing it. For graphical apps, choose the user
interface and native platform integration separately from the core language.
The current request establishes direction for this research; it does not change
every existing project's language or Batisseur's routing rules.

**Uncertainty:** none of the candidate stacks below was installed, built, or
benchmarked in this research. Upstream documentation establishes capabilities,
not our idle power, accessibility, build time, or device compatibility.

## What awesome-rust teaches us

The [README](https://raw.githubusercontent.com/rust-unofficial/awesome-rust/master/README.md)
organizes applications, development tools, libraries, and learning resources.
Use applications as examples of complete products, libraries as possible
components, and development tools as optional build support. They are different
types of evidence: a finished application is not automatically a reusable SDK.

The list is a discovery index, not a maintenance, security, licence, or quality
audit. Its CC0 dedication applies to the list, not to all linked projects. Check
the selected crate and its dependencies independently. Stars and inclusion in
the list are not acceptance criteria. This guide paraphrases selected findings;
it does not vendor the upstream catalogue or its code.

## Build options with upstream documentation checked

The capability descriptions below are **documented facts** from the linked
upstreams. The proposed uses and cautions are **recommendations**, not measured
rankings. Select only the pieces needed for the project.

| Build need | Rust option and evidence | When to consider it; what to check |
| --- | --- | --- |
| Small command-line tool | Standard library first; [clap](https://docs.rs/clap/latest/clap/) for argument parsing, generated help and subcommands. | Good first Rust project. Keep an already adequate parser; check exit codes, pipes, non-UTF-8 paths and command compatibility. |
| Interactive terminal tool | [Ratatui](https://ratatui.rs/) for terminal widgets and layout. | Agent consoles and status dashboards. Test terminal restoration after errors, resizing, keyboard control and idle CPU; redraw on events rather than an unnecessary busy loop. |
| Network service or local HTTP API | [Axum](https://docs.rs/axum/latest/axum/) uses Tokio, Hyper and Tower middleware. | Concurrent I/O with a clear HTTP contract. Bound queues and requests, handle shutdown and cancellation, and keep blocking work off the async executor. A simple synchronous tool does not need this stack. |
| Local persistent data | [rusqlite](https://docs.rs/rusqlite/latest/rusqlite/) wraps SQLite. | Small local databases without a separate server. Verify transactions, migration, crash recovery and whether SQLite is bundled or supplied by the host. |
| Async database application | [SQLx](https://docs.rs/sqlx/latest/sqlx/) supports database drivers, pooling, migrations and checked query macros. | Services that need asynchronous database access. Choose only the driver/runtime features required; if using checked macros, plan their build-time schema or offline metadata. |
| Desktop or embedded graphical interface | [Slint](https://slint.dev/) is already Batisseur's Linux GUI choice. Its [current licence terms](https://slint.dev/legal/license/) and [plan overview](https://slint.dev/license.html) require a deliberate distribution choice. | Evaluate for our existing Rust desktop direction. Check the exact release's terms, target support, renderer, fonts and accessibility. Do not assume it is an unrestricted MIT component. |
| Linux desktop integration | [gtk4-rs](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/) provides Rust bindings to GTK 4 and requires UI work on its main thread. | Consider where GTK integration is a requirement. Check native dependencies, target GTK version, licence obligations and recovery from callbacks that panic. |
| Desktop with an existing web interface | [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) document Linux WebKitGTK and platform toolchains; its [mobile plugin guide](https://v2.tauri.app/develop/plugins/develop-mobile/) documents Kotlin/Java and Swift integration. | Share a web UI where that saves real work. Count WebView processes and native dependencies in memory and distribution cost; it is not a dependency-free Rust-only binary. |
| Rust-authored desktop interface | [Iced](https://docs.rs/iced/latest/iced/) has an Elm-inspired state/message/update model. | Candidate when that model suits the app. Prototype text input, keyboard navigation, accessibility, graphics fallback and idle behaviour on the actual Linux session. |
| Tools, visual inspectors and custom controls | [egui](https://docs.rs/egui/latest/egui/) uses immediate-mode UI. | Candidate for highly interactive tools. Test repaint scheduling, long lists, text editing and accessibility; immediate-mode design alone proves neither high nor low idle cost. |
| Native phone or Apple UI with a shared Rust core | [UniFFI](https://mozilla.github.io/uniffi-rs/latest/) generates bindings for Kotlin, Swift and other languages. | Keep native UI and share business logic. Test ownership, errors, cancellation and callbacks across the boundary. UniFFI generates bindings; it does not package or ship the app for us. |

For an initial comparison, take **one existing pack choice and one alternative**.
Use the same real screen or workload and the same hardware. Do not build a
seven-toolkit demo unless the first comparison exposes a real missing capability.

## Wider option list to investigate when needed

These are **discovery candidates**, found in the fetched awesome-rust README.
Their linked project pages are starting points for a later release-specific
review, not projects individually tested or fully audited in this session.

| Need | Candidates | Question to settle before selection |
| --- | --- | --- |
| Serialization and HTTP clients | [Serde](https://github.com/serde-rs/serde), [serde_json](https://github.com/serde-rs/json), [reqwest](https://github.com/seanmonstar/reqwest) | What formats, compatibility rules and client features are actually needed? |
| Async I/O, CPU parallelism and diagnostics | [Tokio](https://github.com/tokio-rs/tokio), [Rayon](https://github.com/rayon-rs/rayon), [tracing](https://github.com/tokio-rs/tracing) | Is the bottleneck waiting for I/O or CPU work? What thread and log limits fit the machine? |
| Alternative web server, RPC or server-rendered pages | [Actix Web](https://github.com/actix/actix-web), [tonic](https://github.com/hyperium/tonic), [Askama](https://github.com/askama-rs/askama) | Do we need a different HTTP framework, gRPC, or HTML templates? Avoid adding all three by default. |
| Rust browser or shared UI | [Leptos](https://github.com/leptos-rs/leptos), [Dioxus](https://github.com/DioxusLabs/dioxus), [wasm-bindgen](https://github.com/wasm-bindgen/wasm-bindgen) | Do the selected release's rendering model, browser APIs, payload and platform coverage fit? Rust/Wasm alone does not supply a PWA's offline cache. |
| Existing C or Python application | [cbindgen](https://github.com/mozilla/cbindgen), [PyO3](https://github.com/PyO3/PyO3) | Can one measured hotspot or reusable library be moved while preserving behaviour and packaging? |
| Data processing | [Polars](https://github.com/pola-rs/polars), [Rayon](https://github.com/rayon-rs/rayon) | Does a real dataset justify the dependency, compile time and peak memory? |
| Machine learning | [Candle](https://github.com/huggingface/candle), [Burn](https://github.com/tracel-ai/burn) | Does the exact model, operator set, hardware backend and numerical output work? Reuse our existing inference tools unless there is a demonstrated gap. |
| Games and graphics | [Bevy](https://github.com/bevyengine/bevy), [wgpu](https://github.com/gfx-rs/wgpu) | Is a Rust engine or custom renderer necessary? Our existing Godot/ludique workflow remains the starting point for games. |
| Microcontrollers | [Embassy](https://github.com/embassy-rs/embassy), [probe-rs](https://github.com/probe-rs/probe-rs) | Is the exact board, chip, probe and peripheral supported? This needs hardware evidence and is outside the current packs. |
| Tests and build acceleration | [proptest](https://github.com/proptest-rs/proptest), [Criterion](https://github.com/bheisler/criterion.rs), [nextest](https://github.com/nextest-rs/nextest), [sccache](https://github.com/mozilla/sccache/) | Is there a property to test, a performance decision, or measured build/test delay? Existing Cargo tools come first. |

## How Batisseur should use this research

1. Route the actual typed build intent as usual. `task_type` describes the work;
   it is not `rust`, a framework name, or a new field invented for this guide.
2. Read the selected pack. For a Rust build or a language/toolkit comparison,
   consult this guide and shortlist the smallest suitable stack.
3. State the result as a recommendation with evidence and unresolved questions.
   An option absent from a pack is a research candidate, not a supported route.
   HTTP backends, embedded firmware and game engines need a separate pack review
   if deterministic routing support is wanted; do not invent pack IDs.
4. Run a small representative build and the pack's existing verifiers before
   recommending adoption. For Android, retain the official Android CLI/skills,
   permissions, lifecycle, widget and self-update checks in the linked guides.
   Rust does not replace those requirements or make a phone UI automatically native.
5. Record what was measured and why the choice beats the existing option for
   this project. A future pack change needs its own tests and BuildBench check.

## Build and distribution choices

**Documented facts:** Cargo separates development and release
[profiles](https://doc.rust-lang.org/cargo/reference/profiles.html).
Its [build command](https://doc.rust-lang.org/cargo/commands/cargo-build.html)
documents that `--locked` requires the existing dependency resolution,
`--offline` avoids network access, and `--frozen` combines both. Offline builds
still need the compiler, target and dependencies to be present locally.

**Recommendations for this workspace:**

- Use the existing Cargo project and lockfile. Choose and record a supported
  stable toolchain and minimum supported Rust version when starting a build;
  this date-stamped research is not a universal version pin. Check docs matching
  the selected release, rather than copying APIs from moving `latest` pages.
- Start with default development/release profiles. Measure release binaries;
  do not compare an unoptimized Rust build against an optimized alternative.
  Test LTO, stripping and size settings only for a measured need. The
  [Rust Performance Book](https://nnethercote.github.io/perf-book/build-configuration.html)
  explains their tradeoffs; it is not a benchmark of our applications.
- Keep builds within this machine's memory budget; serialize heavy builds if
  necessary. Avoid optional runtimes, large feature sets and compilation caches
  until their benefit is measured. An async runtime is useful for concurrent
  I/O, not an obligatory layer for every program.
- For Linux distribution compare a compatible glibc target with musl where the
  dependencies allow it. Rust does not guarantee a fully static application;
  GTK, WebKit, fonts and drivers can remain host dependencies. Follow
  [the release lessons](RELEASE-AND-INSTALL-LESSONS.md) and test a second machine.
- Measure idle CPU and wakeups, full-process memory, startup time, binary and
  package size, clean and incremental build time, and input/scroll latency where
  relevant. Record workload, hardware, build mode and process scope. Use
  [the app verifiers](APP-VERIFIERS.md) for app acceptance; avoid invented targets.
- Review maintenance, selected-version licences, dependencies and any `unsafe`
  or foreign-language boundary. Memory safety does not prove business logic,
  permissions, concurrency protocols or data recovery correct. Prefer established
  libraries and existing workspace checks; this research installs nothing.

## A short learning path

1. Read ownership, borrowing, error handling and testing in
   [The Rust Book](https://doc.rust-lang.org/book/). Use
   [Rustlings](https://rustlings.rust-lang.org/) for small exercises.
2. Build one bounded CLI feature using the standard library and the project's
   existing dependencies. Preserve its command and file-format behaviour.
3. Add persistence, concurrency or an interface only when the feature needs it.
   Learn the relevant boundary rather than an entire framework catalogue.
4. Run the existing project's format, lint, test and quality checks; then measure
   one real release workload. Record lessons here only after checking them.

## Source freshness and research limits

Retrieved on 2026-12-23: the complete raw awesome-rust README and relevant
sections of the upstream pages linked in the checked-options table, Cargo
build/profile documentation, the Performance Book build chapter, the learning
resource landing pages, and the Google/AWS reports. The README's named sections
were used for focused discovery, not a full audit of every entry.
The Slint landing page was read alongside its licence text; exact distribution
terms must be revisited for the chosen version and project.

The rendered GitHub page returned navigation without the list; the raw README
worked. The local reader could not read GitHub's commit API response, so no
immutable upstream revision is claimed. Links to `master` and `latest` move.
The attempted standalone `LICENSE` URL returned 404; CC0 was confirmed from the
README's licence section and the repository page instead. No popularity counts,
universal performance claims, or unverified maintenance rankings are used.

Executable regression checks on Batisseur do not certify these candidate stacks.
