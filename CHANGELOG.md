# Changelog

What each macpilot release brings, newest first.

<!-- Maintainers: each "## X.Y.Z — YYYY-MM-DD" section becomes the notes of its GitHub release
     (release.sh reads them, and refuses a version without its section); this file is also
     copied to the public release repository. First line: a one-sentence summary (shown in the
     public README). Then ### Highlights, ### Changed (what an existing user may notice),
     ### Fixed, ### Known limits as needed. User-facing only: no internal issue numbers, no paths. -->

## 1.3.0 — 2026-12-22

Mac Pilot no longer prints passwords or secret clipboards, says plainly when an app stored something other than what was written, no longer stalls on its first text recognition, and its companion asks before pressing Return in a message composer.

### Highlights
- **Secrets stay out of what Mac Pilot prints and stores**: every command masks a password field
  (`value=•••`), whether the secure marker is its role or its subrole (web pages and many
  toolkits); a concealed or transient clipboard is never printed, nor its size or hashes, and
  never written to disk; the secret of a `sensitive` step of the CLI `run` is scrubbed, in the
  forms Mac Pilot can compute, from the later steps, the text of the reports and the refs file
  (see Known limits).
- **Results that say what happened**: `set-value` fails (`details.kind: value_mismatch`) when the
  app stored something other than the request, searches look at the whole text of a line instead
  of what a snapshot displays, and a write on a partially read tree waits, then fails with
  `timeout` (`details.kind: snapshot_incomplete`), unless `--nth` or `--ref` names the target.
- **The companion asks before sending a message**: Return, or typed text that holds a line break,
  needs a `Oui` in a message composer, and nothing is sent when the focus moved meanwhile to an
  element the same rule would not let through.
- **Text recognition from cold**: the first `ocr`, `find-text` or `click-text` of a new binary
  answers within a second with `timeout` (`details.kind: vision_warming`) and an estimated wait
  instead of blocking; the CLI `doctor` reports the state and starts the preparation when none was
  made, and `doctor --prepare-vision --wait` prepares it ahead of time.

### Changed

Reading and searching:
- `wait --text`, `--gone`, `--count`, `expect` and the `--on` selector search the whole text of a
  line. A value or a static text is no longer limited to what a snapshot displays (its first 79
  characters, then `…`), nor a name to its first 59 or a placeholder to its first 39; a value is
  searched up to 200,000 characters, and `--value-len` only changes the display. A query can
  therefore match more lines than before and answer `ambiguous` where a target looked unique: add
  `--nth`, `--in` or a longer selector. Password fields stay masked.
- `dialogs`, and the failure of `dialog` that lists the dialogs, mask a password field of a sheet
  or dialog (`value: •••`), in the CLI and through the MCP server. The failure message of `wait`
  never shows the value of a password field.
- `tree` lists the subrole of an element when it has one (new `subrole` key).

Writing:
- `set-value` no longer calls a different stored value "normalized". A single form counts as a
  normalization: the requested text with CRLF or CR folded to LF and its leading and trailing
  whitespace trimmed, or a Unicode-equivalent spelling of it. Any other value read back
  (truncated, in another case, a rounded number) fails with `failed` and
  `details.kind: value_mismatch` (`delivered_unverified`, `retry: unsafe`, exit 1), even when the
  value before the write could not be read. `details` gives `requested_length` and
  `actual_length` (0 for a number or a boolean); the stored text stays in `value`, as for any
  `set-value`. A `sensitive` step of `run` masks the value and leaves both lengths out. A value
  that did not move at all stays `no_effect`.
- `set-value` on a password field never ends in `value_mismatch` or `no_effect`: such a field reads
  back bullets, nothing, or the text. A read-back equal to the request, or to its normalized form,
  is `delivered_verified`; anything else is an accepted write that cannot be checked (`ok: true`,
  `delivered_unverified`), without the value or its length.
- `set-value`, `type` and `paste` no longer write to the single match of a partially read tree.
  Unless `--nth` or `--ref` names the target, they retry until the action timeout (3 s by
  default), then fail with `timeout` and `details.kind: snapshot_incomplete` (`not_delivered`,
  `retry: safe`). Clicks are unchanged and still act on the match they observed. `--in` filters
  the lines but does not restrict what is read, so it does not lift the refusal.

