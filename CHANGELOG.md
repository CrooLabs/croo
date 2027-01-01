# Croo Changelog

Release notes for activated Croo releases, newest first.

## v1.1.66 - 1 January 2027

<!-- release_id: croo-1166-R1 -->

Croo v1.1.66

Manage up to 11 WhatsApp and Telegram connections in Croo. Name each account and choose which agents can use it.

- Set access per agent and account: Off, Read only, or Read and write. Read access includes downloading attachments.
- Send files from an agent's Outbox through WhatsApp, with an optional caption. JPEG and PNG images go as photos. Other supported files go as documents. Review group replies before sending.
- See pending decisions in Telegram. Alerts update when you answer in Croo.
- Scroll through multi-page PDFs in the Outbox and see when a Claude decision needs an answer in the terminal.
- Agent menus now use shorter labels. If an AGY agent has a saved Skip override, choose Restore default permissions to return to the engine's checks at its next start. The option disappears once restored.
- Explore 38 new Tips, including 13 walkthroughs for Connections.

## v1.1.57 - 18 December 2026

<!-- release_id: croo-1157-R1 -->

Croo v1.1.57

- Search Notes by title or text and return to your results.
- Star individual Inbox and Outbox items and filter by Starred on this device.
- Keep the Updates close button in reach on iPad, even with larger text.
- Fix missing Grok approval buttons and avoid repeating Git guidance when resuming an acknowledged conversation.

## v1.1.55 - 17 December 2026

<!-- release_id: croo-1155-R1 -->

Croo v1.1.55

- Search files, mail, discussions, consensus documents and Work Map tickets from the header. Filter by project, agent, source or date, then return to your results after opening a match.
- **Manage archive** previews older inbox items, closed discussions and completed streams by project. Archive or retire eligible items in bulk, and restore them later without deleting anything.
- The local Assistant keeps the current conversation together. Ask a follow-up, use a saved prompt or clear the conversation.
- The discussion picker scrolls while keeping its action buttons in reach. Work Map filters now look consistent. Tap the pulsing dot in the Croo logo to start the screensaver.
- Claude model switching and update detection now handle newer versions. Croo also distinguishes OpenCode provider errors from declined requests and improves Grok prompt and AGY quota readings.

## v1.1.50 - 13 December 2026

<!-- release_id: croo-1150-R1 -->

Croo v1.1.50

- Add, edit or remove Assistant prompt buttons for this installation.
- Preview affected ticket counts before retiring or restoring Work Map streams.
- Start two-agent discussions on a tablet from the full interface.
- Choose GPT-6.3 Astra when your installed Codex lists it.
- Claude approvals recognise newer hint text and keep choices together. Usage meters can show partial weekly readings.
- Telegram offers Allow once or Deny when Croo can match a Claude approval to your message.
- OpenCode labels the source of its model selection and rejects stale effort choices. AGY shows remaining counts without converting them to percentages.

## v1.1.47 - 11 December 2026

<!-- release_id: croo-1147-R1 -->

Croo v1.1.47

- Ask an agent inside a Playground app. The next question picks up a changed view. Passage Reader demonstrates references and suggested highlights with Preview, Apply and Undo.
- Switch between Mobile and Full with one tap under Display. Reset restores automatic detection.
- On slow connections, the open pane loads first and offers Retry if it stalls.
- Grok web-fetch approvals now work in Croo. Claude's model picker and Ctrl-C hint are fixed. OpenCode clarifies model selection and distinguishes sent approvals from confirmed ones.
- Event Window is now a developer example, not a menu item.

## v1.1.46 - 8 December 2026

<!-- release_id: croo-1146-R1 -->

Playground access and resource monitoring

- Diagnose remote Playground access with `croo web access`; repair a missing credential with `croo web access --repair`.
- Send a two-way discussion reply from a file without deleting it.
- Croo Web checks daily for engine updates and shows when a check fails.
- Updates offers Croo first, then verified engine versions. Newer engines remain usable.
- Updates tells you when an AGY model notice needs dismissing.
- The resource monitor uses the configured runtime after restart and stays visible if readings are unavailable.

## v1.1.45 - 5 December 2026

<!-- release_id: croo-1145-R1 -->

Passage reader and Playground follow-ups

