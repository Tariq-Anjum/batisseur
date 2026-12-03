# Agent fix loop (low-cost multi-model build and review)

How Snipt's vault, widget and companion rounds were run with one strong designer, a cheaper implementer, a
different-family reviewer, and a shell chain that commits, reviews, builds and installs without the orchestrator
waiting. Use it for any batisseur route whose fixes need several review rounds. Format: **Rule** — why — check.

## 1. Roles
- **Design once with the strongest model, from primary sources,** when a review area reopens. The design states:
  root cause from code (file:line), the rules or state model, invariants each with a test, what is accepted, and a
  size estimate. — Snipt vault r3–r8 patched finding by finding and kept reopening; the r9 design closed the class.
- **Implementer runs in its own terminal tab** (interactive harness, one tab per round, closed after). Any capable
  model works when the task is binding; Snipt used three implementer models across rounds.
- **Reviewer is a different model family, read-only sandbox,** same reviewer across rounds for comparable verdicts.
- **Orchestrator** writes task files, owns commits, builds and installs, and talks to the owner. Implementers and
  reviewers never commit, push or install.

## 2. Implementer task file (one per round)
Shape that converged (Snipt vault r16, r17; widget tap):
1. Who you are, repo, branch, HEAD commit, round number and approval; path to the coding-style skill.
2. "Design below is binding; keep the change small."
3. Numbered defects, each with **root cause**, **exact file:line**, the **design** (mechanism, order of steps), and the
   **required tests** (named scenarios).
4. Out of scope, with the orchestrator's classification ("intended, pending owner confirmation").
5. Gates as exact commands (type check, unit tests, `cargo test`, web build, `git diff --check`, APK build).
6. Rules: no commit/push; files not to touch.
7. Last line: "When completely finished, write your final summary (change + gate results + net lines) to
   `<absolute path>/<job>.final.md` — that file appearing signals you are done."
- For a bug with unknown cause, list candidate causes and say "find the ROOT CAUSE first; state the proven cause"
  (widget tap: fixed in one round).

## 3. Reviewer task file
- Point to the previous review and the task; ask for each finding **FIXED / PARTIAL / NOT FIXED with file:line**, new
  defects (confidentiality or data loss), test coverage, and one overall verdict (e.g. SECURE-ENOUGH / NOT_SECURE,
  READY / NOT_READY).
- List owner-approved exceptions explicitly so they are not re-reported; ask for device-only checks separately.

## 4. The chain script (per round)
```sh
# chain-<job>-post.sh  (generated per round; grep it for the round id before starting)
TAB=$(<terminal> tab create --label "<job> implementer"); <terminal> pane run "$TAB" "bash run-<job>.sh"
until [ -s jobs/<job>.final.md ]; do sleep 20; done; sleep 30      # final file = done; grace for late writes
git add -A -- <source dirs> ':!<generated files>' && git commit -q -m "<job>: <summary>"
review.sh rev-<job> <reviewer-model> high <repo> &                 # read-only review in parallel with the build
CARGO_BUILD_JOBS=6 flock <shared>/cargo.lock npx tauri android build --apk --target aarch64 > build.log 2>&1 && echo apk-ok
adb -s <serial> install -r <apk> | tail -1                         # expect "Success"
wait; echo chain-<job>-done
```
- `run-<job>.sh` writes a record (start, role, model, harness), runs the implementer, appends exit and end time.
- `review.sh` writes start/exit/elapsed and the verdict to `rev-<job>.final.md`.
- Launch the chain as a tracked background job; check it is alive, then act on its log when it ends.

## 5. Round caps and approvals
- **Three corrections per area, then the owner approves more** (Snipt: approvals in batches of one to three). The
  counter never resets. At the cap, report the remaining narrow issues and let the owner choose (fix, accept, or cut).
- **If a review still finds unresolved issues after a patch round, research and redesign before the next
  implementation** (owner rule adopted at Snipt vault r9).

## 6. Failure modes seen and the fix
| Seen | Fix |
|---|---|
| Generated chain for round N still called round N-1's run script (find/replace missed one) | grep every generated script for old round ids before launch |
| Editing a script while bash runs it (bash reads incrementally) | write `<file>.new`, then `mv`; or stop the run first |
| Implementer finished but `final.md` appeared late | the chain polls; add a short grace sleep after it appears |
| `adb: more than one device` (USB plus wireless transport of the same phone) | `-s <serial>` or `adb disconnect <mdns name>`; see build checklist |
| `adb: no devices` in a chain log while the build passed | check the install line for "Success"; reinstall after reconnecting |
| Long `sleep` inside an orchestrator tool call hit the tool timeout | keep in-call waits short (< ~25 s); poll from the chain instead |
| Read-only reviewer cannot run disk-backed tests or builds | implementer runs them and records results; reviewer marks them "inspected only" |
| Implementer quota ran out mid-program | the next model takes over the same task files; keep tasks self-contained so the swap needs no context |
| Second-family reviewer blocked by the harness's headless permissions | check the reviewer runs headless before the round; if blocked, record "second-family review not done" as an open item |

## 7. Data: what converged and why (Snipt, 2026-12-01/02)
| Round(s) | Implementer wall time | Outcome |
|---|---|---|
| vault r2–r6 (finding-by-finding patches) | 6–15 min each | listed items fixed, new edges each round |
| vault r7–r8 (more states/heuristics) | 10–37 min | new data-loss paths |
| vault r9 (redesign: one state per item, identity merge, seal-or-refuse) | 34 min | class closed; restore edges left |
| vault r10–r12 (binding designs, 3 defects each) | 15, 16, 92 min | listed defects fixed; new chooser races |
| vault r13–r14 (cut chooser and delete-and-retry, net −790 lines) | 10, 31 min | races gone; 1 blocker + 2 minor |
| vault r15 | ~6 h (cause not recorded) | 1 of 3 fully fixed |
| vault r16–r17 (atomic native mechanism, exact lines, named tests) | 14, 7 min | r17 SECURE-ENOUGH |
| widget tap (root-cause-first brief) | 8 min | fixed in one round |
| companion notice, fix 1 | 6.5, 6.5 min | 3 review items fixed; re-review found 1 layout regression (desktop-width overlap), fixed in fix 2 |
Reviews took 2–6 min each (read-only).

Lessons:
- **A tight task (root cause + exact file:line + mechanism + named tests) fixes its listed defects in one round.**
  It does not stop new defects in the same area; only fewer states or a smaller feature does (see
  `ANDROID-SENSITIVE-DATA.md` §8).
- **Small final rounds are cheap:** one or two defects with an atomic design took 7–15 minutes.
- **Open-ended UI asks need a full design first** (widget v2: research, layouts, states, invariants), then expect fixes
  for concurrency, not looks.
- **Device-only checks stay open until a phone run;** keep one list and carry it across rounds.