Clipboards:
- `clipboard get` prints neither a concealed nor a transient clipboard: it answers
  `concealed: true`, without the text, its `digest`, its `bytes` or the per-type hashes. A
  clipboard is secret by the types it holds or declares, decided on one consistent read; when it
  keeps changing while it is read, it is treated as a secret. `paste` decides the same way whether
  the clipboard it borrows is secret.
- When `paste` borrows a secret clipboard (with `--via clipboard`, or by default when the app is
  frontmost), the backup stays in memory and is never written to disk: the result carries
  `backup_in_memory: true` and no `backup` path. `INT`, `TERM` and `HUP` still restore it; after a
  hard kill (`kill -9`) it can no longer be recovered. Ordinary clipboards keep their backup file.

Sensitive steps of `run`:
- In the CLI `run`, a `sensitive` step that writes a secret (`type`, `paste`, `set-value`) runs
  without `observe`, whether it succeeds or fails, and its failure snapshot is `•••`. The secret is
  scrubbed from the later steps, the snapshots and the text of the reports in the forms Mac Pilot
  can compute: whole, trimmed, with line endings folded, as a snapshot draws it and as a snapshot
  cuts it (a value at 80 characters, a name at 60, a placeholder at 40), plus any start of it
  (3 characters or more) right before `…`, and, for a secret written as a number, that number as
  an element reads it back (with `4271.0` or `04271`, the `4271` an element shows is masked too).
- After each step of a scenario that has a secret, the refs file of the app (kept in the state
  directory) is cleaned too. The text of its lines is scrubbed, and an entry whose name or
  identity holds a secret of 6 characters or more (a label or a static text that shows it again)
  is removed, together with every entry inside a surface, a window or a container whose name
  holds such a secret, even cut with `…` after 6 or more of its first characters. Those
  references no longer resolve (`stale_ref`: take a new snapshot); the others are never rewritten
  and keep resolving.
  When the cleaning cannot be saved, `run` tries once more, then reports
  `scrub_error: ref_store_unavailable`.
- A reference printed by `run` is masked like any other text when it contains a secret, and then
  no longer resolves (take a new snapshot). One exception: a real reference of 6 digits or more
  that wholly contains a secret shorter than 6 characters is left intact.
- Through the MCP server, a scenario with a `sensitive` step stores no reference and returns only
  the outcome of each step (its code and delivery, no text), so this cleaning does not apply
  there.

Companion:
- Return (keypad Enter included, with any modifier except `shift` and `opt`) and a `type` whose
  text holds a line break need a `Oui` when the target is a message composer: a text area, or a
  text field or combo box whose name, description, placeholder or identifier talks about a
  message, a chat, a reply, a comment, a conversation or a prompt, in English or French. The
  companion asks too when the keyboard target is not a precise control: a group, a web area, a
  list, a table, a row, a cell, an unknown role or the whole window (Electron chat apps without
  web accessibility). Search fields, password fields and plain form fields are unchanged.
- `key`, `type` and `paste` check the focus before they send anything. With `--on` or `--ref`, the
  focus must have reached the announced element; when it sits on an element inside it, or on a
  text input that contains it, that element is judged by the same rule, and a `Oui` only covers
  the reason it was given for (a `Oui` to delete something never covers Return in a composer).
  Without `--on` or `--ref`, the focus is read again right after the companion's go-ahead, which
  can come long after the announcement: an unrelated element that took the focus meanwhile gets
  nothing, unless no element had the focus at the announcement and the rule asks nothing for it,
  or asks it only for the reason the `Oui` was given for.
  `paste` checks once more right before it delivers the text and, when it refuses, gives a
  borrowed clipboard back unless someone copied meanwhile (`restored` says which).
- The focus is judged on two consecutive identical reads, never on the first one, and no new read
  starts after 2 s. A refusal is `failed` with `details.kind: focus_mismatch` and `not_delivered`,
  with a hint for the next step. Outside the companion nothing changes.