- Try Passage reader in Playground: ask an agent to compare two trails using the app's data, see the answer in the app, and ask a follow-up. The authoring guide shows how to build your own.
- Preview exactly what a Playground app will share. If the view changes, the preview updates; if it stays the same, a follow-up needs only the new question.
- On smaller screens, the preview stays open and Send stays within reach. If Croo asks you to refresh your session, supported apps can restore the unsent question for the same agent without sending it.
- Fleet uses an icon instead of a clipped hidden-agent count. The menu still controls which agents appear.
- Choose Top to type just below the agent header, or keep the input at the bottom. Croo remembers the choice in this browser.
- Stats reads usage without typing into Claude or Codex panes. For newer Claude builds, Croo shows the reported context percentage or leaves it unknown.
- Croo holds back input on AGY's Rewind screens so it doesn't overwrite a recalled draft.

## v1.1.43 - 4 December 2026

<!-- release_id: croo-1143-R1 -->

Playground follow-ups, Fleet and message delivery

- Manage Playground access per app in Project Settings. Apps remember your last eligible agent.
- Send a Playground question with one click. Follow up in the same conversation without sharing the snapshot again.
- See what the app shows now, compare it with what you last shared, and continue in the named agent's pane.
- Telegram delivers files from one album together, in order, and reports partial deliveries.
- Fleet can hide long-idle agents without removing them from the roster. The filter is off by default.
- Messages reach Codex 0.174.0 agents again. Croo recognises the new message box without treating an approval prompt as a place to type.
- Grok command approvals with an edit-pattern hint now show Allow once and Deny in Chat, including Git-guidance acknowledgements.

## v1.1.41 - 3 December 2026

<!-- release_id: croo-1141-R1 -->

Ask a named agent from Playground

- Enable an installed app for the projects you choose. Review the agent, question and snapshot before sending, then read the answer inside the app or continue in that agent's pane.
- App authors can use the same interface for chart data, selected text or another snapshot. Local AI remains a separate choice; reconnecting checks the answer without resending the question.

## v1.1.40 - 2 December 2026

<!-- release_id: croo-1140-R1 -->

- **First-run tip:** Meet Gamma for conversation and Echo for the native terminal. Both show the same agent session.

- **Telegram approvals:** With phone actions enabled, allow an OpenCode request once or decline it in a verified private chat. Requests answered in Croo close on the phone; other blockers stay in Croo.

- **Safer pasting:** If Croo can’t confirm a paste, it stops without pressing Enter or retrying. Claude overwrites that need a full preview stay in Echo.

- **Playground prototype:** In Event Window, ask a same-project Codex agent about five example closing prices, review its reply, and choose whether to apply its sourced annotation. Enable agent visits in Project Settings; see the authoring guide for the example.

- **Complete Gamma replies:** Gamma recovers missing text after a long selection or interrupted redraw. If it can’t refresh, it tells you.

- **Mobile navigation:** Home Screen controls stay below the status bar. The agent picker and other menus keep the first and last items reachable at any Croo zoom.

- **Draft recovery:** Reloading the same tab preserves your draft and cursor. A brief disconnect keeps your agent in view. If the session changed or can’t be verified, Croo asks before restoring. Nothing sends automatically.

- **Voice recovery:** Tap to talk keeps recordings on your device and retries when transcription is available. Text returns to the same agent as an unsent draft, with status, Retry and Discard beside the mic.

## v1.1.37 - 29 November 2026

<!-- release_id: croo-1137-R1 -->

- Telegram can notify you when an agent is blocked. Enable alerts globally, by project, or per agent. They’re off by default and never answer or approve prompts.
- When Claude reports a safeguard model switch, the agent header and Gamma show the new model. Power Through explains when a partial file preview prevents approval.
- Assignment details stand out in the sidebar, and a new interactive tip shows how to use them. Hide or show markers without losing notes or drafts. Your preference survives reload; the mobile menu stays available.
- AGY quota timers now recognize days as well as hours and minutes. For Orchestrator, Croo shows the requested workflow separately from the model and effort AGY reports.

## v1.1.35 - 26 November 2026

<!-- release_id: croo-1135-R1 -->

- Keep multiple assignment notes per agent. Hover over any sidebar agent to read them without switching panes. Titles show their full first line when it fits, and deleted markers can be undone.
- In AGY, choose Gemini 4 Carbon at Low, Medium or High, or use Orchestrator (Carbon). Use Send Immediately for an eligible queued message.
- OpenCode's model picker keeps your saved selection while the catalogue loads and finds models even when their provider row is missing.
- Croo recognizes Claude's collapsed file-creation approval prompts. Gamma uses message history to show the full sent message instead of a matching short prefix.
- In Updates, a delayed response from an older request no longer replaces the status of the current request.

