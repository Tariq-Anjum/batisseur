# batisseur

**v0.4.0 (experimental; docs 0.4.3)** — a Rust CLI that routes typed software-build intents
to a small platform capability set. It explains scores, abstains on missing
information and ambiguous choices, and reports permission gaps.

The pinned [tisserand taxonomy](https://github.com/Tariq-Anjum/tisserand) is the
shared task-type contract (tt-1.1.0). Platform and interaction fields filter
within that type; they never choose a replacement type.

## Install

Prebuilt static binary for Linux x86_64 (checksum-verified, installs to `~/.local/bin`, no root):

```sh
curl -fsSL https://raw.githubusercontent.com/Tariq-Anjum/batisseur/main/install.sh | sh
batisseur --version
```

Or download the `.tar.gz` and `.sha256` from the GitHub Releases page and check them with `sha256sum -c`.

## Build from source

Build with a Rust toolchain and the dependencies in Cargo.lock available in
your Cargo cache. Repository configuration enforces offline dependency access.
For a fresh machine, deliberately provision the locked dependencies first;
this CLI does not install or download tools.

```sh
cargo build --locked --offline
cargo run -q -- packs list
cargo run -q -- packs show android-tv
cargo run -q -- validate examples/android-tv.json
cargo run -q -- route examples/android-tv.json --json
cargo run -q -- route examples/android-phone.json --json
cargo run -q -- route examples/ios-phone.json --json
cargo run -q -- route examples/ipados-tablet.json --json
cargo run -q -- bench --json
```

`route` emits `needs_information` for incomplete typed input or close scores.
Check `risk_gate.status` separately: a selected route may still require
permissions. The CLI executes no plan and writes no run state.
`validate` checks complete typed input, not feasibility or authority.

## Layout

| Path | Purpose |
| --- | --- |
| src/ | Deterministic routing library and CLI |
| contracts/ | Pinned taxonomy, provenance, family/interaction maps, workflows |
| schemas/ | JSON Schema 2020-12 input and output contracts |
| packs/ | Twelve platform/interaction packs (`android-phone`, `android-tablet`, `android-tv`, `browser-extension`, `cli-linux`, `daemon-linux`, `ios-phone`, `ipados-tablet`, `linux-desktop-gui`, `linux-kiosk-touch`, `macos-desktop`, `web-pwa`) |
| examples/ | Six complete example intent JSON files (`android-phone`, `android-tv`, `cli-linux`, `ios-phone`, `ipados-tablet`, `linux-desktop-gui`) |
| bench/ | Frozen 16-case BuildBench v0 suite and expected routes |
| tests/ | Routing, schema, benchmark and CLI subprocess checks |
| skill/batisseur/ | Thin optional skill (`SKILL.md`); not installed by this project |
| docs/ | Specification, verifier reference, checklists, and workflow docs (below) |
| CHANGELOG.md | Release and documentation history |

## Documentation

| Document | Covers |
| --- | --- |
| `docs/SPEC.md` | Routing cascade, pack contract, run-state layout, and scope boundaries |
| `docs/APP-VERIFIERS.md` | Ship-grade mobile/desktop verifiers (`idle-frame-budget`, `jank-budget`, `memory-budget`, `minimal-permissions`, synchronized-release policy) |
| `docs/ANDROID-BUILD-CHECKLIST.md` | Android phone device prep, permissions, default-SMS role, notification listener, RemoteInput, biometric, widgets, Tauri 2 + Rust build/install, and ship gates |
| `docs/ANDROID-SENSITIVE-DATA.md` | At-rest encryption, biometric/PIN unlock and single native abort, held-secret expiry, identity-based encrypted backup/restore, delete reservations, and leakage controls |
| `docs/ANDROID-WIDGET.md` | RemoteViews data path, per-install launch token, IPC field tracing, vault gating, time-limited rows, layout, and zero-idle animation |
| `docs/ANDROID-RE-RESEARCH.md` | Legal/ethics gate, untrusted-data rules, tool ladder, and clean-room RE-assisted feature research workflow |
| `docs/AGENT-FIX-LOOP.md` | Multi-model design/implement/review roles, task and shell-chain templates, round caps, failure modes, and convergence data |
| `docs/MCP-TOOL-SERVER-CHECKLIST.md` | Local sandboxed stdio MCP server design gates, folder guard, model-code run limits, and protocol tests |

## Checks

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo run -q -- bench
```

No network, database or daemon is required. Framework entries are conservative
candidates, and verifier lists are requirements; neither is proof of a built
or verified application. Unsupported resource limits require pack evidence.