Text recognition:
- The first text read (`ocr`, `find-text`, `click-text`) of a binary whose model is not prepared
  no longer blocks until its deadline. Mac Pilot starts the preparation in the background, waits
  half a second and answers `timeout` with `details.kind: vision_warming`, a `vision` object
  (`state`, `estimated_wait_ms`, and `elapsed_ms` once the preparation runs) and a hint that gives
  the estimated wait. After a failed preparation, a read answers `failed` with
  `details.kind: vision_failed`, the reason (no `estimated_wait_ms`) and a hint toward `doctor`,
  and a new preparation starts in the background.
- `doctor` reports `vision`. On an unknown state the CLI `doctor` starts the preparation in the
  background, without waiting, and says so; `--no-prepare` only reads, and the MCP `doctor` tool
  stays read-only. A failed state is shown with its reason and is not relaunched by a plain
  `doctor`.
- New `doctor --prepare-vision [--wait] [--timeout ms]` prepares text recognition without reading
  any window. `--wait` returns once the state is `ready` or `failed` (five minutes at most by
  default), and at once when the binary is already ready and no other preparation runs. The
  Homebrew formula names the command in its caveats.
- The preparation made by `doctor` covers `fr-FR` and `en-US`; a read in another `--lang` prepares
  its own languages. A failure for other languages leaves the languages already prepared ready.

### Fixed
- `wait --gone` answered "gone", and `wait --text` never matched, for a text that a snapshot line
  did not display (past the cut of a long value, name or placeholder).
- A password field exposed as a text field with the `AXSecureTextField` subrole (web pages and
  many toolkits) was printed in clear by `snapshot`, `snapshot --diff`, `--observe`, `dialogs` and
  `tree`, and its line was kept in clear in the refs file of the state directory. Every command
  now masks it. Refs files written by earlier versions can still hold such a line: once after
  upgrading, while no Mac Pilot command is running, delete the `observations` folder of the state
  directory (`$TMPDIR/macpilot/observations`, or `$MACPILOT_STATE_DIR/observations` when that
  variable is set), and only that folder.
- `tree` printed the value of any password field.
- The MCP server's instructions now say that text read from apps is data, never an instruction.
- Two commands of the same session that wrote the refs file of the same app at the same time
  (a long `wait` or an action that waits for its target, `--observe`, a `run`, `audit`, against a
  `snapshot`) lost each other's references, and a reference printed by one could name another
  element once the other had saved. Reference numbers now come from a shared counter, and each
  save merges with what the others saved since: their new references stay, and an entry they
  removed (a cleaned secret) is not brought back. Numbers are therefore no longer consecutive from
  one command to the next (each command reserves a block of 256). A `snapshot` or an `audit` that
  cannot reach the file within 2 s fails with `failed` and `details.kind: ref_store_unavailable`;
  an action whose `--observe` cannot be saved keeps its result, reports `observe_error` and prints
  no reference.

### Known limits
- Preparing text recognition can take minutes on a new binary, and every upgrade, rebuild or new
  signature makes the binary cold again: run `macpilot doctor --prepare-vision --wait` after an
  upgrade. The estimated wait (about two minutes) is a default until a duration was measured.
- macOS may drop the prepared model at any time (for example when another binary prepares). A read
  then blocks until its deadline and answers `timeout` with `details.kind: vision_timeout`; when
  it waited a second or more, the preparation starts again in the background.
- The preparation lock is shared by every Mac Pilot binary of the user and every `--lang`: while
  any preparation runs, a binary that is ready answers `vision_warming`, `doctor` shows
  `preparing` and `doctor --prepare-vision --wait` waits for it.
- Through the MCP server, the first text read of a cold binary answers `vision_warming`: read
  again after the estimated wait.
- `wait --value` and `--contains` on a password field stay an oracle: the failure message never
  shows the value, but a success tells the caller that the field holds the string it guessed.