## v1.1.31 - 23 November 2026

<!-- release_id: croo-1131-R1 -->

- The Files sidebar now loads on demand. Opening it loads a bounded list, and Search can still find files beyond that list.

## v1.1.30 - 22 November 2026

<!-- release_id: croo-1130-R1 -->

- **New model choices:** GPT-6.2 Sol and Astra for Codex, Gemini 4 Neon for AGY, and AGY’s Orchestrator workflow with its observed planner shown.
- **Clearer engine decisions:** improved Grok command approvals, Codex question sets reviewed and sent together, and model/effort switching through Claude’s current pickers.
- **Safer changes while agents work:** Codex model, effort or speed changes are blocked during an active turn. OpenCode requests remain in progress while their background work continues.
- **Sidebar and layout:** per-agent Minima hover details, one-press split direction, a single Engine glyph row with optional Invaders, and movable, resizable Notes, Local AI and agent windows.
- **Setup and tips:** a Review macro pinned beside Send on new installs, clearer Local AI and Hear reply setup guidance, practical in-app tips, and Authoring Guides for the Playground and cues.

## v1.1.23 - 18 November 2026

<!-- release_id: croo-1123-R1 -->

- Search-first Notes, Tips search, and better-timed “Show me” steps.
- Slimmer Minima signals and automatic pane sizing.
- Question and approval cards always available in Chat.
- Improved OpenCode, Codex and Antigravity compatibility.
- Gemini 4 Hydrogen in Antigravity’s menus where available, and Codex updates for Homebrew installations.

## v1.1.22 - 15 November 2026

<!-- release_id: croo-1122-R1 -->

- Faster, fresher Gamma views and improved Grok message display.
- Clear question and approval cards with soft amber highlighting.
- Step-by-step handling of supported multi-question prompts.
- In-app tips, keyboard guidance and easier-to-browse Help.
- Images in notes, clearer menus and improved iPad Help layout.

## v1.1.0 - 12 November 2026

<!-- release_id: croo-1100-R1 -->

- Updated Claude model picker, including Fable 5.2.
- Clearer OpenCode restart diagnostics and safer AGY approvals.
- Cleaner Gamma replies without built-in engine tips.
- Better Telegram approvals, question buttons, progress and conversation handoff.
- Case-insensitive Telegram agent names.
- Work Map filtering, archiving and restoration.
- New Rose Quartz and Chantilly themes.
- More reliable usage readings.
- Fixed project settings layout, credits labels and duplicate delivery chips.

Experimental Voice is not included.

## v1.0.16 - 9 November 2026

<!-- release_id: croo-1016-R1 -->

- Agent Info shows which workspace and conversation an agent is on, its engine build, model and effort, recent activity, and the names of its configured Skills and MCP servers.
- Codex speed per agent: a Speed choice in the agent's menu when the model offers a Fast tier.
- Claude's model menu reaches the models listed under More models.
- A simpler phone agent menu with Mailboxes, Model and Effort, the agent's voice, Macros and Full interface; other settings stay in the full interface.
- Pinned drafts and saved prompts menus fit their pane, with headings that separate drafts from recent inputs.
- Dictation refuses an empty or incomplete recording and says whether recording, connection or the server failed.
- On an iPhone, Hear reply, spoken alerts and send sounds play alongside the microphone more reliably.
- Files sent between agents keep earlier files during quick sends, and Croo shows whether each file was stored and whether its notice went out. An exact agent name now takes precedence over a display name.
- Clearer custodian guidance, and a guide for updating an existing custodian's instructions.
- Fixes: Codex 0.167's footer and AGY 1.5.3's waiting state are read correctly again, Claude's permission questions show as questions in the chat view, the macro editor keeps Save and Cancel in view, and Notes has more room to read.

## v1.0.15 - 5 November 2026

<!-- release_id: croo-1015-R1 -->

- Choose each agent's voice: Microsoft's online voices or local Phonon voices on supported Macs, with testing and setup help.
- Hear reply reads the latest reply more reliably, and reads ordinary text as written.
- A clearer, more intuitive mobile interface, with a streamlined message bar and quarter-circle actions for attachments and drafts.
- Share your phone's location with the agent you are messaging: off by default, and sent with your messages only while you turn it on.
- Usage meters you can set to Detailed, Compact or Off, Codex credit balances, and a tap on a meter that says why its reading is old.
- Hack, a monospace font included with Croo, in Font & zoom and in the editor.
- OpenCode's own questions appear as cards you can answer in the chat view; OpenCode remains Preview.
- Fixes: a quoted croo send command no longer shows as a send, bright terminal colours no longer paint as bars in the chat view, and Help names the press-and-hold that opens an agent in the popup.

