# Changelog

## [0.60.0] - 2026-12-10

### Features
- **Remote (iPhone)** - answer pending questions from a phone: web page installable on the Home Screen (Vue 3 + Vite bundle, EN and FR), pairing by QR code or link, device registry with revocation, answers signed by a non-extractable key unlocked by Face ID (passkey), optional Tailscale direct mode, end-to-end encrypted envelope, server on a shared PHP host (MySQL 5.1 compatible, additive schema migrations, deposit chain `scripts/remote-deploy.py` over FTPS/HTTPS only, page integrity check against an embedded manifest that suspends the remote when it differs, self-lifting suspension). Images in questions (thumbnails encrypted per file), reminders and notifications, "Not applicable" and "Dismiss without answering", choice plus comment answers, on/off button in the footer, section "Phone access" in the settings with QR code and device list (pair-4yqp and children).
- **Remote page UX** - one question at a time with finger-following slide, arrows, dots and counter, fixed card header (project then session name), optimistic send feedback (Sent then Read), failure alert with View and Retry, single and multiple choice as radio and checkbox, green Send when ready, linked ticket line with status badge, full-height layout and plain backgrounds (pair-4yqp.51, .53, pair-d08y, pair-d08y.1).
- **Crew with Codex and Vibe** - `pair crew new --agent`, `pair session open --agent codex|vibe`, lead and satellites by agent family, context read from the Codex rollout and the Vibe screen footer, role reminder hook for Codex, unknown context shown as `n/a manual relay`, agent logo in the session lists and pane headers, Codex usage quota in the footer (pair-apqe, pair-zur9).
- **Crew contract** - three blocks (common, lead, satellite) deployed as three files, role extraction tolerant of the old format, each member re-reads its contract at launch, after a `/clear` and after a lead relay, context thresholds on a 400 k window (60 % mid-ticket, 40 % end of ticket), `/clear` detection in seconds from the tmux screen (pair-zur9, pair-q9wg).
- **Crew round and counters** - soft cost alert (`crew_round_cost_usd`, 0 disables), noise counter `MSGS` per satellite and ticket in `pair crew status`, the round flags a relayed satellite that did not resume and a crew fully stopped with open work (pair-r492.1).
- **Setup** - `pair setup` checks then updates what PaiR keeps outside a project (skills, scripts, agent hooks), agent detection and an in-app check, absent agents greyed in "New crew" (pair-apqe).
- **Journal** - exact filter by ticket `pair journal --ticket <id>` and a button in the ticket detail that opens the journal on it.
- **Inbox** - durable queue of undelivered messages, re-read when the mod reloads, `pair inbox` options.

### Bug Fixes
- **Security** - silent re-pairing requires a signature proof of the certificate, bounded handshake and per-IP limiter, advertised address validated and signed, received message length bounded, GitLab token bound to its host (https only).
- **Messaging** - abandoned messages of an idle session are delivered again with a single submit, a second receiver is refused while another live process holds the session.
- **Hooks and CLI** - text truncation stops at a character boundary (no panic on accents or arrows), `PAIR_CHANNEL=dev` deduced from the dev socket, `PAIR_TERMINAL` set from the first shell.
- **Cables** - fall back to the session index when enumeration is empty.

### Docs and tooling
- Docs EN and FR for the crew contract, remote, `pair setup`, the round and the CLI. Embedded skills resynchronised with the toolkit. Website redirects http to https. Page and manifest of the remote regenerated.

## [0.56.0] - 2026-12-04

### Features
- **Screensets** - nine global slots remember a screen layout (project, active session, split and workspace pins, current view and preview panel (files, tickets, graph, messaging, crew), supervision, section folds via the additive `state.folds` field, schema v2 reading v1). Header button shown as a neon badge when a slot is selected, popover with rename (pencil), clear and overwrite confirmation; recall with Ctrl+1 to 9 (works in a field and with the terminal focused), save with Ctrl+Shift+1 to 9 (empty slot saves at once with a toast, occupied slot shows a focused "Replace" toast). `remote:screenset` command (pair-b4f0, pair-4y7n).
- **Script modules** - a module can be a script: added from the settings, JSON Lines parser, shell-free launcher in its own process group with bounded time and output, pinned fingerprint (module blocked if the script changes). An agent can propose one with `pair module add|set|remove|proposals|check-output`; the app reviews and approves by fingerprint, with a review window, badge and pending proposals list. The Mattermost reader goes through the same bricks (pair-f46i).
- **Module notifications** - notification base with crew, session or no-session routing, Module card in the Crew tab (Open, Mark as seen), toasts with multiple actions, "Send to" from the Crew card and the toast, `pair journal --resolve` also acknowledges notice items (pair-162q). Mattermost defaults to Unread mode for new modules only (pair-p8ju).
- **Tool versions** - read and display a project's tool versions (collapsible settings section, `pair versions`), latest published versions with `pair versions --check`, prepare the update of outdated dependencies (checkboxes, summary, deps ticket, Play session) (pair-n4bi).
- **Crew** - `pair attach --replace` (atomic replacement), `pair crew status` hides a stale request answered later and shows its age, delivery receipt with the recipient's state, `pair crew relay satellite`, tmux send retries C-m, context reminder threshold below auto-compaction (23 % default, 10-80; ticket end 15 %) (pair-98ez, pair-3x34).
- **Files** - tree sort by name or date, file and folder sizes, modification date in the viewer header (pair-me1q); home folder shown as `~` in absolute paths (pair-1sfp).
- **Projects** - search in the left panel project list (pair-ag3g).
- **Inputs** - automatic correction disabled by default on every input field, with a control test (pair-m02e).

### Bug Fixes
- **Dev server preview** - a filled "Preview address" field always wins over the address read from the server output; a non-local host still needs the existing host approval, and an unapproved host opens nothing (pair-5chd).
- **Dev server preview** - the preview probe retries every second (30 s at most) while the server is still compiling, instead of staying on "The page does not answer" after a single failed attempt (pair-ap8b).
- **Tool versions** - `node`, `npm`, `pnpm` and `yarn` are found when the app is launched from the Dock or Finder (nvm, volta, fnm and Homebrew folders, program folder put first in the command PATH), with a readable message when nothing is found, instead of every dependency showing `error` (pair-68h0).
- **Printing** - PDF and page printing receive a `tauri::Webview`, which fixes the refusal once a child WebView preview exists (pair-m4zv, pair-fgj2).
- **Sounds** - audio context resumed or recreated reliably, `[audio]` log (pair-4e5l).

### Docs and tooling
- Dependencies: Tauri 2.12.7, Nuxt 4.7.0, vue 3.5.46, vite 8.3.8 (pair-zoev, pair-snmw). Embedded `pair-crew` skill and `test-project.py` resynchronised with the toolkit. In-app docs EN and FR and maps updated.

## [0.55.0] - 2026-11-23

### Features
- **Dev servers** - `pair dev start|stop|restart|status` on a PTY session, DEV badge with status dot and action menu, launchers in the project settings, Terminal | Preview selector, deferred shutdown countdown, free fields applied at once and executable fields (command, stop command, dir, preset) only proposed then approved by the user through a review window, by fingerprint (pair-lxps, pair-lxps.1).
- **Native web preview** - macOS child WebView for the preview, overlay detection, self-signed https accepted for localhost and 127.0.0.1, iframe elsewhere.
- **Crew resume** - "Crews to resume" window, resume and close buttons on orphan crews, `pair crew resume` pushes `crew:roles`.
- **Crew supervision** - global pause and resume buttons, crew round (cyclic check, settings block), crew first in the session list, origin chip for a session opened by another project's crew.
- **Ticket and crew attachments** - single table of attachable types (text, data, HTML, SVG, code, up to 8 MB), paste or attach files in the crew input, `--file` on `pair journal` and `pair ask` with a file card in the Crew tab.
- **Watch modules** - registry, scheduler, digest delivery, `pair module`, GitLab merge requests, Mattermost (direct messages, unread mode), multiple polling ranges, settings per project.
- **Contextual help** - F1 and help buttons open the matching doc anchor.
- **Footer** - Claude RL5h and RL7d quotas per agent.
- **Misc** - paste an image or file into the ticket creation form, HEIC/HEIF/AVIF/BMP/TIFF accepted, wheel zoom in the image preview, "Collapse all / Expand all" in the files panel, question choice reset button, context reminder threshold 42 % by default.

### Bug Fixes
- **Security** - the socket and the file bus accept only an allowlist of actions (pair-7gu2); `pair journal --resolve` no longer lets a session answer its own question (pair-4bz3); launcher validation hardened with a shared deceptive-character module (pair-vjkv).
- **Dev servers** - readiness detection by local address, foreground script read as running, Rust launcher without preview side, PATH with `~/.cargo/bin` for Rust launchers, dev sessions not shared on the network.
- **Crews** - resume file keeps the role recorded at pause, ticket requests expire when the ticket is closed, `pair crew end` from the CLI pushes `crew:roles`, hardened file cards.
- **Messaging and UI** - revocation reason of a delivered message, detail panel tab order, project logo margins, cable spacing, theme background of the preview.

### Refactoring
- Detached terminal window removed; the lead is no longer pinned when a crew opens.

### Docs and tooling
- In-app docs EN and FR for dev servers, preview, modules, attachments and CLI; maps updated; embedded skills resynchronised with the toolkit.

## [0.53.0] - 2026-11-15

### Features
- **Crew lifecycle** - a crew starts in a session opened for it (`pair crew new`), with the contract version shown (pair-ulfb.1). It ends only on the user's decision, with an inventory of what is left (pair-ulfb.8). Closing the lead ends or pauses the crew, sessions closed, resume by a fresh session (pair-ulfb.7); closing an enrolled satellite always destroys it, and is refused when the resume file is missing (pair-ulfb.3).
- **Lead relay** - `pair crew relay request`, `run` and `cancel`: the lead's state is checked at the moment of acting (pair-ulfb.5). The lead gets the context reminder at 50 % and re-reads the real state after `/clear` (pair-ulfb.4). A satellite gets one reminder per upward crossing of the threshold (pair-w594).
- **User input in a satellite** - text typed by the user in a satellite is stopped and passed on to the lead (pair-ulfb.6).
- **Messaging** - `pair journal --revoke` takes back a message still unread from the recipient's inbox (pair-ulfb.5).
- **Audit verdicts** - `pair crew verdict` and `pair crew exception` record the outcome of an audit and of a one-line fix (pair-wxbk).
- **crew-commit.py** - `--check` mode run before the audit request: explanatory comments added, existing blocks seen, `--gone <symbol>` finds remaining symbols, controls declared in `.pair/crew-checks.json`, i18n keys added or missing in a language; neutral to `diff.interHunkContext`, `-diff` attributes and `GIT_DIFF_OPTS` (pair-hpen.1, pair-hpen.2). The ticket is required by default and the project's git hooks are played (pair-ulfb.2).
- **Session** - low disk space warning at session start, threshold `disk.min_free_gb`, 10 GB by default (pair-el8l).
- **Crew view** - `pair crew start` announces the crew to the app (pair-x6dw); the button for stopped crews shows even with no live session (pair-4g1j).