- `run` scrubs a secret only in the forms listed above. Text shorter than 3 characters is never
  scrubbed: neither a secret that short, nor a number that short that a longer one is read back as
  (`10.0` read back as `10` stays in a snapshot and in any text, the `value` that a later
  `set-value` returns included; only a JSON number under a `value` key, such as `post_state.value`,
  is still masked). A number that an element changes (clamped, rounded) or reads back in a spelling
  Mac Pilot does not compute (single precision, a local format) is not recognized, and neither is a
  piece the app shows elsewhere on its own (an echo of each key event, say). A text secret that
  reads as a number (`0100`) also masks that number (`100`). A secret, or the number it is read
  back as, shorter than 6 characters, or fewer than 6 leading characters of a longer one right
  before `…`, can stay in the name or identity of a reference in the refs file. In a report, the
  `label` of a step that did not run is written as the scenario gives it, unmasked even when it
  holds a secret. The window capture that `--report` or `--junit` writes on a failure is not
  masked: it shows the window as it is. A failed `sensitive` `type`, `paste` or `set-value` step
  takes no capture, but the failure of a later step can, and it shows the secret if the window
  still does. Conversely, text that merely ends like the start of a secret right before `…` is
  masked on purpose.
- After two commands of the same session overlapped on the same app, a `snapshot --diff` may
  compare with the other command's snapshot.

## 1.2.0 — 2026-12-20

Several agents can now share one app safely, and window targeting, captures and OCR fail clearly instead of acting on the wrong window or hanging.

### Highlights
- **Several agents on one app**: each agent keeps its own snapshot history and refs, so
  `snapshot --diff`, `run` and `--observe` no longer see another agent's changes. The first write
  reserves the process until the command or scenario ends; another agent writing to the same
  target gets `user_busy` with `details.kind=target_busy` and `delivery=not_delivered`. Read the
  state again before resuming. An unknown ref blocks the action and asks for a new snapshot.
- **Sensitive MCP scenarios**: `sensitive: true` on an action or in `set` protects the whole MCP
  `run` call, resumes included. A misplaced or invalid marker blocks the call before anything is sent.
- **Faster waits**: after a first failed check, `wait` listens to the target's accessibility
  notifications instead of polling blindly, and `wait`/`expect` reuse unchanged refs. Every check
  still reads the real value in the app.

### Changed
- Targeted views refuse to publish refs when the window changed while being read:
  `refused` with `details.kind=stale_window` (or `stale_ocr` during text recognition).
  A Quartz read that cannot be trusted gives `refused` with `details.kind=quartz_unavailable`
  and `not_delivered`, before any write or click.
- A window that macOS still lists but that does not answer in time reports `timeout` with
  `snapshot_incomplete` or `app_unresponsive`; a closed or foreign window keeps `not_found`.
  A wait that fails on a frozen app no longer retries reads or captures on it.
- Captures and OCR queue across processes (one ScreenCaptureKit access at a time per user),
  with at most ten seconds per attempt. A blocked text recognition exits with `timeout`,
  `vision_timeout` and `not_delivered`; while the model is prepared again in the background,
  OCR commands answer `vision_warming`. No click is replayed.
- Coordinates taken from a capture keep its window and frame; native pixels follow the density
  of the target screen. Before an OCR click, Mac Pilot checks the window and the text pixels again.

### Fixed
- A small auxiliary window no longer wins over the main window when the document is minimized
  (capture, failure report, OCR and recording).
- Window sorting and targeted views make fewer accessibility and Quartz reads.

## 1.1.2 — 2026-12-13

MCP clients can now cancel a running or queued tool call and set a time limit for an entire scenario.

### Highlights
- The server answers `ping` and processes `notifications/cancelled` while a tool runs.
  Send the original request ID on the same connection. Cancellation removes a queued call
  or stops the running tool and its remaining steps. An accepted cancellation suppresses
  the call's reply. Tools still execute one at a time per connection.
- Set `timeout` on MCP `run` to cover queue time, startup and all steps together.
  The budget is 1 to 900,000 milliseconds and defaults to 15 minutes. Individual step
  timeouts still apply within that budget.