## v1.0.14 - 31 October 2026

<!-- release_id: croo-1014-R1 -->

- More reliable Gamma updates, clearer stale-state handling and a steadier reading position.
- Work Map Bullseye view, stable node labels, a bounded stream picker and automatic parent progress.
- Safer Work Map saves, clearer storage errors and more reliable Notes pinning.
- Clearer editor handoff for drafts, preserved file-reading position and configurable alert placement.
- Narrow-pane controls and menus that remain reachable.
- Better OpenCode readiness guidance and visible retry notices; OpenCode remains Preview.
- Improved Codex compatibility and safer Grok sends around drafts and usage-limit notices, plus Grok background tasks.

## v1.0.13 - 29 October 2026

<!-- release_id: croo-1013-R4 -->

- OpenCode-led installation, guided Nova setup and saved API-key reuse for workers.
- Compatible OpenCode 2.x updates without recurring minor-version blocks.
- More reliable engine-version reporting, AGY conversation tracking and Codex GPT-6.1 Terra selection.
- Better Codex and AGY Power-Through handling, clearer Gamma approval choices and safer message delivery.
- Safer update recovery and portable support guides.
- Theme-matched notification dissolve effects.
- OpenCode remains Preview.

## v1.0.12 - 26 October 2026

<!-- release_id: croo-1012-R1 -->

- Draft in the editor without creating a file, or expand a message and return it unsent.
- Local AI text tools for spelling and grammar, translation, writing styles and agent prompts.
- A more flexible editor with font controls, optional line numbers, downloads and pop-out windows.
- Steadier usage meters that stay in place when readings are temporarily unavailable.
- Phone controls to hide or show voice input and spoken replies.
- Consistent Croo blue feedback, theme-coloured screensavers, a refreshed Chocolate theme and new Vanilla and Strawberry themes.
- Clearer Grok question cards and OpenCode update details, plus a better-placed rail pop-out control.

## v1.0.11 - 25 October 2026

<!-- release_id: croo-1011-R1 -->

- OpenCode (Preview): connected providers and local models, with searchable, sortable model choices and effort controls.
- More reliable Claude and Codex model/effort switching.
- Fixes for Codex message delivery, approvals, compaction and conversation previews.
- Improved Power-Through handling of long approval prompts.
- Clearer engine-update progress and improved OpenCode update recovery.
- Clearer OpenCode notices and pending-draft guidance.
- New Chocolate theme and theme-matched Reading the Room visuals.

## v1.0.10 - 22 October 2026

<!-- release_id: croo-1010-R1 -->

- Work Maps remember your selected stream per project.
- Clearer engine-update progress and reasons for waiting agents.
- Recover agents after interrupted updates without reinstalling the engine.
- An amber Power-Through ring and brief message show when a prompt needs you.

## v1.0.9 - 21 October 2026

<!-- release_id: croo-1009-R1 -->

- Code viewer: syntax highlighting, line numbers and a searchable format selector.
- Markdown preview: rendered documents, a source view and formatting tools when editing.
- Resizable split panes: drag dividers with mouse or touch; headers wrap neatly as panes narrow.
- Three Work Map views: Stream Bands, Root Territories and Ticket Desk, with individual-stream focus.
- Argon usage: a dedicated weekly allowance indicator and reset countdown, where available.
- Ticket Desk gives descriptions the full width, wraps details below and highlights completed tickets.
- File search supports patterns such as \*.py and \*.md, including previously unlisted file types.
- Live Commentary supports whole-commentary copying and Markdown download, with clear copy feedback.
- Work Map deletion and discussion Stop use consistent, two-click confirmation in place.
- Staleness dots continue through Orient to the document needing attention.
- Detached sidebar windows open at a size suited to their contents.
- File hovers are more readable, duplicate tooltips are reduced, and long notifications wrap instead of being cut off.
- Favourite-agent cycling now keeps the popup's conversation matched to its agent name.
- Claude compaction notices and interface status rows no longer appear as replies in Gamma.
- Grok model and effort switching correctly recognises always-approve mode.
- AGY updates now use Croo's managed update flow with clearer installed-version feedback.
- Large files explain why they are displayed as plain text.

