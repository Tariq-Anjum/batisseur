# Android home-screen widget (batisseur reference)

Use with `ANDROID-BUILD-CHECKLIST.md` §7 and `ANDROID-SENSITIVE-DATA.md`. Format: **Rule** — why — check.
Evidence tags like (Snipt widget fix1→fix2) name the review round that found and closed the defect.

## 1. Toolkit
- **Use RemoteViews; Jetpack Glance renders to RemoteViews and adds no visual or animation capability,** only the
  Compose runtime. — Few dependencies; no rewrite of working code (Snipt widget v2 design).
- **Allowed views only** (FrameLayout, LinearLayout, RelativeLayout, GridLayout, ListView, StackView, ViewFlipper, TextView,
  ImageView, ProgressBar, ...; no subclasses, no custom views, no blur, no inline text input).
- **Prefer vector/shape drawables; use a bitmap only when nothing else can draw the look** (lens glass, §6). Apps targeting
  Android 17 get an exception when all bitmaps and icons in one update exceed about 6 × screen width × screen height bytes,
  counted over every size in the size map. Downsample, pre-build few sizes and aim far below the cap (QUASAR: at most
  1.4 MB each, two sizes). See the official skill `glance-appwidget-updates-and-memory`.
- **Responsive sizes** with `RemoteViews(Map<SizeF, RemoteViews>)` on API 31+; give older APIs one fixed layout.

## 2. Data path: one source, same rules as the app
- **The widget title comes from the same helper the inbox uses** (saved contact → stored name → sender). — The widget
  showed numbers because it used a name frozen at ingest while the inbox resolved names live (Snipt widget v2).
  — Test: widget title == inbox title for the same thread.
- **The native path that runs with the app closed must resolve names too:** live `PhoneLookup` plus a private copy of
  contacts saved only inside the app, synced at startup and after edits. — App-only contacts showed as numbers when a
  message arrived with the app closed (Snipt widget v2→fix1).
- **Counts follow the app's own tab rule,** including a conversation moving between tabs, and cover all matching
  conversations, not only the rows on screen. — Background counts drifted when a thread changed tabs
  (Snipt widget fix1→fix3).

## 3. Launching the app from the widget
- **Verify that a navigation request came from your widget.** Put a random per-install token (SecureRandom, private
  prefs) in widget and notification PendingIntents; the exported launcher activity honours navigation only when the
  token matches, otherwise it just opens the app. — Any app could open a conversation and mark it read
  (Snipt widget v2→fix1). — PendingIntents explicit + `FLAG_IMMUTABLE`; providers `exported=false`; tab values
  allow-listed natively.
- **Deep links: trace every IPC field end to end** (Kotlin → plugin model → core → UI). A Rust serde struct without the
  field drops it silently. — Widget tap opened the inbox, not the conversation, because the plugin's `Compose` model
  lacked `thread_id` (Snipt widget tap). — Round-trip test per hop; cold start and warm resume both tested.
- **Warm resume clears overlays and filters** (settings sheet, modals, vault filter, search) before opening the target.
- **A locked vault still wins:** the core re-checks protection before returning a tapped item; a stale row opens the inbox.

## 4. Vaulted and sensitive items
- **Never show vaulted items; native code is the single gate.** Keep a private set of protected ids, written before the
  previews are cleared; every write path (app snapshot and background receiver) and every render filters against it
  inside the same synchronized block as the write. — A snapshot read before a move wrote the old rows back
  (Snipt widget v2→fix1).
- **Version the widget state with an epoch;** clearing bumps it, and a write carrying an older epoch is dropped.
- **Recompute the protected set from the store under the lock** at startup and after restore; never send a list read
  earlier. Every path that protects an item (move **and** restore) runs the same cleanup, and reports failure if cleanup
  fails. — Restore skipped cleanup, then an older list overwrote newer protection (Snipt widget fix1→fix3).
- **OTP codes never enter widget storage;** the app masks them before writing the snapshot.
- **Every writer of the shared snapshot must carry every field.** The app rewrote the snapshot without a thread's OTP time, so a later
  ordinary SMS could move a fresh-OTP thread out of the OTP tab (display only). Fix idea, not implemented: the app snapshot carries each
  thread's latest OTP timestamp. Unverified on device.
- **Fail closed when the protected-id lookup fails.** If the lookup errors during restore while an SMS arrives, a newly vaulted preview can show.
  Fix idea, not implemented: set a native "previews suspended until next good sync" flag. Unverified on device.

## 5. Time-limited content (e.g. OTP shown for 15 minutes)
- **Schedule an inexact `AlarmManager.set()` for the deadline** (no exact-alarm permission) that redraws **all**
  widgets; reschedule on every new snapshot. — Checking only on redraw left the OTP tab visible indefinitely on an idle
  widget (Snipt widget v2→fix1).