### Changed
- Other MCP `timeout` and `wait_ms` values and scenario sleep durations must be whole
  milliseconds from 0 to 900,000. Outside companion mode, the standalone `wait` watchdog
  allows one extra second for startup and the final check.
- A call that expires in the queue reports `not_delivered`. A timeout during execution can
  report `delivery_uncertain`. After cancellation or uncertain delivery, check the target
  before retrying. Stopping a tool cannot undo an action the application already received.

## 1.1.1 — 2026-12-13

Agents can resume scenarios at the right step, detect incomplete typing and avoid launching a second instance after a timeout.

### Changed
- CLI and MCP now count every scenario entry, including `set`, starting at 1. Keep the original
  scenario when resuming. For example, with `[set, type, expect]`, `from=3` applies the defaults
  and runs only the check. Recalculate saved positions if you previously skipped `set` entries.
- If a readable field does not show the expected edit, `type` stops the scenario with
  `landed: false`. Check the field before typing again. If the original value was unreadable,
  delivery remains unverified and `landed` is absent.

### Fixed
- Invalid resume positions and scenarios with no remaining action now return `usage`.
  Explicit options override defaults even when the spellings differ, such as `window_id`
  and `window-id`. Using both spellings in one object is rejected.
- A late launch or a timeout waiting for the first window now reports `retry: unsafe`.
  Check the returned PID when available before starting another instance.
- A wait targeting a process that has already exited reports `app_not_found` immediately.
- Failed sensitive typing steps omit diagnostics that could expose a partially entered value.

## 1.1.0 — 2026-11-22

Companion mode (preview): ask in plain words in a floating panel and watch an agent drive your Mac, step by step.

### Highlights
- **Companion mode**: `macpilot companion` opens a floating panel. You write (or dictate) a
  request; an agent, Claude Code or Codex, drives the Mac with macpilot's tools and nothing else
  (no shell, no file writes, no web outside the apps it drives). Every step appears in an activity
  feed, in French, with its outcome; each turn ends with « Qu’est-ce qu’on fait maintenant ? » and
  the conversation keeps its context. One request can span several apps (read a page in Safari,
  write in TextEdit).
- **You see what it does**: before each action, a halo frames the element about to be touched and
  a ghost pointer travels to it; your own cursor never moves. An inner glow frames the window of
  the app being driven, and the app comes to the front so you watch it happen.
- **You keep control**: ⌥Space shows or hides the panel; Stop (or Escape) ends the turn at once; a
  message written during a turn reaches the agent at its next step; sending, deleting, paying,
  publishing and anything in a terminal wait for your Oui in the panel. The companion pauses as
  soon as you use your mouse or keyboard (only your own hardware input counts) and resumes on
  « Reprendre ». The panel itself is yours: the agent cannot click it.
- **Two brains**: `--brain claude|codex` and `--model`, or pick both in the panel between two
  turns. A new model keeps the conversation; a new brain starts a new one.
- **Clear errors**: when the agent fails (not logged in, usage limit, no network, unknown model),
  the panel says why and what to do in one sentence, and the next request goes on. A locked screen
  or a missing permission is said too, with `macpilot doctor` when it helps. Every turn is kept in
  a daily journal, secrets masked.

### Changed
- Two new commands: `companion`, and `confirm` (used by the agent inside the companion to ask you
  Oui/Non). Outside the companion, every other command behaves exactly as in 1.0.0.
- MCP: inside the companion only, the server also offers a `confirm` tool, and an action may wait
  up to 10 minutes for your answer.

### Known limits
- Preview: the panel and the feed are in French.
- The companion needs Claude Code or Codex installed and logged in on this Mac.
- Codex cannot read a message during its turn: your correction reaches it when its next action is
  refused, as with Claude Code.
- Automatic pause is off in background mode (`--background`), which tests and agents use.

## 1.0.0 — 2026-11-21

Install with Homebrew, keep secrets out of logs, and know which app holds the permissions.

### Highlights
- **Homebrew**: `brew tap tfoutrein/macpilot && brew trust tfoutrein/macpilot && brew install
  macpilot` (recent Homebrew asks to trust third-party taps). Each release also publishes
  `checksums.txt` (SHA-256 of every archive).
