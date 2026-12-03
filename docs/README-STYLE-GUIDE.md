# README style guide (beginner-friendly and good-looking)

Learned while rewriting the READMEs of all owner projects (2026-12-03). Use it for every new or refreshed README.

## Words
- Write for a beginner. Short sentences. Explain any term in a few words the first time.
- Order: one-line summary → What is this? → Who is it for? → What can it do? → How to start (numbered steps) → Current status → Need more detail? → For developers (folded) → License.
- Copy commands from real docs, never invent them. If unsure, leave it out.
- Never put host paths (`/mnt/...`, `/home/...`), the owner's name or email, tokens or private project names in a README. Some repos enforce this in CI (Falak: `scripts/check-public-names.sh`).

## Look (only features GitHub renders by itself, no external hosting needed)
| Element | How | Source |
|---|---|---|
| Centered header | `<div align="center">` with logo, title, one-liner, badges | GitHub HTML subset |
| Colorful badges | static `https://img.shields.io/badge/<label>-<message>-<color>?style=for-the-badge&logo=<name>` | shields.io, logos from simpleicons.org |
| Diagrams | ```mermaid blocks (flowchart LR, 4-8 boxes, quote labels: `A["Text"]`) | GitHub Mermaid support |
| Callouts | `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]` | GitHub alerts |
| Section icons | one emoji per heading (✨ 🚀 📦 🧭 🛠️ 📄) | — |
| Feature grid | 2-3 column table with an emoji per row | — |
| Long detail | `<details><summary>For developers</summary> … </details>` | GitHub HTML subset |
| Pictures | only images already in the repo (icons, screenshots), relative paths | — |

## Rules that avoid breakage
- Badges: use **static** badges for private repos (dynamic CI/version badges show "repo not found").
- Mermaid: quote every label; no parentheses or slashes outside quotes; keep it small.
- Leave blank lines around HTML blocks so Markdown inside still renders.
- Keep machine-matched blocks (e.g. tisserand's quick-start markers) byte-identical.
- GitHub shows the README of the **default branch** only. If work sits on another branch, put the README on the default branch too (links to branch-only files point at that branch) — never merge unapproved work just to show a README.
- Mark generated READMEs: edit the source, not the copy (tisserand: `repo/README.md` → `scripts/export_public.py` → `public/`).

## CI lessons from the same pass
- Hard-coded host paths in shipped code fail Falak's public-name check; derive paths from the file's own location with an env override, and allow-list only files that must hold an absolute path (desktop entries).
- `actions/checkout@v4` runs on the deprecated Node 20; use `@v5`.
