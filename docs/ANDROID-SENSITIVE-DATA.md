# Android sensitive data (batisseur reference for apps that hold private content)

Use with `ANDROID-BUILD-CHECKLIST.md` when an app keeps private content on the phone (vault, locked notes,
messages, OTPs, finance) or offers encrypted backup. Format: **Rule** — why — check.
Evidence tags like (Snipt vault r15→r16) name the review round that found the defect and the round that closed it.

## 1. Encryption at rest
- **Encrypt before the database sees it, including every derived copy** (body, attachments, thumbnails, extracted OTPs,
  full-text index rows, copies in other tables such as portfolio or finance records). Use an AEAD (AES-256-GCM) with the
  record ids as associated data. — Copies outside the main table leaked plaintext (Snipt vault review 2). — Test that
  scans the DB **and** WAL files for known secret strings after checkpoint; scrub after a move (VACUUM / `secure_delete`,
  WAL truncate).
- **Write-while-locked with a sealed box, not a "pending" state.** New items seal to a stored public key (ephemeral
  X25519 + HKDF + AEAD); the private key is wrapped by the in-memory key. If no recipient key exists, the write fails
  and rolls back ("unlock first"). — A "seal later" plaintext state leaked on every path that changed key presence
  (Snipt vault r7→r9). — Invariant test: no row is both in the vault and unsealed after any committed write.
- **One representation per object; protection never depends on whether a key happens to exist.** — Two forms of the
  same object, each with its own backup and restore rule, kept reopening defects (Snipt vault r3–r8). — Design review:
  list each state and the single predicate that picks it.
- **Key only in memory, zeroized.** Native unlock (Keystore-wrapped key) hands the key to the core; the core holds it in
  zeroizing types and wipes it on lock or expiry. Build crypto deps with their `zeroize` features. — Process memory
  outlives the screen. — Compile-time or unit check that key/hasher types zeroize on drop.
- **Lock on background and on leaving the sensitive screen.** — Android pause is also fired by the system file picker,
  so a flow that needs the key after picking a file must authenticate after the pick, inside the flow
  (Snipt vault r10→r11). — Device: background, return, navigate away, open the picker; vault stays locked each time.

## 2. Biometric / PIN unlock
- **Give every unlock attempt an id; native code checks "attempt still active" and installs the key in one atomic
  step under a lock.** A cancelled attempt zeroizes the key, does not resume, stays locked. — `CancellationSignal` is
  best-effort: success can still arrive after cancel (Snipt vault r14→r15).
- **Abort is ONE native command on ONE thread: mark cancelled → fire cancel signals → lock.** Cleanup and Cancel call
  only that. — Separate "cancel" and "lock" commands ran on separate threads; lock finished first and a late auth
  reopened the vault (Snipt vault r15→r16). — Test: "abort, then auth success" → no install, no resume, locked.
- **Native session state is the only truth; UI never caches an "unlocked" flag.** Clear previews on the native lock
  event and re-read status before rendering protected content. — UI flags kept previews visible after expiry and
  during retries (Snipt vault r11→r13).
- **PIN back-off survives reboot and process death** (trust a boot count or a continuing process, not wall clock).
  When the stored format changes, migrate old stored waits; test the exact tolerance edge. Both were open after Snipt 1.2.0 (reported by review, not fixed).

## 3. Held secrets (passphrases, decrypted backups kept for a retry)
- **Hard expiry timer clears the buffers at the original deadline, with no exemptions.** — Checking only on resume left
  the passphrase in memory while idle (Snipt vault r11); a "busy deleting" exemption plus an Android call with no
  timeout kept it past the deadline (Snipt vault r12→r13). — Test the timer with a stalled operation.
- **A new attempt drops the old hold before anything else, including before a picker that may be cancelled.**
  (Snipt vault r14→r15). — Test: start, start again, cancel picker → nothing held.

## 4. Encrypted backup and restore
- **Merge by stable identity, never by similarity.** Same id + same content = same record; same id + different content
  = keep both under a deterministic derived id (hash over the **full** original id + content). — Content-similarity
  dedup silently dropped distinct records (Snipt vault r8); truncating the id before hashing made distinct records
  collide (Snipt vault r9→r10).