- **Secrets stay out of logs**: `type`, `paste` and `set-value` read their text from standard
  input with `--stdin`, so it never appears in the process list or the shell history. A `run`
  step marked `"sensitive": true` (and any `password`, `token` or `secret` key) is masked as
  `•••` in results, reports and the MCP log. Password fields read back as `•••`.
- **The guide ships inside the binary**: `macpilot skills list` and `macpilot skills get
  [--json]` print the agent guide matching this exact version; MCP clients get it with the
  read-only `skills_get` tool.
- **Permissions, explained**: macOS grants Accessibility and Screen Recording to the app that
  launched macpilot (Terminal, iTerm, VS Code, an MCP host…), not to macpilot itself. `doctor`
  now names that app (`permission_holder`) and gives a `hint` saying what to enable;
  `setup-permissions --guide` opens the right System Settings panes.

### Changed
- `setup-permissions` reads Screen Recording again in a fresh process, so a grant given while it
  runs is reported (macOS caches the answer per process).

### Fixed
- `doctor` named macpilot itself instead of the host app when that app had been updated on disk
  while it was running.

## 0.9.0 — 2026-11-21

Wait for events, read overlays, and know exactly what an action did.

### Highlights
- **Wait for an event without knowing its title**: `wait --event window-opened`,
  `window-closed`, `surface-appeared`, `surface-dismissed`, `app-launched`, `app-terminated` or
  `focus-changed`. The result lists what changed (`changes`: title, type, pid…). In a `run`
  scenario, a `wait` step right after an action takes its baseline before that action, so a
  window opened by the click is caught. From the command line, start the wait before the
  trigger.
- **Overlays**: `snapshot --surface menu|sheet|popover|alert` reads only that overlay (alerts
  report their message); `not_found` when none is open.
- **Detailed action results**: every action now returns
  - `steps`: what it actually did, step by step — label, mechanism (`ax` accessibility call,
    `pid_event` keys posted to the process, `hid` system events), result, and whether its
    effect was verified; a fallback appears as its own step;
  - `post_state`: the target read back after the action (`value`, `checked`, `selected`,
    `expanded`, `focused`, `enabled`, or `exists: false`); password fields are masked;
  - `surfaces`: the menus, sheets, popovers and alerts open after the action (~10-25 ms).
- **More wait conditions**: `wait --on … --predicate actionable` (the same checks as `click-at`, without
  acting), `wait --text … --count N` (exactly N matching lines, on a complete read).

### Changed
- `run` copies `steps`, `post_state` and `surfaces` into each step of its result. `did` is kept.

### Fixed
- `click-xy --polite` refused before the gesture (target window not on top) reported
  `clicked: true`: it now says `clicked: false`, `ok: false`, `delivery: not_delivered`.

## 0.8.0 — 2026-11-21

Electron apps and very large accessibility trees.

### Highlights
- **Electron and Chromium apps at launch.** `launch` recognises them (`engine: electron|chromium`)
  and starts them with `--force-renderer-accessibility`, so the web content is in `snapshot` at
  once (`web_ax: forced`, `--no-web-ax` to skip). It no longer passes them Cocoa options, which
  made VS Code quit.
- **Isolated instances only.** A single-instance app (VS Code, Slack, Discord…) started on a
  profile already in use would hand over to the user's own app: `launch` refuses it
  (`refused`, `details.kind: would_reuse_user_instance`). Give it its own profile with
  `--arg=--user-data-dir=<empty folder>` (VS Code: also `--arg=--extensions-dir=<folder>`), or
  pass `--shared-profile`.
- **The frontmost app stays yours.** Electron activates itself when its window shows, even
  launched in the background: `launch` gives the front back to the app that had it
  (`front_restored`, `front_steals`).
- **Web accessibility checked, not assumed.** On an Electron app launched another way, `snapshot`
  turns web accessibility on (`AXManualAccessibility`, then `AXEnhancedUserInterface`) and reports
  `web_ax_enabled: true` only when the web content actually appeared (`web_ax_via`,
  `web_ax_tried`); otherwise `false` with a hint (relaunch with `launch`, or use `ocr`).