### Bug Fixes
- **CLI** - the target project of `pair journal` comes from the session before the working directory, an explicit `-C` still wins (pair-uevj).
- **Crews** - an audit entry without verdict no longer unticks a PASS (pair-wxbk); `crew end` requires a decision for any caller and `crew resume` requires the "new crew" mark (pair-ulfb.14).
- **Crew view** - step column names visible in the section outside a crew (pair-a311).

### Performance
- **Crew view** - mounting reduced to the display of stopped crews (pair-hxjw).

### Docs and tooling
- In-app docs: `adopt` removed from the crew docs, knowledge-base schema redone from the delivered flow (pair-ulfb.10). Crew flow now tested through the CLI, `crew-scenario.py` removed (pair-ulfb.11). `build-project.py` ships with `--strict-warnings`. Embedded skills resynchronised with the toolkit.

## [0.52.0] - 2026-11-13

### Features
- **Emoji reactions** - a received message gets a reaction button on its bubble; reactions show as pills under received and sent bubbles. Allowlist of 8 emojis (including 👎 and ❌), validated on receive, stored with `json_set` (no migration). A reaction travels silently (`peer_send_reaction`, event `peer-reaction-received`: no bubble, no history), and reacting marks the message read. A peer on an older version sees a "👍" bubble (pair-pykn).

### Bug Fixes
- **Clipboard** - copying an image from the viewer, or a message bubble holding only image(s), now puts the real image in the clipboard (the first one if several), so it pastes with Ctrl+V in Claude Code. Fallback: the PNG path, written in a private cache folder (random name, 0700/0600, purged) (pair-qdl1).
- **Terminal** - when a tmux session fails to open after an update, the error explains the stale tmux server (pair-5gr4).
- **Reactions** - the reaction menu opened off screen (Tooltip/DropdownMenu structure shared with the other menus); a send failure goes through `useNotification` and shows on screen (pair-pykn).
- **Tests and docs** - three peer attachment tests, `createSessionDetailed` (pair-qdl1, pair-5gr4); Reactions section of the network guide EN and FR, codebase and reactivity maps aligned (pair-pykn).

## [0.51.1] - 2026-11-13

### Bug Fixes
- **In-app update** - the download failed with "status: 302 Found" because GitHub now redirects release assets to `release-assets.githubusercontent.com`, missing from the allowlist. The host is accepted by exact comparison, as a redirect target only (https, no port, never a starting point), next to `objects.githubusercontent.com` (pair-nwqr). Installed 0.50.x and 0.51.0 cannot repair themselves: download 0.51.1 by hand from the website.

## [0.51.0] - 2026-11-13

### Features
- **First-launch checklist** - leaving the welcome screen shows a 3-step checklist with the terminal open and a session created automatically; the "Open a terminal" button on step 3; guidance limited to the natural onboarding (pair-9drv). Step 4 presents the 7 embedded skills instead of "Start tracking" (pair-4z7g.23).
- **Crew tab, terminal left panel** - tabs in a column, numbered crew sections (role first, ticket once), SESSIONS section above the crews, joined crew border, "New crew" button in the + menu and on the empty screen, Layout menu, no more 8-tab limit per project (pair-bj5q, pair-9e5t, pair-zmyh, pair-slk5.5).
- **Terminal mounting** - capped mounting with pinned panes kept and visible panes mandatory, session signals outside xterm, workspace mounting on chosen panes (pair-slk5).
- **Terminal** - Ctrl+click on links (pair-9brt); text follows the application zoom (pair-437v); tooltips and menus under the global zoom (pair-ob0l).
- **Crew supervision** - a member joins by open or add from the lead, never by a cable (`pair crew add`, `release`, `joined_via`); `pair crew status` (live state of the crew sessions, `--tickets`); `pair crew pause` / `--off`; sources queried with a reading at send time (`crew_sources`); summary of a finished crew in the panel (one line per session, limits with their age); status line reading (`pair session stats`) and session snapshots; state and last request columns with sender and "awaits a verdict / a delivery" badge; lead row shows its last order; blue dot for an `in_progress` ticket; idle alert for a session that was sent a request; PLAN column ticked as soon as a later step is reached; board refreshed at audit verdict, commit and push (pair-fxsv, pair-y23n, pair-4z7g.16).
- **`pair ask` refused to an enrolled satellite**, guard in blocking mode, crew reminder by role (pair-fxsv.17.1).
- **CLI** - short ticket ids (`x3ng`, `fxsv.1`) accepted by every command taking a ticket (pair-fxsv.8); `session open` resumes the wait without duplicate; remote commands `terminal-new-crew`, `terminal-switch @<sid>`, `crew-answer` (pair-4z7g).
- **Ticket created toast** with a "View ticket" button (pair-o61c).
- **crew-commit.py** - `--require-ticket`, refusal of relative imports to untracked files (pair-fxsv.4, pair-fxsv.5).

### Bug Fixes
- **crew-commit.py** - a multi-file patch applies each text once, no crash on a non-UTF-8 source, binaries no longer read for import detection (pair-fxsv.3, pair-4z7g.27, pair-4z7g.26).
- **Crews** - the commit and the push attach to the session's ticket; a cable no longer makes a crew, membership comes from enrolment only; a finished crew has no lead; a reading at another session's epoch is refused (no ghost conversation); a session outside any crew shows only its current work; an "audit before commit" instruction is no longer taken for an audit request; satellite alert, sound and composer follow enrolled members; a model used between two snapshots stays in the summary.
- **CLI** - under `--json`, delivery lines of a push go to stderr (`crew pause`, `journal --push`); stale pending reading of `session open` removed.
- **Terminal** - guard on `term` after the tmux rebound at unmount, visible feedback when session creation is refused from the + menu, crew panel re-read at close, `terminalDetached` declared before `canShowWorkspace`, crew title truncated only when short of room.
- **Docs and CLI examples** - generic examples instead of another project (pair-78ej).
- **Dev tooling** (not in the public changelog) - crew demo script and screenshot helpers (`demo-crew.py`, `_capture_utils.py`, showcase list), screenshot copy handles the `-latest` suffix (pair-4z7g.25), scenario script for crews in the dev app (pair-fxsv.15).

## [0.50.0] - 2026-11-10

### Features
- **Project files view** - a central Files view (button after the list button) browses the project: virtualized collapsible tree following the disk (Rust watcher, `.pair` shown), filter field, quick open `Cmd/Ctrl+T` with fuzzy search, content search, tabs per project. Viewers for code (CodeMirror 6, multi-cursor, Pug), markdown (inline HTML, anchors, relative images), HTML preview, images, PDF (printable), video, PSD/PSB composite, binary card. Text files can be edited and saved (refused under `.git`), with auto-reload of the open file, a conflict banner when it changes under an edit, and a diff on reload.
- **Crew supervision** - crews read by session id (cost per conversation from entry, frozen total at close, live reading with `pair usage snapshot --live`), work role per session (`pair session open --role`, `pair crew role`, badge in tab and list), project hierarchy with numbered crews, declared epic (`pair journal --crew-epic`) and progress, model per session, tickets sorted in progress / mentioned / closed with a "To do" switch per crew, stopped crews, all-projects scope, orphan crew question (resume or close) at session start, `pair crew start/end/show/list/import/resume`, `--ticket` on an order moves the ticket to in progress and attaches it to the crew.
- **Lead dialogue** - write zone to leads in the Crew tab, pulsing outline while a question is listed, "View ticket" and "Rephrase" buttons on each question (`pair ask --ticket`, `--replaces`), a comma is allowed in an option.
- **Terminal tabs** - hover action box, state band (pin, share, workspace), crew tabs grouped lead first with a shared tint and a "lead" badge, lead pinned once at appearance, a satellite opened by an agent no longer steals focus, height handle above the Terminal title.
- **CLI** - `pair open <id>` opens a ticket in the detail panel, `pair rules`, forced close of a satellite by its lead (`pair session close --force`, `session prune`), `pair hook --install --claude` also writes the prompt reminder and command guard.
- **Embedded skills and scripts** - `/pair-continue-task` becomes the 7th embedded skill, `crew-commit.py`, `crew-stats.py` and `check-memory-size.py` shipped with the app, the crew contract is written to `.pair/crew-contract.md` at project open (single source: the `pair-crew` skill), rules loaded on demand per command.
- **Print** - print a PDF from the preview.

### Bug Fixes
- **Exit and shutdown** - network lock, tmux commands and the goodbye are bounded, closing a direct PTY terminal also kills what its shell launched, the window cross opens a single exit box.
- **Crews** - project paths normalized, a closed or vanished session leaves the crew by id, no more attachment by name, a ticket cited in text no longer joins a crew, "Pushed" requires the push after the closing, satellite registration replayed on an existing cable and model read by name as a fallback.
- **Onboarding** - the Browse card shows at first launch, even with empty stats already loaded.
- **Tracker** - the watcher loop is stopped, stale remote sessions purged at startup.
- **Build** - `nuxt generate` and `vue-tsc` without warnings, `vue-router` aligned with Nuxt 4.6.4.

## [0.48.0] - 2026-11-05

### Features
- **Crew mode** - a lead session drives satellites cabled to it (`/pair-crew`, offered when a ticket is launched with `/pair-run-issue`). The lead's questions and reports stay beside its chat (`/pair-crew-panel`, "Crew names" setting exposed by `whoami --json`).
- **Crew progress view** - one block per crew (lead deduced from the cables), a row per live session with what it is working on (the short title the lead gave, the last request), its API-equivalent cost and a crew total, then the crew's tickets in one collapsible list, newest first, with first-activity time and dated steps: plan, in progress, audited (with the audit cycle), committed, closed, pushed ("pushed" is recorded at push time). Click a session to select its tab, a ticket to open it. Tickets are tied to the lead by NAME in the journal, closed and pushed ones included (greyed) while the lead has a section.
- **Stopped crews hidden by default** - a crew whose lead is gone keeps a greyed section for 30 days (journal window), shown by the "Show stopped crews (N)" checkbox, remembered. A live session, lead or satellite, never produces a stopped section under its own name.
- **`pair ask`** - any agent asks the person a question; the Questions zone of the project (one per project, not a module per cell) shows where it comes from and its context, `AskUserQuestion` is intercepted, a small cross closes a question unanswered, `pair journal --resolve --answer` keeps the reply.
- **Read receipt for pushed messages** - `deposited` becomes read / refused; a message is deleted only after delivery, a refusal no longer loses it; an abandoned message is kept and resubmitted; a pushed message keeps its recipient.
- **Attention frame only for a real request** - no red frame on tabs or in the sessions list at rest, none on crew satellites; one attention channel. End-of-turn sound muted for the crew.
- **`pair session open --model`** - picks Claude's model, shown in `session list` and `cable list`.
- **`agent_session` in the journal** on create, close, status and comment; session cost (`--session-total`, snapshot) and message id in the envelope of `pair usage`.
- **CLI and sessions** - near-miss project names are suggested, `pair` climbs to the project root from a subfolder, `--auto-open` on its own project opens a sibling session, clicking a project selects its first session, projects follow the project list order.
- **Guards** - `pair` without `-C` outside a project is refused, a stale `index.lock` is cleaned up, quoted text no longer neutralizes the filter.

