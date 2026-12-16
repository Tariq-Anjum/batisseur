# Agent cockpit research: Orca, Herdr desktop, Mindbook

What a phone + desktop "control room" for AI coding agents needs, from trying Orca (stablyai/orca, Electron, MIT)
v1.4.308 with its Android app 0.0.78, Herdr desktop and Herdr CLI 0.9.5 side by side (2026-12-16).

## Measured cost

| Tool | Memory (RSS) | Notes |
| --- | --- | --- |
| Orca desktop | about 1.2 GB over 8+ processes | Electron; also installs hooks/plugins into several agent CLIs. |
| Herdr server | about 30 MB | Socket API; each CLI call about 2-3 ms. |
| Mindbook server | about 10 MB | Rust; polls Herdr every 2 s. |

Verdict: build on the terminal multiplexer's API and keep the cockpit small; do not adopt a heavy IDE to get a
mobile view.

## Features worth copying (all now in Mindbook 0.4)

1. Agents list across workspaces with a status dot (working, needs you, finished, ready) and context fill; "needs you" first.
2. Raw terminal view with colour, scrollback, and an accessory key row (Esc, Tab, Shift+Tab, arrows, Ctrl-C, PgUp/PgDn).
3. Quick replies (yes/no/continue/1/2/3) and a confirm-first button for commands an agent asks the owner to run.
4. Start an agent: workspace, folder, agent kind, first prompt.
5. Push alert when an agent needs you or finishes, with an inline reply.
6. Files and source-control view next to the terminal ("what changed").
7. QR pairing over a private network (Tailscale), no account.

## Added beyond Orca and Herdr

- Background task box: run an agent once headless (`claude -p`, `codex exec -s read-only`, `pi -p`, `opencode run`, `agy -p`), keep only the answer, deliver it to the Inbox.
- Job lifecycle: "Finish" saves the session as a note and closes the tab.
- Notebook organizer: to-dos gathered from notes, add-only memory, inbox.
- Rule review: watch policy folders, review settled changes read-only, report to the Inbox.

## Herdr API notes

- `herdr api snapshot` gives workspaces, tabs, panes (agent, agent_status, title, cwd, tokens) and layouts (cell rects).
- `pane read <id> --source recent --lines N --format ansi`, `pane send-keys`, `pane send-text`, `pane run`.
- `agent start <name> --kind <kind> --pane <id>`: names must be lowercase letters, digits, - or _ (1-32 chars).
- `agent prompt` refuses while the agent is blocked: fall back to `pane run`.
