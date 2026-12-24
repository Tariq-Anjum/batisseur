---
name: batisseur
description: Route a typed software-build intent through the deterministic batisseur CLI.
---

# batisseur

Use an existing batisseur executable or this repository's Cargo command.
Do not install tools, change permissions, or start services through this skill.

1. Read `schemas/build-intent.schema.json` only when preparing an intent.
   `task_type` must be a tt-1.1.0 ID; inspect `contracts/tt-1.toml` if needed.
   Never derive task_type from a framework, platform, family, or work_kind.
2. Put candidate typed values in an intent JSON file. Leave unknown values
   null/unknown or absent; never fabricate missing information.
3. Run `batisseur route intent.json --json` (or
   `cargo run -q -- route intent.json --json` from the checkout; from any other
   directory add `--offline --manifest-path <checkout>/Cargo.toml`, because Cargo
   reads `.cargo/config.toml` from the current directory). Fill every required
   field you can from the task; `examples/cli-linux.json` is a complete local CLI intent.
4. If route_status is needs_information, ask for the listed missing_fields.
   Remediation keys such as supported_pack require a registry review;
   do not insert them as intent properties.
5. For a selected route, check risk_gate separately. A score or family label
   never grants authority. This CLI returns an advisory plan, not execution.
6. Load only the selected pack with `batisseur packs show <id>`.
   Consult `docs/SPEC.md` for the workflow and verifier contract, and
   `docs/APP-VERIFIERS.md` for concrete ship-grade mobile/desktop app checks
   (`idle-frame-budget`, `jank-budget`, `memory-budget`, `minimal-permissions`).
   For `android-phone` also read `docs/ANDROID-BUILD-CHECKLIST.md` (plus `docs/ANDROID-SENSITIVE-DATA.md` for private
   data or encrypted backup, `docs/ANDROID-WIDGET.md` for widgets, `docs/ANDROID-VOICE-AND-AI.md` for voice notes or AI that edits user data); for `android-tv` read `docs/ANDROID-TV-APP.md`; for every Android pack read
   `docs/ANDROID-CLI-AND-SKILLS.md` (owner rule: build, install and test with the `android` CLI and load the matching
   official Android skill from `../android-skills/skills/`); for every Android pack
   (phone, tablet, TV) and Linux app pack (desktop GUI, kiosk, CLI) read `docs/APP-SELF-UPDATE.md`: GitHub
   self-update is a permanent owner rule (`store-free-self-update` verifier) until the owner says otherwise;
   Linux services (daemon-linux) get the `update-notice` rule from the same guide instead; for multi-round agent fixes read
   `docs/AGENT-FIX-LOOP.md`; for RE-assisted feature
   research read `docs/ANDROID-RE-RESEARCH.md` (legal gate first). For a local MCP tool server or sandboxed
   code-execution tool read `docs/MCP-TOOL-SERVER-CHECKLIST.md`. Before publishing any Linux program, installer or
   Android app read `docs/RELEASE-AND-INSTALL-LESSONS.md`; for an agent dashboard or terminal app read
   `docs/AGENT-COCKPIT-RESEARCH.md`.

Use `batisseur validate intent.json` for complete structural input checks.
For Rust build planning or a language/toolkit comparison, read
`docs/RUST-BUILD-OPTIONS-RESEARCH.md` after the selected pack. It is advisory
research: distinguish documented options from discovery candidates, verify the
chosen release and platform, and do not treat unlisted stacks as supported routes.
Use `batisseur bench --json` for frozen routing regression metrics.
Unknown task/contract versions are errors. Do not silently translate them.
Workflow sequences are data; do not append extra lifecycle steps to the route.