- **Read the snapshot and decide the alarm under the same lock as writes.** — An unlocked read let an old redraw hide a
  fresh OTP and cancel its alarm (Snipt widget fix2→fix3).
- **Accept and document lateness:** inexact alarms can fire late; one widget's redraw must not cancel another's alarm.

## 6. Layout and look
- **Live glass over wallpaper.** Use a translucent RemoteViews shape with the launcher radius,
  light on the top-left edge fading to a soft shade at the bottom right. Avoid a uniform white outline: the QUASAR owner
  rejected it. A static rim suggests a lens; it cannot displace the launcher's pixels. This is the
  default and the fallback. Keep the large tap targets translucent too.
- **Real lens glass needs a picture the user picks.** Widgets get no wallpaper pixels, no position and no backdrop blur.
  What works without storage permission, a timer or a service (QUASAR round 3; seen aligned on an emulator, not yet
  confirmed on a phone with its real wallpaper):
  1. Photo picker once; keep a private copy scaled to the screen (wider if the picture scrolls with the pages).
  2. Learn the position from `Intent.sourceBounds` when a tap opens an activity, plus the known layout. Save it per widget
     id and refresh it on every tap. Show "Tap to line up" until it is known. A broadcast tap does not help here.
  3. Crop, frost and bend the rim off the main thread. Stronger bending at edge and corners; light tint at the rim only.
  4. Offer nudge, page position and "wallpaper is blurred here": launchers differ and cannot be asked.
  5. Compare wallpaper id and colours on each update. If they changed, go back to clear glass and ask for the new picture.
  Moving the widget leaves the old patch until the next tap. Delete saved settings in `onDeleted`.
- **Frosted widget tint:** use Verre's `--vr-lq-frost` behind text. — QUASAR's first tint (54% dark, 58% light) falls to
  4.06:1 for main dark-theme text on white and about 2.8 to 3.2:1 for muted text in the worst case (calculated).
- **A larger widget must show more, not the same buttons stretched.** Small: actions. Wide/tall: latest notes. Large: due
  items, tickable to-dos, scrolling list and actions. Offer a folder choice and "hide note text" per widget.
- **Ticking an item from the widget:** send the item's text with its index and change it only if both still match.
- **Clear widget values from Verre.** Leave about 94% of the wallpaper visible. Use 16/255
  black as the base with a fine rim and no blur. Back just the white text and icons with
  144/255 black. Check the complete stack over black and white. Preserve 48 dp hit areas.
  Refresh placed widgets when the user switches to or from a solid base.
- **Verify on the launcher.** Change three contrasting wallpapers without replacing the widget
  (clear glass follows at once; lens glass must fall back and ask).
  Check pattern continuity through the controls in both themes, toggle solid mode both ways,
  resize, and try each action. A picker preview alone cannot demonstrate transparency.
- **Do the height arithmetic at the declared minimum size:** padding + header + tabs + rows (≥ 48 dp each).
  — At 110 dp the layout left about 6 dp for two rows (Snipt widget v2).
- **Text contrast ≥ 4.5:1 against the card's own colour,** including the dark fallback on older APIs; set an alpha floor
  behind the labels so wallpaper cannot break contrast.
- **Clear every reused row:** launchers reuse views after a resize, and ViewFlipper keeps the outgoing page; clear all
  rows on both pages before flipping. — Old rows reappeared after resize and during a flip (Snipt widget fix1→fix3).
- **contentDescription on every clickable** (who, unread, time, preview); touch targets ≥ 48 dp for rows.
- Rounded corners from `@android:dimen/system_app_widget_background_radius`; light and dark; preview image; states for
  no data yet, empty tab, permission off, previews off.

## 7. Animation (intuitive, zero idle cost)
- **One-shot only, ≤ 250 ms, triggered by a tap or a new message:** ViewFlipper `setDisplayedChild` with in/out
  animations for tab switch and new-message slide-in; ripples on rows and chips; `@android:id/background` on the root
  for the widget-to-app launch morph (API 31+).
- **Never:** `autoStart`/`flipInterval`, indeterminate progress, `updatePeriodMillis > 0`, repeating alarms
  (idle-frame-budget). AnimatedVectorDrawable in RemoteViews cannot be started; progress bars do not animate fills.
- Some launchers re-inflate instead of re-applying; animations then degrade to an instant switch. Design for that.

## 8. Device checks
Contact names with the app closed; vault move during an update and during restore; row, compose and budget taps (cold
and warm); OTP copy and expiry with two widgets through sleep and wake; all sizes in light and dark; TalkBack; shrink a
populated widget on Android 10–11.

## 9. Convergence note
Snipt widget v2 took the design round plus three fixes plus a tap fix; two narrow races (restore vs a concurrent move
with an in-flight SMS; an ordinary SMS from an OTP sender hiding a still-valid OTP row) remained at the correction cap
and went to the owner. Budget for widget races early: protected-item gating and time-limited rows are where the rounds went.