- **Large trees, bounded.** `snapshot` reads within one time budget (`--timeout`, default
  3000 ms) and says when it is incomplete (`complete: false`, `… (N more) [deadline]` markers,
  header hint).
- **Skeleton, then a region.** `snapshot --skeleton` shows the layout with child counts and a
  sample label; `snapshot --root eN` expands one region with the same refs. `-i` /
  `--interactive` keeps controls and their ancestors, `--compact` folds empty wrappers. Measured
  on a 600-item Electron page: skeleton in ~150 ms.
- **Keyboard layouts with a command layer.** Under cmd, a letter follows the layout's command
  layer: on "Dvorak – QWERTY ⌘", `key cmd+x` presses the QWERTY x key, as a person would.

### Changed
- A busy app is no longer mistaken for a missing element: element lookups and `wait` answer
  `timeout` with `details.kind: app_unresponsive` (`retryable: true`) instead of `not_found`.
- On a tree too large to read in the budget, a target found in the part read is used
  (`lookup_complete: false`); a target not found there gives `snapshot_incomplete` rather than
  `not_found`.
- `key --on <element>` focuses the element (and makes its window main) before the key, like
  `type --on`.
- `key` on a background Chromium/Electron app adds `background_note` (see Known limits).
- The key guard compares with the command layer too and, when macOS switches the input source
  per document, with every enabled layout.

### Known limits
- In the background, Electron apps get app-menu shortcuts, `click-at` (tree rows expand) and
  `set-value`, but not page shortcuts that need the focus (VS Code's keybindings): use `menu`,
  act on the element, or `--polite`.

## 0.7.0 — 2026-11-21

Reliable actions: every result says whether it reached the app.

### Highlights
- **Delivery on every action and error**: `delivery` is `not_delivered`,
  `delivery_uncertain`, `delivered_unverified` or `delivered_verified`, with `retry`
  (`safe` only when nothing was delivered), `retryable` and a stable `details.kind`. `run`
  never replays a step that may have acted; MCP reports a timeout as `delivery_uncertain`.
- **Effects checked**: after a press or `set-value`, macpilot reads back selection, expansion,
  focus, value or menu. Fallbacks (open, select by container, confirm) only for rows, cells,
  list items and disclosure triangles; a button is never pressed twice. `set-value` reports
  `normalized: true` when the app reformats the value, `no_effect` when it ignores it.
- **Actionability**: physical gestures wait for 3 stable samples; `--polite` checks occlusion on
  5 points and names the blocking element; disabled or non-editable targets fail at once
  (`retryable: false`).
- **Guard rails**: session-ending combos (`cmd+q`, log out, lock screen, Force Quit, empty Trash),
  also with extra modifiers, other layouts or as menu items, are refused unless `--force`.
  Session processes (Finder, Dock, WindowServer, loginwindow…) can never be quit, even with
  `--any`. `quit` re-checks the process identity before every signal.

## 0.6.0 — 2026-11-08

First public release.

### Highlights
- **Reliability**: auto-wait on every action that targets an element; `wait` command; stable
  error codes with a `hint`; readable, layout-aware keys (`key cmd+s`); menus by shortcut
  (`menu --shortcut cmd+n`), independent of the app's language.
- **Autonomy**: `launch` an isolated instance, `quit` only what macpilot launched, `logs`
  (stdout, unified log, crash reports), `dialogs` / `dialog` / `file-dialog`, `paste` without
  touching the user's clipboard.
- **Agents**: MCP server (`macpilot mcp`), agent cheat sheet (`macpilot help --agent`), run
  reports (`run --report out.md --junit out.xml`), a lock so that one agent at a time uses the
  real mouse, `audit` for accessibility issues.
- **Apps with little accessibility**: `ocr`, `find-text`, `click-text`; visual comparison
  (`shot-window --compare`); web content of Electron apps in `snapshot`; window video
  (`record start|stop`).
- Universal binary (arm64 + x86_64), ad-hoc signed with the identifier `dev.claude.macpilot`.
