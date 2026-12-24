# Voice notes and AI edits on Android (batisseur reference)

From QUASAR rounds 2 and 3 (2026-12-20). Use with `ANDROID-BUILD-CHECKLIST.md`. Format: **Rule** — why — check.
Evidence: core tests and emulator unless a line says otherwise. Voice and AI edits have not been tried in daily use on a
phone, and the merged code has had no independent review yet.

## 1. Recording must survive the window
- **Start recording as soon as the pop-up opens; save first, transcribe later.** — The audio is the only copy.
- **Run the recording in an app-level scope, not the activity's.** Stop and save in `onStop`; do not delete unless the
  user pressed Cancel. — A call, screen off or theme change would have lost the recording. — Check: home, tap outside,
  screen off, theme change and an incoming call each leave a playable note.
- **Write the WAV header and sync the file in `finally`,** and keep a partly recorded file if reading fails midway.
- **If saving the note fails, keep the file and offer "Try saving again".**
- **Transcribe in a foreground service** (`mediaProcessing` on API 35+, else `dataSync`), one request at a time. Handle a
  refused start and `onTimeout` with "Audio saved. Open the note to write it down."
- **Never overwrite the user's edits.** Replace only text still equal to the old transcript, rename only an automatic
  title, and keep the original transcript so it can be shown.

## 2. Choosing a speech model
- **Measure on the speaker's accent; a bigger model is not automatically better.** — With a short list of known names as a
  hint, one 21 s Indian-English sample gave 2 errors (tiny), 0 (small-q5_1) and 10 (large-v3-turbo-q5_0, which skipped the
  first sentence). Without the hint it gave 5, 4 and 3. One run each on a desktop, so treat this as a reason to test.
- **Use hint words (names, folders, tags) per model** and switch them off for a model that drops text with them.
- **Verify the download, open the model, then make it active;** keep the old one until the new one has transcribed once.
- **Audio and transcript stay on the phone by default.** Sending them to an AI needs the owner's explicit choice.

## 3. Letting an AI change the user's data
- **The AI proposes; the app validates; the user ticks and applies.** Accept one strict JSON object with a short list of
  known actions and exact keys. Reject unknown actions, extra keys and ids that were not in the request.
- **Note text is untrusted data.** Say so in the prompt, but rely on the validator. — Test with a note that contains commands.
- **Give the AI no tools:** no shell, files, web or MCP. Check it per CLI. — One CLI ran an injected command until a deny
  list was added.
- **Skip anything that changed since it was sent,** count the skips and show them. Offer undo, and undo only notes that
  nobody has edited since. A fresh edit time lets the undo sync.
- **"Delete" means bin.** Merging creates a new note and keeps its sources.
- **Never edit from part of a note.** Split work into batches by bytes; mark shortened notes as excerpts and refuse body
  edits and merges for them. Refuse body edits of types whose text is generated from other data.
- **Tolerate a Markdown code fence and a plain-text answer.** Treat plain text as an answer with no changes.

## 4. Using signed-in command-line tools through Termux (personal builds only)
- Needs Termux, its `RUN_COMMAND` permission and `allow-external-apps`. Check each provider's current terms first.
- **"Could not check" is not "signed out".** Show Try again when the status check fails. — A sleeping Termux made the app
  offer Sign in for four tools that were already signed in. The same applies to an offline cloud drive.
- **Phone battery limits can stop Termux from waking.** — Check: force-stop it, then open the app's connection page.
- **Keep prompts under about 100 KB** when a CLI takes the prompt as one argument (Linux limits one argument to 128 KB).
- **Report "too long" before "connection failed"** when the app itself closed the pipe at its size limit.