### Bug Fixes
- **`pair dep add`** records "blocker blocks id".
- **Idle prompt** of Claude Code no longer sets the session to waiting; a mute "working" session falls to sleeping after 15 min.
- **Identity** - tmux tiers only serve the tmux server of the CLI's channel; `auto_commit` / `auto_push` carry the PaiR id.
- **Attachments** - the ticket sheet refreshes when its attachments change.
- **Storage** - session events and states are persisted less often.
- **Nestor** - the share mount is retried when busy.

## [0.47.0] - 2026-10-14

### Features
- **Distinct sounds for incoming messages** - a direct message received and a cable message awaiting acceptance each play their own sound, set in Settings > Notifications (defaults: Pop and Knock knock, Off available). Three new sounds (Pop, Chimes, Knock knock), also offered for AI alerts, project sounds and the Pomodoro. Global mute and volume apply.
- **Project logo or emoji** - a PNG/JPG logo (converted to `.pair/logo.webp`, 512 px max) or an emoji in `config.yaml`, shown in the project list, Sessions groups, the graph, terminal tabs and pane headers.
- **Forward a ticket by DM** - the Forward button attaches the full ticket (comments, attachments optional) to a Messaging draft; the recipient imports it into the selected project as a new ticket, origin noted at the top of the description. The draft survives tab changes.
- **Per-terminal zoom** - a terminal follows the app zoom by default and can be enlarged on its own: - % + buttons in the hover badge, ⌘+ / ⌘- / ⌘0. Kept per session, forgotten when the tab closes.
- **Quit warns about lost sessions** - the quit dialog counts the PTY sessions that will die with the app and can close the app's own tmux server (never the other channel's), switch off at each opening. Menu/close button and Rust event now share one QuitDialog, translated.
- **Print an image fitted to the page** - on macOS, orientation and printable area come from NSPrintInfo (WebKit ignores `@page { size }`).
- **Cable initiator only auto-accepts replies** - the session that writes first on a cable auto-accepts only replies to its own messages (`in_reply_to`, consumed at the first reply); any other message from a remote session waits for approval, so it can no longer drive the session. The role is fixed at the first exchange.
- **Mistral Vibe hook adapter (not yet active)** - `pair hook --vibe` translates Vibe hooks into `vibe:*` events, `--install --vibe` writes `hooks.toml`, Vibe sessions get the Mistral logo. Vibe ignores hooks of an unapproved project: only `--global` works for now.

### Bug Fixes
- **Global notification sound ignored** - the chosen sound was read raw while stored as JSON, so the bell always played. "Default" now previews the global sound (click and volume slider); Off / Default buttons are translated.
- **External session taken for the PaiR session** - the project-level identity fallback now requires a PaiR parent when the process chain is readable: a session launched in iTerm or an external herdr no longer blinks the PaiR session badges or writes its ticket there.
- **Terminal selection off when the window is zoomed** - the CSS zoom skewed xterm.js mouse-to-cell mapping; the container is counter-zoomed and the font follows the zoom.
- **pair-message level carried the targets on PTY** - `deliver_journal_push` split the meta at the first `|`; it now goes through `parse_push_type`.
- **Same prefix for two folders differing by case** - the second one gets a `-2` suffix; removing a project from the app also forgets it in the catalog read by `pair catalog`.

## [0.46.0] - 2026-10-05