## v1.0.8 - 19 October 2026

<!-- release_id: croo-1008-R1 -->

- Cleaner Grok replies: task lists, queued messages and running-tool status no longer appear as part of the agent's reply.
- Follow your update: open your custodian's pane directly from Updates while the update continues.
- Fleet at a glance: a percentage ring and compact glyph counts show active agents, waiting agents and Power-Through, with labels on hover.
- Steadier updates: older installations no longer trip over a leftover Python environment. Early update failures now record a clearer reason.

## v1.0.7 - 19 October 2026

<!-- release_id: croo-1007-R1 -->

- Reorganised menus and more consistent action icons.
- New Minima fleet display with grouped activity and Power-Through status.
- More consistent Model and Effort controls, plus Gemini 4 Argon choices where available.
- Browse Tips by topic, search or device, and enlarge demonstrations full screen.
- Improved version reporting and browser cache handling.
- Keyboard shortcut labels matched to your browser’s platform.
- New-browser defaults: Usage 2×2, Monitor Rings and a seven-minute Power-Through window; existing preferences stay unchanged.
- Open project-relative file and folder references directly from agent replies.
- Improved Antigravity conversation identification and approval handling.

## v1.0.6 - 18 October 2026

<!-- release_id: croo-1006-R1 -->

- Paste screenshots directly into Notes and view them in pop-out sticky notes.
- Respond to Claude, Codex and AGY folder-trust prompts directly in Croo.
- Retry interrupted Nova setup without repeating the installation.
- Improved Power-Through handling of large Claude approval prompts.
- Consistent alignment in the Fields menu.
- Improved Tips loading.

## v1.0.5 - 17 October 2026

<!-- release_id: croo-1005-R1 -->

- Sticky notes: sticky-note windows open reliably.
- Engine changes: startup settings stay consistent with the selected engine.
- Workmap: title previews are easier to read.
- AGY messages: multiline messages remain together in the conversation.
- Claude model changes: no extra confirmation, and idle panes are recognized correctly even when the terminal has extra blank space.

## v1.0.4 - 15 October 2026

<!-- release_id: croo-1004-R1 -->

- Help & Tips: access keyboard shortcuts and illustrated tips from the Croo logo, with optional automatic tips during quiet moments.
- Live Workmap updates: changes appear automatically while the map is open, without interrupting your edits.
- Cleaner conversations: reduced leftover input echoes and idle footer clutter in Claude's Gamma view.
- Codex conveniences: Plugins added to More, plus F3 conversation search in the main Echo view.
- Quick agent popups: Cmd-click a bottom agent tab to open its popup.
- Optional sidebar summaries: local-AI summaries help you see what agents are doing at a glance.
- Clearer system monitoring: simplified Spark, Rings and Bars displays, with detailed information available on hover.
- More reliable Grok approvals: approval choices remain usable when another message is queued.

## v1.0.03 - 15 October 2026

<!-- release_id: croo-1003-R1 -->

- Set project-wide Git guidance for a shared branch or separate agent workspaces, with clearer setup instructions and branch suggestions.
- Follow branches, commits and file changes in a visual Git activity view, with recorded agent contributions and readable commit descriptions.
- Ask Nova to guide you through a Git example, and copy agent instructions directly from project settings.
- Open PDFs, images and supported media inside Croo, then close the viewer to return to your work. View and copy the file path without leaving the preview.
- Read larger pinned-draft previews, identify attachments by their paperclip, and use an improved message-box layout in narrow panels.
- See active, waiting and Power-through-enabled agents in the refreshed fleet summary. Sidebar file names are easier to read.
- Compact AGY conversations directly from Croo on supported engine versions.
- Get clearer confirmation when changing a Codex model or reasoning effort, with fixes for numbered question choices and approval buttons.
- Find relevant commands in refreshed engine-specific More menus, with improved Grok approval handling and cleaner conversation output.

## v0.9.78 - 11 October 2026

<!-- release_id: croo-978-R1 -->

- The agent header no longer falls back to an account default while a message is queued behind an Antigravity turn.
- A file an agent writes after the page opened appears in the sidebar search within a minute, or as soon as you click into the search box. The file list also loads much faster.
- Codex's "send input to terminal N?" approval is answered by Power Through and by the choice buttons.
- The chat view hides Claude's idle-compaction bookkeeping instead of showing it as a reply.
- Voice setup help says which part is missing.
- The project header's map and settings buttons sit flush right.

