# MCP tool server checklist (local, sandboxed)

From the 2026-12-02 Code Mode bridge build (`/mnt/MD/AI-tools/mcp/codemode`, pi-codemode QuickJS sandbox for
Antigravity). Use it for any local stdio MCP server that exposes file, shell or model-written-code capabilities.

## Design gates
- **Smallest tool surface.** Expose read-only tools first; no external MCP servers until a static approved-tool list
  (server, tool, input schema, read-only) exists. Stdio servers cannot be listed without starting them.
- **Never re-export a write tool by accident.** Check what each upstream tool can do (e.g. a memory tool that commits
  by default) before bridging it.
- **Workspace-scoped binding** over global config (Antigravity: `<ws>/.agents/mcp_config.json`, `enabledTools`,
  unique server name). Prove it: tool present inside the workspace, absent outside.
- **Pin dependencies** with a lockfile and integrity hashes; install with `npm ci --ignore-scripts` in the tool's own
  folder so a host-app upgrade cannot break it. Prototype may borrow an installed copy behind one explicit env switch.

## Folder guard (all file tools share one)
- Open, then check `realpath(/proc/self/fd/N)`, then read that handle (no check-then-reopen race); open with
  `O_NONBLOCK` (FIFOs); read exactly the fstat size.
- Approved roots by realpath with `root + "/"` prefix; refuse `/` and `$HOME` as roots.
- Refuse hard links (`nlink > 1`), binaries, oversize files; deny names case-insensitively on asked and real path,
  including `*.env` and name parts like key/token/secret, not only names starting with `.env`.
- Globs: refuse `..` and absolute/brace-absolute patterns; re-check every hit (a literal `link/*` follows symlinks);
  prune with `exclude`; cap walked entries and report `truncated`.
- "Denied" and "not found" return the same message.
- Before connecting, scan the real root for secret-looking *content* (keys, tokens) the name rules miss.

## Run limits for model-written code
- Caps: code size, tool calls (exceeding aborts the whole run via AbortController; a thrown error can be caught),
  bytes read, output chars, return size, time, VM memory; drop binary output items.
- One run at a time via a promise chain; literal search only (regex can freeze the main thread).

## Protocol and tests
- stdout carries JSON-RPC only; non-object lines get a parse error without breaking later replies; on stdin close
  answer everything already received.
- Test through the real stdio server with a fixture holding secrets, case variants, symlinks out, a hard link and a
  FIFO; assert thread count returns to baseline after a timeout; record start time, first/warm run and RSS.
- Independent review by a different model; if a provider's safety filter blocks a security review, use another model.