### Features
- **Native message delivery to Claude Code** - in a session opened by PaiR, Claude Code (2.1.286+) receives cross-session messages directly in its conversation instead of keystrokes: read mid-turn at the next step, an idle session wakes up on its own, line breaks kept. The `pair` plugin is embedded in the app, deployed at boot to `~/.pair/mods[-dev]/` and declared to each session through `CLAUDE_CODE_PLUGIN_DIRS`; it runs `pair inbox --follow`. Claude Code only: other agents (Codex, herdr...) and older Claude Code keep the terminal delivery, unchanged; without a live receiver, delivery falls back to it. Keystrokes (Play button, remote control, peer command proposals) always go to the terminal. End-to-end test: `scripts/test-inbox-e2e.py`.
- **Native messaging tools in Claude Code** - the same plugin (renamed `pair`) gives Claude `mcp__pair__send_message`, `mcp__pair__reply` and `mcp__pair__list_sessions`: they run `pair journal --push` / `pair session list` through an argv (no shell, so no refused compound command), with the level and recipient required by the schema. Claude Code only: other agents keep the `pair` CLI, which these tools call.
- **`pair whoami` knows the current ticket and the app language** - `--json` adds `issue` (`id`, `title`, `status` of the ticket the session last put in progress, now kept by the CLI) and `locale`. Available to every agent.
- **Status band in Claude Code** - off by default, turned on in Settings > Terminal; the `pair` plugin then shows one dim line above the prompt: session, current ticket, cabled sessions, last message received, in the app language. Claude Code only: other agents read the same facts with `pair whoami` and `pair cable list`.
- **API-equivalent cost per ticket** - `pair close` adds a comment with what the ticket cost at API prices (a reference value, not a bill), in the app language. `pair usage add` records a turn against the session's ticket in progress, `pair usage show <id>` gives the total; PaiR keeps no price table, the cost is the agent's own figure. In Claude Code, the `pair` plugin records every turn with Claude Code's status-line cost. Other agents can report theirs with `pair usage add`.
- **PaiR guards** - before an agent runs it, a code `git push` is blocked while the `.pair` tracker has unpushed commits (migrated mode), a `git commit` including `.pair/` files is blocked, and `pair notify` gets a reminder that it does not reach other sessions. `pair guard bash` gives the decision to any agent; in Claude Code, the `pair` plugin applies it by itself (it only calls the CLI for commands a guard can concern).
- **Direct messages with attachments** - a DM can carry images (pasted, dropped or picked, re-encoded to WebP, 4 per message, with a viewer) and Markdown or PDF documents, opened in the existing viewers. Copying a bubble keeps its images when pasted back in the composer; the image, Markdown and PDF viewers have a copy button to attach the file to a DM. An older peer receives the text and ignores the attachments.
- **Ephemeral messages** - kept in no history; on arrival it bypasses the filters and goes away at the first action once shown, with its files.
- **DM history and unread state** - DMs are kept in the global catalog (local, never pushed, last 500 reloaded at boot), a toast and a badge announce them, and each message can be marked read or unread. A selection mode deletes messages with their files; search covers every conversation. The top menu filters conversations; the composer has its own recipient picker, several recipients allowed.
- **Network sessions** - a global "Declare on the network" switch (off by default) decides LAN presence on its own, independently of project sharing. A session is exposed from its antenna menu (tab or graph) to chosen peers or all of them. Exposed sessions appear in the Sessions panel, one frame per peer with its LAN cables, and in the CLI: `pair session list`, `pair cable add` and `pair journal --push --to X --peer Y` reach them.
- **Network messages tab** - Messaging has a "Network sessions" tab listing messages passed through a cable, with Inject / Ignore when the handshake is not automatic and a toast on arrival. An envelope flags a network session waiting for a decision on the Sessions panel and the graph. Automatic handshake is shown with a common icon on the graph, the rails and Messaging, and its tooltip names the link.
- **A session shows its current ticket everywhere** - putting a ticket in progress from the prompt attaches it to the session: tab, panel header, Sessions list and graph follow one rule. A network session announcement carries its ticket too.
- **Mermaid diagrams** - ```` ```mermaid ```` blocks render as diagrams in the Markdown reader, comments and release notes; loaded on demand, strict mode, invalid syntax shows the code and the error.
- **Git repository URL in project info** - the Information panel shows the `origin` URL under the local path, HTTPS token masked.

### Bug Fixes
- **A reply reaches its sender every time** - `pair journal --push` without `--to` (and the `mcp__pair__reply` tool) answered the last session that messaged this one only once: the second reply recorded a local journal note and reported nothing. The reply target now stays until the next message or the session closes, and a push with no recipient at all fails with an explicit error instead of writing a note.
- **Network messages arrive tagged** - a message relayed by a LAN cable gets the same `<pair-message>` envelope as a local one, with the peer name, and a reply without `--to` goes back to the remote sender.
- **Network back after sleep** - the watchdog restarts the network when a LAN interface returns, instead of leaving it off. The network nickname is sent even when the open project is not shared.
- **Paste a screenshot in Messaging on Linux** - WebKitGTK does not pass the image in the paste event; the composer reads it from the system clipboard.
- **The project list lives in the catalog** - it was only in the webview storage: the CLI did not see a project added by hand, and the list could be lost when the app was killed.
- **CLI errors instead of silent losses** - `--auto-open` and `pair session open` fail with an error naming the channel when no app listens; a failed push no longer records a journal entry that reads like a sent message.
- **`pair hook --install --claude` adds missing hooks** - a partial install without SessionStart is completed instead of left as is.
- **Toasts that never showed** - the gate decision feedback and the DM toast went through a notifier with no mounted host; they use the app notifications.
- **Removing a project closes its sessions** - the confirmation gives the number of active sessions.
- **Workspace mode keeps the chosen session visible** - picking a session of another project no longer turned the pinned one off.
- **Focus AI Session on Linux and Windows** - the menu was still hidden outside macOS, a leftover of the removed PID-based window focus.

## [0.45.0] - 2026-09-27

### Features
- **Tagged cross-session messages** - a delivered push is wrapped in `<pair-message from="<session>" level="<type>">`, built by one helper for the app and the CLI; the text cannot forge its own envelope. AGENTS.md defines the contract: a request from another session, not from the user; irreversible or outward actions need the user's confirmation.
- **Bounded relaunches in orchestration** - a role whose turn ends without a verdict (Stop hook, then 60 s of silence) is relaunched with a checklist, at most twice per step and never past a human gate, then the supervisor is told (`relaunch_exhausted`). `Limits.max_relaunches` / `relaunch_quiet_secs`; counter in the Orchestration panel.
- **Cross-project relations** - `pair relate <id> <project>:<id>` links a ticket to one of another PaiR project, stored on this side only in `external_dependencies` and kept apart from blockers. `pair show` lists them with the project and its live session, the issue detail shows them under "Other projects", and AGENTS.md makes them a routing hint (ask that project's session). Blocking or misordered directional relations across projects are refused.
- **Closing overlay** - a "Closing PaiR..." veil while the app shuts down.

### Fixes
- Faster shutdown: network goodbyes go out in parallel, and only to live peers.
- In dev, the app no longer copies the stale sidecar over the debug CLI on each rebuild (`externalBin` emptied in `tauri.dev.conf.json`).

## [0.44.0] - 2026-09-26

### Features
- **Split layouts** - the split terminal offers three layouts: automatic grid, columns or rows. The layout button shows as soon as the view holds two sessions, and sits after the "+" button with the size reset.
- **Dev and prod side by side** - the dev app has its own identity (`com.pair.app.dev`, "PaiR Dev" window, DEV MODE badge) and its own data, tmux server (`-L pair-dev`), herdr session, CLI socket (`pair-dev.sock`), pane map and network port (65032). Sessions it opens carry `PAIR_CHANNEL=dev` and `PAIR_CLI`, and any `pair` run inside them hands over to the dev CLI. A project open in both apps keeps separate orchestration logs and sandbox outboxes per channel.
- **Codex identity per tab** - since Codex 0.157 every `codex` joins one shared app-server daemon whose commands keep the first tab's `PAIR_TERMINAL`. AGENTS.md and the hooks guide document a `codex()` shell function that pins each tab's identity on its Codex session.
- **Demo and capture tooling** - scenario runs keep no trace unless asked (`--record`, `--capture`, `--release`); new scenario commands `set-dev-badge` and `window-maximize` (done by the app, no macOS Accessibility needed); 30 s recording segments so a take ends right after the staging.

### Fixes
- Files PaiR deploys in `.pair/` (AGENTS.md, `.gitignore`, skills, scripts) carry a `pair-template` version stamp: an older binary no longer rewrites a newer one, so two PaiR versions on one project stop undoing each other.
- The terminal view buttons (layout, size reset) are vertically aligned with the "+" button.
- Clickable session rows in the Sessions list show an outline.
- Scenario typing (`terminal-type`) also works in PTY sessions, not only tmux.
- New schema migrations must stay additive: `pair.db` is shared by binaries of different versions (rule documented in `db.rs`).

## [0.43.0] - 2026-09-24

### Features
- **Session type of your choice** - Settings pick a default session type (Ask, PTY, tmux, herdr) that only applies to the next sessions: changing it no longer closes open ones. The "+" menu and Play offer the runtimes that are available; orchestration teams can run in PTY.
- **Sessions list by project** - the sidebar Sessions list groups sessions in one frame per project and drops the repeated project name from each row. Cables between sessions move to the right of the list.
- **Opening order kept** - sessions now carry their opening time (tmux keeps its own across restarts), so tabs and the Sessions list come back in the order they were opened, not by name.
- **Orchestration at a glance** - each role (supervisor, coder, review) shows a state pictogram in the Sessions list and on its tab: in progress, delivered or passed, review failed with its round count, gate waiting for your decision, merged, aborted. Role badges are neon-coloured and equal-width.
- **Orchestration tabs grouped** - the tabs of one orchestration sit in a tinted frame labelled with the ticket, each tab showing only its role. Role sessions are pinned side by side when they open, and a finished orchestration keeps its grouped team after a restart while its sessions are open.
- **Pane badge and ticket button** - every displayed terminal has a thin bar with the session name (or role) and its runtime, plus a button that opens the session's ticket in the detail panel, switching project if needed.
- **Lighter terminal bar** - the AI activity dot sits on the tabs, the always-on purple dot and blinking Claude badge are gone, tmux no longer has a header badge and herdr's only shows when a herdr session exists.
- **LAN sharing** - among an orchestration's roles, only the supervisor can be exposed on the network.
- **Orchestration sandbox and diagram** - a replayable sandbox script to test orchestrations, and an SVG diagram of an orchestration's flow in the in-app docs.

### Fixes
- **Merge gate** - more reliable gate and delivery to the supervisor, a gate on another project, exact cycle counters and per-role verdicts, one message per session and per cycle, quoted text no longer trips the enforcement hook.
- **Unsubmitted messages** - an orchestration message that lands in an agent's input without being submitted (Enter taken for a line break under load) is detected through the agent's prompt hook and its Enter re-sent.
- **Ghost sessions** - a session closed together with others no longer stays listed.
- **Expanded lists** - the expanded state of the Sessions and Favorites lists survives a reload.
- **Terminal remount** - a terminal unmounted while loading no longer throws nor leaks its output listener.

## [0.42.1] - 2026-09-23

### Fixes
- **Quitting no longer hangs** - with a terminal session open, quitting froze the app on a spinning wheel (lock re-entered while closing sessions, since v0.40.0).
- **Terminal sessions on macOS** - PTY sessions (the default runtime) have a controlling terminal again: the first prompt is drawn at the right width, panel resizes are applied and Ctrl+C reaches the running program (broken since v0.39.0). The macOS installers of 0.42.1 were rebuilt with this fix.
- **Play button** - the command is written in one block instead of being typed character by character.
- **Unsigned app notes** - the update window no longer asks to rerun `xattr` after every update, and the Getting Started page gains an Installation section: first launch, local network access after each update on macOS 27, SmartScreen on Windows.

## [0.42.0] - 2026-09-23

### Features
- **In-app documentation reworked** - a new **Multi-agent orchestration** page (team, steps, merge validation, why PaiR orchestrates rather than the agent's own sub-agents); **Communicating with AI agents** now gathers both directions (CLI, hooks, cables between sessions, asking in natural language); **Working with AI** describes writing issues by hand or by voice, attachments as working material and the shipped slash commands; **Getting started** presents the second brain, the seven issue types, the journal and the first settings. Pages are ordered along the reader's path.
- **Orchestration panel translated** - engine states (implementation, review, finalisation, ready for merge, merge) and the gate are shown in the interface language; in French the gate reads "Validation de la fusion".

### Fixes
- **Help table of contents** - clicking an entry selects it like the arrow keys do, the selection no longer lingers across pages, and clicking a page lands on its first sub-section.
- **Documentation accuracy** - removed statements that no longer held (status pie chart, editor-based session tracking, drag-to-cable gesture, tombstone on close), priorities go up to P4, keyboard shortcuts note the Ctrl equivalent on Windows and Linux.
- **No references to other projects** - examples, test fixtures and the embedded AGENTS.md and skills use generic names.

## [0.40.0] - 2026-09-23

### Features
- **Agents beyond Claude Code** - a shared file-bus channel lets sandboxed agents (Codex first) message other sessions when the socket is out of reach, with honest delivery acks. Codex activity is observed through its own hooks (`pair hook`, `.codex/hooks.json` merged, never overwritten) and routed into the session state machine.
- **Security hardening** - peer certificates are pinned on the validated fingerprint and a handshake can no longer change a remembered one; failed peer authentications are bounded per source address; updates are checked for host and integrity (published SHA256 sums) before install; the IPC socket and its folder are reserved to their owner; every message injected into a terminal session is sanitized, and multi-line command proposals are refused.
- **Copy the tmux attach command** from a session badge.
- **Stricter CLI** - `--status`, `--type` and `--priority` are validated against the app's own lists, so an invalid value is refused instead of being stored and silently shown as `open`.
- **Orchestration** - role prompts in English and models referenced by alias, so the roles follow the latest Claude models.
- **Single router to sessions** - every message to a session goes through one transport path.

### Changes
- **Beads compatibility and the legacy tracker mode are removed** - the tracker always lives on its orphan branch in `.pair/`. To import a Beads project, use a release up to v0.39.
- **External terminal sessions are no longer tracked** - PaiR follows the sessions it runs itself (its built-in PTY terminals, tmux, herdr); the per-process registry of Claude sessions in external terminals and editors is gone.
- **Refactoring** - the network subsystem and `bin/pair.rs` are split into modules, `index.vue` is broken down into composables and components, and `vue-tsc` reports zero errors (three latent bugs fixed on the way).

### Fixes
- **Session states** - "your turn" and "the agent is blocked" are now distinct, the waiting state is red again, AI activity is readable and ghost sessions stop.
- **Network** - typing indicators left unanswered expire, an auto-accepted pairing leaves no clickable prompt behind, and the stop channel is set atomically.
- **The `pair` CLI now installs a logger** - its `log::` calls were silently dropped.
- **Attachments** - paths are compared by components and file operations run on the canonical path the guard computed.

## [0.39.0] - 2026-09-17

### Features
- **Multi-agent orchestration (experimental)** - still under active design and not guaranteed to work end to end yet: the concept is in place, the reliability is not proven. Treat it as a preview, not a production feature. A single issue can be worked by a team of Claude sessions that hand off to each other automatically. A Rust engine drives a deterministic state machine with per-role permission enforcement, running a coder / review / supervisor / finalizer cycle. You keep one human gate: the merge is a green light you approve or reject, guarded against bypass. The reviewer anchors its verdict on an executed `/audit` (not just a read), routing auto-advances on pass/fail, and a watchdog escalates a stalled or dead role to the PM. Model and effort are configurable per role (token lever). Driven from the CLI (`pair orchestrate start/stop/advance/gate/verdict/status`) with an observable control panel and the graph to watch it live. Orchestrations resume at boot and support pause/resume. Ships with the ticketing/audit skills embedded so roles can create, run and close issues.
- **Named sessions with real cabling** - `pair session open/close/kill/list` opens, wires and tears down sessions cleanly. `--auto-open` cables the emitter to the session it opens, so a pushed message can start an agent and route its reply back.
- **PTY sessions are enumerable and cablable** - terminal (PTY) sessions now appear in the session registry and can be cabled like any other session.
- **Parallel terminal runtime choice** - pick the runtime for a session, and the terminal PTY inherits the app's network grant so LAN access works from within it.
- **Peer-to-peer direct messages** - DM between peers, with the DM tab hidden when there is no peer to talk to.
- **macOS local-network permission declaration** - the app now ships an `NSLocalNetworkUsageDescription` and a Bonjour `_pair._tcp` service declaration, so macOS shows a clear one-time local-network permission prompt (peer discovery, LAN sync, reaching project servers) instead of silently failing under Local Network Privacy.

### Fixes
- **No longer requests camera/microphone permission on Linux** - the `devicechange` listener that recovers from a dead audio sink is now macOS-only, so WebKitGTK no longer raises a camera prompt just for subscribing to it (GitHub #5).
- **Cable mutations reflected in the graph** - a cable created or removed app-side now updates the graph immediately.
- **Deterministic auto-open cabling** - the auto-open path no longer fails silently to cable the emitter to the opened session.
- **Fullscreen terminal content restored on reload** - reopening a fullscreen terminal after a reload keeps its content instead of coming back empty.
- **CLI install falls back to `~/.local/bin`** - when `/usr/local/bin` is not writable, the `pair` CLI installs to `~/.local/bin` instead of failing.
- **Session close refreshes the sidebar** - closing a session from the CLI now refreshes the sidebar immediately.

## [0.36.0] - 2026-08-19

### Features
- **Connection rails in the Sessions list** - the sidebar SESSIONS section now draws a colored rail between cabled sessions, so you see which sessions are wired together without opening the graph. Rails are grouped and colored per origin (the same stable color as the graph's cables, shared via `originColorMap`), the initiator end is a dot and the receiver end an arrow, and a rail animates green while a message travels the cable.

### Fixes
- **Cables no longer wiped on a window refresh** - the cable reconcile ran in the graph's `onMounted` before the terminal sessions were restored, so a refresh saw an empty live set and dropped every cable from the catalog. `reconcile` now bails on an empty live set and runs once from `index.vue` after the restore completes, with the true full live set.
- **Graph edges stay anchored at any zoom** - the graph container is kept out of the app zoom factor (counter-zoom), so cable/binding edges anchor on their session handles instead of drifting when the app zoom isn't 100%. Cable edges also route around vertically-stacked projects with a distinct tower curve instead of crossing the node.
- **Projects and Favorites collapse independently** - the Projects section reused the Favorites collapse key, so folding one folded the other in both directions. Projects now has its own `projectsCollapsed` key.
- **`pair cable list --json` exposes the cable initiator** - the CLI JSON omitted `initiator` (and the project paths / `createdAt`) while the catalog and the app already had them; the output now matches the full cable shape.

## [0.35.0] - 2026-08-14

### Features
- **Unified agent attention across list, graph and terminal** - a session waiting for you now surfaces the same attention signal everywhere: the session list, the orchestration graph node, and the terminal tab share one state instead of each computing its own.

### Fixes
- **`pair` CLI now resolves in the terminal on Windows** - after install, the `pair` command is found both in PaiR's embedded terminal and in external shells. The sidecar was silently found only by the app itself (it sits next to the app binary, which Windows searches first), so the boot repair skipped copying the CLI to the PATH location terminals actually look in.
- **Clearer graph readability** - improved node and text contrast in the graph view, and session nodes now visually distinguish their inserts from their outgoing links.

## [0.34.0] - 2026-08-13

### Features
- **Auto-open a session on an empty project** - `pair journal --push --to <project> --auto-open` creates a session in a project that has none, launches Claude and delivers the message as its opening prompt. The session is created through PaiR (not a raw tmux session) so it registers and becomes routable, and a reply target is stashed so the new agent's answer returns to the opener. Explicit flag on purpose: starting an agent is never a silent side effect of a plain push.
- **`pair whoami`** - print the current session identity (id, name, project, runtime) in one call, with `--json` for scripts. Resolves even when the shell exposes neither `PAIR_TERMINAL` nor `$TMUX` (an agent's Bash tool) by matching the process ancestors against tmux pane pids.
- **Remote-session cabling parity** - cable to LAN peer sessions with the same drag gesture as local ones. A cable to a peer that is offline stays visible in a degraded state (dimmed container, grey antenna, dashed edge) instead of disappearing, and becomes live again when the peer returns.
- **Constrained-height Sessions panel** - the cross-project Sessions list gets the same constrained-height + expand toggle as the other sidebar lists (Projects, Favorites, Recent).

### Fixes
- **Session-to-session replies target the exact sender** - the delivered message is labelled with its emitter session (`[<session> · <type>]`), and a bare `pair journal --push` reply returns only to the session that messaged you, never fanning out to the other sessions of its project.
- **Reliable Enter on injected messages** - the submit keystroke (`\r`) is now sent as a distinct event after a short delay across all injection paths (tmux, PTY, peer), so a message pushed to another session is validated instead of left sitting unsubmitted in a paste-aware TUI.
- **Perceptible round-trip animation** - a reply arriving right after the outbound message now animates back distinctly on the cable, each direction held a minimum time instead of an imperceptible mid-loop flip.
- **Favorites section keeps its collapsed state** across relaunches - its collapse key was per-project while registered global, so it was wiped on every boot and reopened each launch.

## [0.33.0] - 2026-08-11

### Features
- **Session-to-session cables** - A cable wires two local agent sessions together, across projects, and message routing (`pair journal --push --to`) follows the cables instead of project associations. In the graph a cable is a single edge from the initiator to its destination (blue at rest), and each delivered message animates it green in the direction it travelled (forward from the initiator, reversed for the answer). Cabled on the fly when you name a recipient that isn't wired yet; drag two sessions together in the graph or use `pair cable add/rm/list`.
- **herdr runtime** - Per-session runtime choice via `RuntimeMode` (pty | tmux | herdr). herdr is a single global multiplexed session shown as one tab in every project, restored at boot, with hook identity resolution and inbound/outbound semantic bridges so PaiR observes the agents running in it.
- **Workspace display pins** - A second layer over workspace membership: pin which workspace sessions show in the split view (`workspaceDisplayPins`), so a large multi-project workspace stays manageable. The tab pin is mode-aware (project vs workspace); the graph shows no display pin.
- **Resizable split panes + maximize mode** - Per-project and per-workspace pane widths, and a maximized terminal mode.
- **Cross-project Sessions panel + footer KPIs** - New Sessions section in the left panel across projects; KPI counters moved to the footer.
- **AI events filtering** - Filter the AI panel by session with a per-tab badge.
- **Graph grid snapping** - Nodes snap to a 16px grid on drag (`snap-to-grid`).
- **Journal merged view follows the workspace** - The merged journal view now follows the projects present in the workspace instead of catalog associations.

### Changes
- **Project associations removed** - The project-to-project association concept (UI, `catalog.rs` API, `pair associate/dissociate/associations` CLI, docs) is retired; its only functional role (message routing) is served by cables. The hook context injection (`inject_journal_context`) now reads the journals of cabled projects.
- **`PAIR_LINKED` / session-linking removed** - Dead since delivery moved to cables; the whole linked-session mechanism (env sync, `.pair/.linked-sessions`, link buttons) is gone. Workspace pinning is a pure display choice.

## [0.32.0] - 2026-07-09

### Features
- **LAN peer collaboration** - Pair PaiR with teammates on the same local network and see who is working on what in real time. Discovery works across macOS, Linux and Windows, including Docker, OrbStack and VPN setups.
- **Peer messaging** - Chat with all paired peers at once (broadcast) or in dedicated 1-to-1 conversations. Send a message, a snippet or a command straight into a teammate's terminal session, with manual or automatic accept.
- **Session linking** - Connect your terminal sessions to your peers' through a visual graph; links replay automatically on reconnect.
- **Live session states** - The panel shows each session's real state (running, waiting, blocked), with a notification sound when a session is waiting for you.
- **Inline images in markdown previews** - Embedded images now render directly in the preview, with per-image zoom and pan.
- **External blockers** - Mark an issue as blocked by an external reference (e.g. Redmine) and follow the link directly.
- **Settings redesign** - Configuration dialogs are grouped by domain and load on demand.
- **`pair update --branch`** - Reassign an issue's branch from the CLI without recreating it.

### Fixes
- **Windows** - Fixed hundreds of console windows opening on project init.
- **Linux** - Fixed accented character input in the built-in terminal.
- **Workspace terminal** - Associated projects group correctly, including names with underscores.
- **Migration & network** - More robust worktree cleanup, reconnection and state convergence.

## [0.26.0] - 2026-05-04

### Features
- **Tracker branch configurable per project** - Branch name is no longer hardcoded to `pair-tracker`; users can pick a custom name at init or rename it later from Settings (with assisted rename across worktree + remote)
- **Tracker user combobox in Settings** - User combobox with auto-resolution of git author / `.pair` journal authors
- **Auto onboarding for new contributors** - First-time contributors on a migrated project get the tracker branch + worktree set up automatically without manual steps

### Fixes
- **Cascade close guard** - Closing an issue with unfinished children now prompts before cascading; prevents accidental mass-close of an epic's open children (pair-a5og)

## [0.25.0] - 2026-04-29

### Features
- **Tracker on a dedicated branch** - `.pair/` migrated from per-branch versioning to a worktree of an orphan `pair-tracker` branch. Tickets persist across `git checkout` and no longer appear in code-branch `git status`. One-click in-app migration with backup tag for rollback. Cross-branch divergence detection merges tickets scattered across legacy branches into the orphan during migration. Auto-trigger dialog at project switch when legacy state is detected
- **Branch filter & column** - New `branch` column in IssueTable (visible by default, after favorite). New BranchFilterDropdown with 3-tier layout: "Current branch [HEAD]" pseudo-entry mapping to `@head` sentinel that follows `git checkout` automatically, alphabetic by-name pins. Backend `.git/HEAD` watcher emits `git-head-changed` for live UI sync
- **"Track issues in git" toggle at init** - Opt-out of git versioning for tickets; the toggle conditions whether `pair-tracker` is created at all
- **Workflow rule update** - On migrated projects, the legacy "two separate commits" rule (code + `.pair/`) becomes "two separate pushes": `git push` then `git -C .pair push`. Auto-deployed to every PaiR-managed project via `.pair/AGENTS.md`

### Fixes
- **Dashboard Last Edit** - Consistent cross-project ordering
- **Orchestration** - Internal session flash propagates correctly to SessionNode
- **Update Download & Quit** - Uses `destroy()` to bypass the quit-confirmation dialog
- **Tracker migration** - Multiple hardenings: SQLite cache rebuilt from JSONL post-migration, tombstones excluded from issue count, untracked files no longer block working-tree-clean check, Engine cache invalidated after migration/rollback, porcelain leading byte preserved, `.pair/.gitignore` self-healed at every Engine open
- **Migration on fresh repo** - `git symbolic-ref --short HEAD` resolves the branch even on a 0-commit repo; backup tag silently skipped when there's nothing to roll back to
- **Filters legacy schema** - `useFilters` now re-normalizes `FilterState` on every project switch, fixing a silent throw when projects had a stored `filters` predating later fields (e.g. `branch === undefined`)

## [0.24.0] - 2026-04-21

### Features
- **Paused status** - New `paused` status in the issue workflow for work temporarily set aside
- **Search field highlight** - Populated search inputs now stand out with a neon yellow style
- **Table scrollToIssue** - Programmatic navigation to any issue, with automatic section expand, page pagination, and parent epic unfold
- **Workspace orchestration coverage** - Workspace mode graph now includes projects associated with workspace-pinned projects, even when those associates have no pinned session (bidirectional)
- **Release scripts** - Auto-detect `CLAUDECODE` to trim verbose output during release workflows

### Fixes
- **Search reliability** - `external_ref` is now indexed in FTS5; silent search errors are surfaced
- **Preview sidebar** - Sidebar stays open when navigating to a closed child issue
- **Terminal detach** - Cross-window sync for active tab, workspace mode, and current project between main app and detached terminal panels. Single-location invariant: the internal section hides whenever any terminal is detached, and clicking the internal header re-attaches unconditionally. AI notifications and focus actions target the detached window when present. Detached header now surfaces tmux/Claude status badges

## [0.23.0] - 2026-04-12

### Features
- **Orchestration view** - New graphical canvas (VueFlow) showing projects and their terminal sessions as interactive nodes with puzzle-piece connectors for cross-session communication
- **Bidirectional session sync** - Clicking a session in the graph focuses the terminal tab (and switches project); clicking a terminal tab highlights the session in the graph. Powered by a new `useActiveSession` global store
- **Workspace mode in graph** - When workspace is active, the graph shows all projects with workspace-pinned sessions alongside the current project and associations
- **Cross-session journal push** - Linked tmux sessions can broadcast journal entries to each other, including PTY sessions. Link/unlink events are notified
- **Cross-project favorites** - Star issues from any project; favorites are stored globally in the catalog and displayed in the dashboard
- **Auto-fit graph** - ResizeObserver detects container changes (terminal open/close, sidebar resize) and auto-fits the viewport. Toggle button in bottom-right corner
- **Issue title in graph** - Sessions launched via Play show the issue title below the session name
- **In-app documentation** - New "Orchestration View" section in terminal docs (EN + FR)

### Fixes
- **tmux issue ID persistence** - `PAIR_ISSUE_ID` was never written to tmux env for root issue IDs. Sessions now survive app restarts with their issue association intact
- **Session click cross-project** - Clicking a session in a non-active project now correctly switches both the project and the terminal tab
- **VueFlow fitView timing** - Replaced `nextTick` with `setTimeout(150ms)` for fitView after node changes
- **Handle border masking** - Added missing masking rects on source handles that caused border bleed
- **Edge z-index** - Edges now render above project nodes instead of being hidden behind backgrounds
- **Session badge count** - Corrected session badge count and cleanup logic

## [0.22.1] - 2026-04-10

### Fixes
- **Read-only directory handling** - FolderPicker now detects write permissions and adapts the UI: on read-only directories, clicking "Init as PaiR" opens a terminal with `pair init` pre-filled instead of failing silently
- **Real error messages** - Tauri invoke errors now display the actual error message instead of a generic "Failed to initialize tracker"
- **Catalog registration on init** - `tracker_init` (app) now calls `catalog::auto_register` like the CLI does, ensuring the project appears in the global catalog
- **CLI path resolution** - Fixed CLI subprocess path resolution in production app (sidecar + extended PATH)

## [0.22.0] - 2026-04-07

### Features
- **Video demo on website** - Interactive demo player on the landing page: play/pause/stop overlay on the screenshot, theme-aware (dark/light), auto-returns to image on end or theme/locale change
- **CLI as single source of truth** - All mutations (status changes, attachments, issue creation) now route through the CLI, ensuring consistent journal tracking and push notifications
- **Enriched journal** - Journal now tracks `status_changed`, `attachment_added`, and `attachment_removed` events in addition to issue creation/closing
- **Pagination indicator** - Dashboard shows a visible count of displayed vs total issues above the table, with critical issues always visible regardless of pagination

### Fixes
- **Dashboard refresh on CLI mutations** - Status changes and attachments from CLI/agents now trigger immediate dashboard refresh
- **Screenshot automation** - Tmux sessions are cleaned before capture to prevent stale session badges

### Automation
- **Video capture system** - New `capture-video.py` script with scenario-based recording, journal polling for timing, variable interpolation (`--var theme=light`), pre-layout setup, and automatic speed-up (`--speed 2`)
- **Remote control commands** - Added `terminal-type`, `terminal-close`, `terminal-switch`, `journal-open/close`, `pomodoro-open/start/reset`, `toast-dismiss-all` for screenshot and video automation

## [0.21.5] - 2026-04-06

### Features
- **Last Edit section** - New collapsible section showing the 10 most recently modified issues. Populated automatically from journal entries and live push events (create, close, update, comment)

### Fixes
- **Dashboard push event tracking** - Issue create/update events from CLI and agents now correctly trigger a poll refresh and appear in Last Edit
- **Cross-platform paths** - Replaced hardcoded `$HOME` paths with `dirs::` crate for proper cross-platform support (Windows, Linux, macOS)
- **Terminal auto-start default** - Auto-start is now disabled by default for new users, preventing unexpected Claude launches
- **Terminal multi-tab race condition** - Replaced singleton callbacks (shellReadyResolve, claudeReadyResolve, pendingCommand) with per-session Maps, fixing race conditions when launching multiple terminal tabs rapidly

## [0.21.3] - 2026-04-02

### Features
- **Terminal session naming** - Sessions now use the project folder name as prefix (e.g., `MyProject 1`, `MyProject zsju.2`). Visible in both PaiR tabs and `tmux ls`, making it easy to identify which project a session belongs to - especially useful in workspace mode
- **Hooks auto-journal** - Git commits and session stops are automatically logged to the project journal via Claude Code hooks
- **Journal context injection** - Journal entries are auto-injected as context on Edit/Write tool calls via PreToolUse hooks
- **Journal auto-refresh** - Journal panel refreshes automatically on push events from external agents

### Fixes
- **First keypress lost in tmux** - Removed a stray Escape character sent during tmux initialization that was consumed by the shell, causing the first keystroke to be silently dropped
- **Isolated tmux socket** - PaiR sessions now run on a dedicated tmux socket (`pair`), preventing interference with user's personal tmux sessions
- **Terminal section auto-open** - Terminal panel no longer opens unexpectedly on hot-reload
- **Comments panel visibility** - Comments panel stays visible and resizes correctly in split screen
- **Hook deduplication** - Removed session_stop noise and deduplicated auto_commit journal entries

### Performance
- **Debounced resize** - Terminal resize events are debounced, keydown handlers consolidated, and deep watchers replaced with targeted ones

## [0.20.0] - 2026-03-29

### Features
- **Activity journal** - Every project gets a live activity feed. Issues created, changes made, decisions taken - logged automatically and manually via `pair journal`. Collapsible panel in the footer with scroll-to-bottom, project name header, and auto-export to JSONL
- **Project catalog & associations** - Global project catalog stored in Application Support. Link related projects together via `pair associate` or the app settings. Bidirectional associations with UUID-based catalog
- **Cross-project orchestration** - AI agents automatically read associated projects' journals at session start. Reply-to protocol enables asynchronous agent-to-agent communication across codebases
- **Workspace mode** - Pin terminal sessions from multiple projects side by side. Workspace toggle in terminal header, smart "+" button to attach existing sessions, chain link indicator between associated project tabs
- **Workspace journal view** - Merged chronological view of journal entries from all associated projects in the journal panel
- **Detachable terminal window** - Pop out terminal sessions into independent windows (PTY mode). Per-project geometry persistence, dynamic window title, and proper session sync
- **Epics section** - Dedicated Epics section in the issue table with automatic in-progress status when children are active
- **Full-text search on comments & labels** - FTS5 index now covers comments and labels, not just titles and descriptions
- **Terminal session count badge** - Sidebar shows the number of active terminal sessions per project
- **Storage adapter abstraction** - New storage layer for future migration to centralized catalog-based settings

### Fixes
- **Journal panel** - Entries now display in chronological order (oldest first) with UTC-to-local time conversion
- **Terminal tmux rendering** - Resize-bounce workaround for reliable rendering on project switch
- **Log timestamps** - Application logs now use local timezone instead of UTC
- **Search on poll** - FTS search re-runs on poll instead of silently overwriting results
- **Detached window focus** - AI notifications focus the detached window instead of reopening internally
- **Catalog self-association** - Prevented linking a project to itself

## [0.12.2] - 2026-03-23

### Fixes
- **App freeze on project switch** - Column config watcher (`deep: true`) triggered an infinite reactive loop when switching projects, causing `Maximum recursive updates exceeded`. Replaced with a stable ID-based watcher
- **Thread starvation on startup** - `TRACKER_ENGINES` global mutex blocked all concurrent project access. Replaced with per-project `Arc<Mutex<Engine>>` locking so different projects don't block each other
- **Startup overload** - `initialScan` fired `cliList` for all projects in parallel via `Promise.allSettled`, saturating the Tauri thread pool. Serialized to sequential calls
- **Migration dialog crash** - `useIssues()` was called inside event handlers (`switchWithoutMigration`, `migrate`) instead of at setup level, causing `useI18n` to throw
- **Filter watcher race** - `reloadProjectStorage` updated filters during project switch, triggering a redundant `fetchIssues` call that raced with `doPathChange`. Added `isSwitchingProject` guard

## [0.12.1] - 2026-03-23

### Fixes
- **Play button missing** - Run column now re-syncs when switching projects (no more Cmd+R needed)
- **Shift+Enter in terminal** - Works in both PTY and tmux modes (kitty keyboard protocol + tmux send-keys bypass)
- **Claude Code icons** - MesloLGS NF font loaded for Nerd Font glyphs (no more red rectangles)
- **Accents in tmux** - UTF-8 locale forced on all terminal sessions (LANG/LC_ALL + tmux -u flag)

## [0.12.0] - 2026-03-23

### Features
- **Pomodoro timer** - Built-in timer in the footer bar (heart icon) with work/break cycles, persistent notifications with contextual actions, and a popover with play/pause/stop/skip controls
- **"Start with app" setting** - Optionally auto-launch a Pomodoro cycle when the app starts
- **State persistence** - Timer state survives app refreshes and restarts, resuming where it left off
- **Healthy settings** - New collapsible "Healthy" section in Settings with configurable work/break durations, cycle count, auto-start, and notification sound
- **Website "Takes care of you"** - New feature card combining sound alerts and Pomodoro, hero section mentions developer well-being

### Fixes
- **Vue warnings** - Fixed missing `isDev` in SettingsDialog and missing `rendered` emit in IssueTable
- **Silent notifications** - Added `silent` option to `useNotification` to prevent double sounds when the caller plays its own

### UI
- **Settings uniformization** - All settings sections (Language, Theme, Sound, AI Agent, Terminal, Healthy, Onboarding) now have consistent bordered containers

## [0.11.2] - 2026-03-23

### Fixes
- **"Visit Website" button** - Clicking the button in the Check for Updates dialog caused an unhandled error on all platforms. The shell plugin was missing the `open` scope configuration in `tauri.conf.json`.
- **tmux terminal display** - CLI tools (e.g. Claude Code) rendered degraded ASCII logos inside tmux sessions. Now forces `TERM=xterm-256color` inside tmux for consistent Unicode rendering.

## [0.11.1] - 2026-03-23

### Fixes
- **tmux 3.6+ compatibility** - Terminal tmux mode failed with immediate EOF on systems with tmux 3.6+. The PTY attach command was missing the `TERM` environment variable, causing tmux to refuse the connection.

## [0.11.0] - 2026-03-22

### Features
- **tmux mode** - Persistent terminal sessions that survive app restarts and can be accessed from external terminals (Zed, iTerm, VS Code) via `tmux attach`
- **Issue-named sessions** - tmux sessions are automatically named after the issue ID (e.g., `pair-xein-16` in `tmux ls`)
- **Smart session close** - Detects when a tmux session is attached in another terminal and warns before killing. Switch defaults to "detach only" when session is used elsewhere
- **Auto-close on issue close** - Closing an issue automatically closes its associated terminal session, with persistent toast notification for poll-detected closes
- **Natural language Run prompt** - "Work on bug pair-xein.23: Fix login" instead of generic commands
- **Mode switch confirmation** - Changing terminal mode (PTY ↔ tmux) shows a confirmation when sessions are open
- **Kill switch on tab close** - Toggle to also terminate the tmux session when closing a tab (enabled by default)

### Fixes
- **tmux path resolution** - Apps launched from Finder (not terminal) now correctly find the tmux binary
- **tmux session restore** - Fixed input routing, resize, and status bar on restored sessions
- **tmux prompt detection** - Fixed latency in Claude prompt detection and stale state
- **Split border** - Hidden border in single-tab mode
- **tmux prefix key** - Disabled tmux prefix to avoid conflicts with PaiR shortcuts
- **Active tab persistence** - Active tab is correctly persisted when closing an issue session
- **Windows PTY PATH** - CLI `pair` is now in the PTY shell PATH on Windows
- **Parent validation** - Creating a child issue on a non-existent parent is now rejected

### Docs
- tmux mode documented in in-app help (EN/FR)
- tmux mode mentioned in website features and FAQ
- Issue comments traçability guidelines added to CLAUDE.md

## [0.10.2] - 2026-03-21

### Fixes
- **Windows CLI PATH** - CLI install directory is now automatically added to user PATH on Windows
- **Windows/Linux update dialog** - "Download & Quit" button only shown on macOS; Windows/Linux show "Visit website" instead
- **Linux PATH fix message** - Onboarding PATH instructions now shown on Linux too (was macOS-only)
- **Cross-platform PATH resolution** - `get_extended_path()` now uses correct separator and paths on Windows

## [0.10.1] - 2026-03-21

### Features
- **Windows terminal support** - Terminal now detects and uses PowerShell Core, Windows PowerShell, or cmd.exe automatically
- **Review onboarding** - New button in Settings to review the getting started steps at any time

### Fixes
- **Onboarding scroll on small screens** - Onboarding panel now scrolls properly on low-resolution displays (Windows/small screens)
- **CLI symlink auto-repair** - App automatically repairs broken CLI symlink at startup
- **French locale** - Replaced "issues" with "tickets" throughout French locale for consistency

### Docs
- Windows unsigned app notice on website download page (SmartScreen instructions)
- Updated in-app docs: hooks-setup, sync-conflicts, terminal - clarify Unix socket vs Windows polling
- Updated terminal shortcut to mention Linux/Windows

## [0.10.0] - 2026-03-20

### Features
- **Integrated multi-session terminals** - Run multiple terminal sessions per project with tabbed interface. Launch Claude Code directly from issues, monitor AI agents in real time with visual and sound notifications when they need attention
- **Terminal split view** - Pin tabs to display terminals side by side. Built-in multiplexer experience with per-project persistence
- **AI notification routing** - Internal sessions flash and turn red, external sessions (Zed, Cursor, VS Code) show toast + sound only
- **AI Text Transform** - Transform text in any input field using AI. Smart interpretation: reformulate, translate, summarize. Works with any Claude subscription

### Fixes
- **Markdown zoom** - Zoom now scales all elements (headings, code, tables), not just normal text
- **Dashboard charts** - Charts expanded by default on first launch

### Docs
- New "AI Text Transform" dedicated help page (EN/FR)
- Updated terminal docs (split view, pins, notifications, shortcuts) - EN/FR
- Added terminal section to keyboard shortcuts doc

## [0.9.3] - 2026-03-17

### Features
- **Issue focus borders** - Active issue row highlighted with a visible focus border for better accessibility
- **Project path navigation** - PathSelector now supports keyboard navigation and direct project switching
- **Keyboard shortcuts docs** - Added keyboard shortcuts documentation page (EN/FR)

### Fixes
- **Attachment list refresh** - Attachment list in preview now refreshes correctly on add/delete

### Dependencies
- Updated 15 dependencies (Nuxt, Vue, Tailwind, Vitest, Reka UI, etc.)

## [0.9.2] - 2026-03-16

### Features
- **Panel keyboard shortcuts** - Navigate between panels with `1`/`2`/`3` (+ Numpad, F13/F14/F15), `Escape` closes details preview, `Cmd/Ctrl+R` refreshes issues
- **Mobile auto-focus** - Switching tabs in mobile mode auto-focuses the container for immediate arrow key navigation
- **Focused panel indicator** - Subtle border-top highlight shows which panel is active on desktop
- **Markdown preview refresh** - Refresh button and external change detection for attached markdown files
- **Blocked icon** - Replaced blocked status icon with LockKeyhole padlock for better clarity

### Cleanup
- Internal code cleanup and legacy naming removal

## [0.9.1] - 2026-03-14

### Features
- **Pinned issues in DB** - Pin state moved from localStorage to SQLite, synced via git, visible from CLI and AI agents
- **CLI pin/unpin** - `pair pin <id>`, `pair unpin <id>`, `pair list --pinned`
- **Undo on unpin** - Toast with undo button + Cmd/Ctrl+Z keyboard shortcut (8s window)
- **Notification action buttons** - Toast notifications now support visible action buttons

### Improvements
- **Campaign badge color** - Changed from amber to pink to avoid confusion with P2 priority
- **README rewrite** - Features section restructured into themed subsections

### Cleanup
- **Removed `hooked` status** - Dead status type never used in production, fully removed from types, CSS, i18n, and tests
- **Removed `pinned` status** - Pin is now a boolean flag, not a status value
- **Removed pinned sort modes** - Simplified to updatedAt sort, removed drag-and-drop reorder
- **Updated in-app docs** - Dashboard, CLI reference, and AGENTS.md updated for pin/unpin

## [0.9.0] - 2026-03-13

### Features
- **Resizable comments panel** - Comments split into dedicated resizable panel with source badges
- **Unified zoom controls** - New ZoomControl component, compact header/footer, sound toggle moved to footer
- **Uniformized section buttons** - Consistent collapsible section UI across all table sections
- **Sync integration tests** - Full roundtrip sync test coverage

### Fixes
- **CLI sidecar lookup** - Look for sidecar in exe dir instead of resource dir (GitHub #1)
- **Linux Wayland** - Auto-disable WebKitGTK compositing on Wayland
- **Resync updates in-place** - No longer deletes and recreates issues on resync
- **Sync-repo config** - Fix sync-repo detection without explicit sync-provider
- **Reopen clears closed_at** - Reopening an issue properly clears the closed date

## [0.8.0] - 2026-03-12

### Features
- **GitHub issue sync** - One-way GitHub → PaiR issue synchronization with single-issue resync
- **GitLab provider** - GitLab issue sync support via API, auto-detected from git remote
- **Spec issue type** - Dedicated spec type with its own table section and `pair children` command
- **Comments fullscreen dialog** - Expand comments in a full dialog with search (Cmd+F) and print (Cmd+P)
- **AI session count** - Dashboard shows active AI session count per project
- **Specs dashboard section** - New Specs panel in the project dashboard

### Improvements
- **Issue title in all preview dialogs** - Image, Markdown, PDF, and Comments dialogs now show the issue title in the header
- **Shared search/print utilities** - Extracted duplicated DOM search and print code into reusable modules
- **Search highlight colors** - Blue-themed highlights with proper dark/light mode contrast
- **In-app help** - Documented single-issue resync and spec type

### Fixes
- **Sound alerts persistence** - Fixed sound alerts saving to the wrong project path
- **Dashboard AI column** - Hidden when no AI sessions detected

## [0.7.6] - 2026-03-11

### Fixes
- **App freeze on rapid project switching** - Prevent the app from freezing when switching between projects quickly

## [0.7.5] - 2026-03-11

### Features
- **Attachment downloads** - Download button added to image and PDF preview modals
- **PDF attachments** - Full PDF support with preview, migrated to Tauri asset protocol
- **In-progress badge** - Sidebar project list shows count of in-progress issues

### Fixes
- **Search regression** - Fixed crash when searching (useI18n called outside setup), also resets pagination on search

## [0.7.4] - 2026-03-11

### Features
- **Deferred section** - Issues with "deferred" status now appear in their own collapsible table section, placed after "Ready to Work"

## [0.7.3] - 2026-03-10

### Features
- **Bilingual interface (EN/FR)** - Full i18n support with language switcher, all UI labels and table section headers translated
- **Automated screenshot capture** - Screenshots generated for the website with theme and locale variants (dark/light x en/fr)
- **ConflictDialog visual testing** - Mock conflict dialog for design iteration

### Improvements
- **Website screenshots by locale** - Website now serves screenshots matching the visitor's language and theme
- **Screenshot deployment checks** - Deploy and verify scripts validate all 4 theme/locale combinations

### Fixes
- **Duplicate log entries** - Eliminated redundant log lines in the native logger
- **Table section headers** - Section headers now properly translated in all locales
- **Linux platform info** - Corrected Linux installation instructions in FAQ
- **Git sync safety** - Skip git operations when `.pair` is gitignored

## [0.7.2] - 2026-03-10

### Features
- **User-facing changelog page** - Bilingual (EN/FR) changelog page on the website at `/changelog`, with version badges and grouped features/fixes
- **Scroll spy navigation** - Header nav links highlight based on visible section when scrolling the homepage
- **Website-first approach** - Release notes and changelog now live on the website, no longer synced to GitHub pair-dist

### Improvements
- **Check for updates** - Now uses release body directly instead of fetching CHANGELOG.md from GitHub. "View on GitHub" replaced by "Visit website"
- **Centralized website URL** - `WWW_BASE_URL` from `.env` used as single source of truth across frontend (runtimeConfig) and scripts (changelog_utils.py)
- **Frontend constants** - Added `app/utils/constants.ts` for shared GitHub distribution repo references
- **Release notes generation** - New `scripts/changelog_utils.py` generates user-facing release bodies from `www/app/data/changelog.ts`
- **FAQ updated** - Added "Is PaiR open source?" and "Does PaiR work offline?" questions, reordered logically, clarified AI hooks support and Beads migration

### Cleanup
- Removed CHANGELOG.md from pair-dist sync (SYNC_FILES in sync-releases.py and publish-local.py)
- Removed "All releases available on GitHub" mention from download section
- Removed GitHub link from header navigation (kept in footer)

## [0.7.1] - 2026-03-10

### Features
- **Soft delete by default** - Deleting an issue now archives it (tombstone) instead of permanently removing it. Check "Delete permanently" in the confirmation dialog for hard delete. Dialog wording adapts contextually ("Archive" vs "Delete permanently").

### Documentation
- Updated in-app help docs (issue workflow, issue details) to reflect soft delete as default behavior

## [0.7.0] - 2026-03-09

### Features
- **Embedded help documentation** - 10-page help system accessible via `?` shortcut or Help menu, with table of contents navigation, cross-page search, and print support
- **Clickable AI toast notifications** - Click on an AI notification toast to focus the agent's session window (macOS only)

### Improvements
- **Help viewer UX** - Wider dialog, resizable TOC sidebar, scroll spy, arrow key navigation between pages and sections
- **Hidden internal statuses** - Internal statuses (pinned, hooked) no longer appear in filters and edit form

### Fixes
- **Mute icon zoom** - Mute icon no longer scales disproportionately when zooming the interface
- **Help viewer overflow** - Content no longer overflows on narrow windows
- **Website screenshot** - Website now uses the most recent screenshot by date instead of a version-based path that could break on patch releases

### Documentation
- Why PaiR? - Project philosophy and manifesto
- Getting Started, Dashboard, Issue Details, Issue Workflow
- AI Agent Hooks, Sync & Conflicts, CLI Reference
- Settings (global + per-project), Keyboard Shortcuts

## [0.6.1] - 2026-03-09

### Features
- **AI agent hooks settings** - Configure AI agent hooks (Claude Code, Cursor, Codex) directly from the global settings page

### Fixes
- **Notification sound fallback** - Fall back to global sound preset when a project has no notification config
- **Linux audio crash** - Prevent audio playback error from blocking toast notifications on Linux

## [0.6.0] - 2026-03-09

### Features
- **AI sound notifications** - Per-project sound alerts when AI agents need attention, with 5 sound presets (Bell, Double beep, Rising, Soft chime, Alert), per-project volume override, and global mute toggle in header

### Improvements
- **Centralized localStorage** - All keys managed through `storage-keys.ts` with active registries and automatic cleanup of stale keys
- **Non-destructive storage migration** - `beads:` → `pair:` key migration at boot, old keys preserved for backward compatibility
- **Path normalization** - `hashPath()` now strips trailing slashes, fixing per-project settings mismatches
- **Legacy rename** - `useBeadsPath` → `useCliPath` across the entire codebase
- Cargo cache added to all CI builds (Windows, macOS, Linux)

### Tests
- Added 21 tests for hash normalization, storage key registry, and migration logic

## [0.5.0] - 2026-03-07

### Features
- **Collapsible sections** - Issue list organized into In Progress, Pinned, and Current sections with collapsible headers
- **AI panel: unknown project/agent detection** - Flag events from unrecognized projects or AI agents

### Improvements
- Compact header layout and refined table typography
- Harmonized primary color and simplified neon default theme
- Epic borders restored with child in_progress group promotion
- Centered KPI card content, neutral label badges
- Backend split into command modules for maintainability
- Frontend refactoring: extracted reusable utils, composables, and badge configs
- Linux build script now produces both amd64 and arm64

### Tests
- Added tests for partition helpers, toggle/enrich utilities, and short ID generation

## [0.4.4] - 2026-03-07

### Features
- **Project pinning** - Pin/unpin projects in sidebar, toggle "pinned only" filter to focus on starred projects. Drag-and-drop and sort hidden when filtered
- **AI panel: brand icons** - Per-event SVG icons for Claude, Cursor, Codex, Gemini, Vibe (+ generic fallback)
- **AI panel: project name** - Display project name (last path segment) after AI icon
- **AI panel: Copy button** - Copy filtered events to clipboard as text
- **AI panel: cost & tokens on Stop** - Show total cost and token counts when AI session ends
- **AI panel: tool error detection** - Highlight failed tool calls in red via `tool_error` event type
- **AI panel: tool_use_id via meta** - Pass tool_use_id on all tool events for future duration tracking
- **SubagentStop hook** - Capture agent completion events (`agent_stop` in AI panel)
- **PreCompact hook** - Capture context compaction events (`compact` in AI panel)
- **`--ai-name` flag** - `pair notify --ai-name claude` for testing AI icons without actual AI process

### Improvements
- Throttle activity LED re-renders (200ms) to reduce DOM updates
- Increase AI panel MAX_EVENTS from 200 to 500
- Dual-theme colors for all event types (light + dark mode)
- Zoom support for AI and Debug panels (`.zoomable-panel`)
- Soften verbose event opacity (60% → 80%)
- Expand AI detection: add Gemini and Vibe to PPID chain walker

### Docs
- Add disclaimer section to README
- Clarify non-destructive migration in README
- Add Features section and improve hero layout on website

## [0.4.3] - 2026-03-06

### Features
- Add `pair --version` / `-V` to CLI (clap version flag)

### Fixes
- Fix CLI binary missing execute permission in Linux `.deb` package
- Fix log file path for Linux (`~/.local/share/com.pair.app/logs/pair.log`)
- Rename log file from `beads.log` to `pair.log`
- Fix push socket stale detection (non-blocking connect check)
- Set socket permissions to world-writable so CLI can always connect
- Auto-fix CLI permissions on app startup (Linux `.deb` workaround)

### Docs
- README: add "Why PaiR?" section, mark AI features as experimental (macOS only), update platform availability (Windows coming soon)
- Claude Code hooks: recommend absolute path to `pair` binary on all platforms
- Add Linux-specific note to AGENTS.md template

## [0.4.2] - 2026-03-06

### Docs
- Add `notify` command and Claude Code hooks configuration to AGENTS.md template

## [0.4.1] - 2026-03-06

### Fixes
- Fix stale data when external process (CLI script) modifies the database - invalidate cached SQLite connection on mtime change
- Add `relate`/`unrelate` commands to AGENTS.md template

## [0.4.0] - 2026-03-06

### Features
- **AI session tracking** - Associate AI session PID with projects via push notifications. Walk PPID chain to detect AI CLI (Claude, Cursor, Codex) and editor (Zed, VS Code)
- **Per-project activity LED** - Each project line shows a LED that blinks green on AI notifications (replaces folder icon)
- **Focus AI session window** - Click the focus button or press ⌘⇧F to switch to the editor window where AI is working (uses editor CLI for precise window targeting)
- **AI Events panel** - Renamed from "Claude Events" to "AI Events". Shows AI name badge (claude/cursor/codex) per event. Toggle with ⌘⇧A
- **Keyboard shortcuts** - ⌘⇧A (AI panel), ⌘⇧F (focus AI session) added to app menu
- **Blocked badge** - Visual badge for blocked issues in the issue list
- **README** - Added Features section, merged Background & Compatibility

### Improvements
- AI name (`ai_name`) and editor name (`editor`) fields added to PushEvent for richer notifications
- Focus window uses 3 strategies: editor CLI from notification → detect editor from PID tree → AppleScript fallback
- Session focus button uses neutral gray style (white when project selected)

## [0.3.4] - 2026-03-04

### Features
- **`pair attach` CLI command** - attach files to issues from the command line, with real-time attachment refresh in the app

### Fixes
- Fix toast notification contrast in light theme
- Rename release artifacts + disable unavailable downloads on website

## [0.3.3] - 2026-03-04

### Features
- **Claude Events: native hook integration** - `pair notify --hook <hook_type>` reads JSON from stdin, classifies events (significant vs verbose), and forwards to the app. Replaces the bash/jq bridge script.
- **`pair notify` CLI** - new `--hook` flag for Claude Code hooks, plus existing manual mode (`-t`/`-m`) preserved for backward compatibility
- Self-call detection: Bash commands starting with `pair notify` are automatically skipped to prevent echo loops

### Docs
- Mark `scripts/claude-hook.sh` as legacy (kept as reference)
- Update AGENTS.md with `--hook` mode documentation and simplified Claude Code config

## [0.3.2] - 2026-03-03

### Features
- **Print Markdown** - print button + `Cmd+P` in Markdown preview modal (uses native print dialog via Tauri WebView)
- **Custom relations CLI** - `pair relate <id1> <id2> --type <type>` and `pair unrelate` for non-blocking relations (relates-to, duplicates, supersedes, etc.)
- Custom relations exported/imported in JSONL (`relations` field) - survives sync round-trips

### Fixes
- Fix dynamic window title - add missing `core:window:allow-set-title` permission
- Fix print in Tauri WebView - rewrite from iframe (blocked) to permanent `@media print` styles
- Print page breaks: `break-inside: avoid` on code blocks, tables, headings

### Docs
- Rebrand all docs from Beads to PaiR
- Rewrite README for public distribution + sync automation
- Document `pair relate` / `pair unrelate` in AGENTS.md

## [0.3.1] - 2026-03-03

### Features
- New **Maintenance** section in project settings dialog (separate from Actions)
  - **Repair database** - re-sync SQLite with JSONL (auto-backup before repair)
  - **Fix CLI permissions** - restore +x on the pair binary (resolves symlink)
  - Re-initialize moved to Maintenance section (most destructive = last)
- Dynamic window title - shows "PaiR - ProjectName" when a project is selected
- Parse `.pair/config.yaml` for `issue-prefix` (was hardcoded to defaults)
- Toast notifications on all maintenance actions (success/error)

## [0.3.0] - 2026-03-02

### Features
- Per-project settings dialog - click the cog icon on any project in the sidebar
  - Project info: path, database status, issue count, legacy .beads/ detection
  - Actions: remove from list, re-initialize database, migrate from .beads/
  - All actions require confirmation before executing
  - Read-only settings display (prefix, git tracking) - editing in a future version

### Fixes
- Migration dialog: add "Start fresh" option + skip if .pair/ already exists
- Onboarding: folder select triggers migration + remove "switch without migrating"
- Onboarding: cancel migration no longer creates .pair/ + git tracking choice preserved
- Check-for-updates broken on all platforms

## [0.2.2] - 2026-03-02

### Fixes
- Fix sidecar binary not found on Linux - Tauri uses full target triple (`pair-x86_64-unknown-linux-gnu`) but lookup only checked `pair` and `pair-x86_64`

## [0.2.1] - 2026-03-02

### CLI
- New `pair dep tree <id>` - recursive dependency tree with cycle detection
- New `pair dep list <id>` - direct blocks/blocked_by with issue details
- Both commands support `--json` for structured output

### UI
- App icon now uses dark background (#1E1E2E) for better dock visibility
- Header logo aligned with left sidebar
- Search field now overrides status filters to show matching results

## [0.2.0] - 2026-03-01

### Branding
- New PaiR app icon (blue silhouette) for macOS dock, Windows taskbar, and all platforms
- New PaiR logo with name in app header (theme-aware: light/dark variants)
- New PaiR logo in About dialog (replaces plain icon)
- Chevron separator between logo and project name in header
- Added logo assets: light, dark, mono, and PSD sources

### Cleanup
- Removed legacy bd/br backend code
- Removed unused Rust functions (4 compiler warnings fixed)
- Removed legacy attachment refs migration code
- Removed unused backendMode watcher in index.vue

## [0.1.0] - 2026-02-28

First pre-release of PaiR - standalone issue tracker with built-in Rust engine.

### Core Engine
- SQLite-based issue tracker with full CRUD (create, update, close, delete)
- Schema v1→v5 with automatic migrations
- Full-text search (FTS5) across titles, bodies, and notes
- JSONL export/import for portable data exchange
- Git sync cycle: export → commit → pull → import → push
- Merge conflict detection and resolution

### Child Issues & Ordering
- Sequential child IDs: `parent.1`, `parent.2`, `parent.3`
- Auto-position on child creation
- `reorder_child()` with sequential re-numbering
- `list_children()` ordered by position (legacy fallback on created_at)

### Dependencies
- Block dependencies: `blocked_by` / `blocks`
- `list_ready_issues()` - open issues not blocked by any open issue
- `is_blocked()` - real-time blocking check
- JSONL format: `blocked_by` (replaces legacy `dependencies`)

### CLI (`pair`)
- `pair init/list/show/create/update/close/delete`
- `pair search` - full-text search
- `pair ready` - unblocked open issues
- `pair export` - force DB→JSONL re-export
- `pair import` - JSONL import with merge
- `pair reorder` - reorder child position
- `pair migrate` - unidirectional .beads → .pair migration
- `pair comments add/delete`, `pair label add/remove`, `pair dep add/remove`
- JSON output mode (`--json`)

### Push Notifications
- Unix socket (`/tmp/pair.sock`) for CLI→App instant notifications
- Event batching with selective toasts
- Auto-refresh on push events

### App Features
- Tauri 2 desktop app (macOS)
- Vue 3 + Nuxt 4 frontend with shadcn UI
- Dashboard with KPIs, priority/status charts
- Issue table with filters (status, type, priority, assignee, labels)
- Keyboard navigation, sidebar resize, dark/light theme
- Attachment system (filesystem-based)
- AGENTS.md auto-update on project open

### Testing
- 107 backend tests (Rust)
- 215 frontend tests (Vitest)
- Integration test suite (`scripts/test-suite.py`)

### Project
- Rebranded from Beads Task-Issue Tracker to PaiR
- CLI binary: `pair`, data folder: `.pair/`, prefix: `pair-xxxx`
- App identifier: `com.pair.app`