- **Match messages by message identity, not ciphertext;** reconcile child data (attachments, linked records) on every
  match. — A ciphertext match skipped newer linked records; a metadata match skipped missing attachments
  (Snipt vault r9→r11).
- **Refuse ambiguity instead of guessing.** If an incoming item matches several local copies, stop the whole restore
  before any write and say how many copies and which day. — Guessing stripped a protection link and exposed a record
  (Snipt vault r10→r11).
- **No previews of protected content on restore or recovery screens** (count and day only, no sender or body).
  — Every chooser variant leaked previews after lock (Snipt vault r11→r14).
- **Test matrix:** restore into a fresh install, the same store, and a store with its own locked vault; restore twice
  is a no-op; the unlocked record multiset equals the source.
- **Tell users the limits:** a backup needs the original Keystore key to open sealed records on a new phone; a vault
  reset invalidates backups sealed to the destroyed key.

## 5. Delete flows
- **Check the lock and reserve the ids before the provider (system store) delete; never re-check after the
  irreversible step.** — A lock that landed after Android deleted the rows made the app report failure and keep its
  copy (Snipt vault r15→r16). — Test: reserve unlocked, lock, finish → succeeds; reserve locked → refused before any
  provider call.
- **Reservations are exclusive.** An overlapping delete skips ids already reserved and reports them as retryable.
  — A shared reservation cleared by the first delete failed the second after the provider had deleted
  (Snipt vault r16→r17). — Test two overlapping deletes; provider list and app store must agree.
- **A destructive step never waits on a held restore.** Snipt removed delete-and-retry instead of guarding it
  (Snipt vault r12→r13).

## 6. Default-SMS-role limits (state them truthfully in the UI)
- Only the default SMS app can delete from the system message store; a non-default app deletes only its own copy.
- An in-app vault does not hide the system copy: the default app still shows it.
- RCS chats live in Google Messages outside `content://sms`, with no public API: no third-party app can delete or hide
  them, and making another app default pauses RCS.
- **Show the RCS warning on every path that requests the role** (settings and in-feature buttons), and when not default
  say "your main texting app still has its copy" on vault and delete results. — A vault button skipped the warning and a
  notice overstated what switching does (Snipt companion notice → fix 1).

## 7. Leakage outside the encrypted store
- **Screenshots and Recents:** `FLAG_SECURE` on sensitive screens (option: global), set natively and read back the
  actual window flag. Device check: screenshot and Recents thumbnail are blank.
- **Notifications:** generic text for vault items; cancel existing notifications when an item moves into the vault.
- **Widgets:** see `ANDROID-WIDGET.md` (vaulted items excluded; OTP codes never stored).
- **Clipboard:** mark copies sensitive (`EXTRA_IS_SENSITIVE`) and wipe after a short timeout.
- **Totals and charts follow the same lock rule as lists:** a locked vault row showing debits only, or vaulted earlier-month amounts missing
  from a chart, were reported by review in Snipt 1.2.0 (not fixed). Decide per aggregate: included, excluded or masked, and test both states.
- **Private test data:** real messages used for testing stay outside the repo in a mode-700 folder, never in prompts or logs; the owner decides when to delete them.
- **Upgrades:** old WebView storage (localStorage/IndexedDB) from earlier versions may still hold plaintext; check it on a
  phone upgraded from the last release.

## 8. Simplify when races recur
- **When the same area reopens twice, stop patching: redesign with fewer states, or cut the feature to the smallest
  truthful version.** — Snipt vault r3–r8 each added a state or heuristic and opened a new defect; the r9 redesign
  (one placement rule, one merge rule, one seal rule) fixed the class. Later, a duplicate chooser and delete-and-retry
  produced five rounds of lock/preview/expiry races; r13–r14 cut them to "count + day + delete it yourself", removed
  ~790 net lines, and the vault converged in three narrow rounds (r15–r17).
- Check before a new round: does the fix add a state, flag or timer? If yes, ask whether removing the feature path is
  smaller.

## 9. Device-only checks (code review cannot close these)
PIN and biometric unlock and cancellation; relock on navigation and background; system-store delete and sync;
screenshot and Recents protection; notification and widget cleanup after a vault move; WebView remnants after upgrade.
Record each as run / not run with the device and Android version.
