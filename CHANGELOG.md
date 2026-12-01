# Changelog

All notable changes to Lori are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.0] - 2026-11-20

Introducing Work: a new mode beside Code for documents, spreadsheets, presentations, research and everyday tasks. It runs with your own models on your computer, or on your organization's Lori Enterprise server.

### Added

#### Work

- **Code and Work modes** — switch from the title bar. Lori remembers your mode, sidebar layout and last Work view.
- **Bring your own models** — connect OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Mistral, Together AI, Fireworks, AkashML, Venice AI, any OpenAI-compatible endpoint, or local models through Ollama, LM Studio and vLLM. Keys are kept in your system's secure store. Models load once a key is verified, and each model's context limit is detected for you.
- **Conversations** — saved history with pinned and recent lists, a by-workspace view, archive, rename and automatic titles. Responses stream with rich Markdown (tables, code, math, footnotes), show the model's reasoning when it provides it, and keep running when you switch conversations or return to Code.
- **Work in a folder** — give a conversation a folder and Lori can read, search, create, edit and move files inside it, run Python in a sandbox, search the web and read pages. Deleted files go to Work Trash, and nothing outside the folder is touched.
- **Approvals** — choose **Ask me** to review each command and file change before it runs, or **Approve for me** to let Lori proceed on its own.
- **@ mentions** — mention files, folders, plugins and skills from the composer.
- **Office documents without Office** — a built-in document runtime lets Lori create and edit Word, Excel, PowerPoint and PDF files. It also converts older `.doc`, `.xls`, `.ppt` and OpenDocument files, recalculates spreadsheet formulas, and reads scanned pages (English OCR). New documents use designed palettes with contrast-checked text, and can follow your brand colour or template.
- **Document workspace** — open files in tabs beside the chat, with a folder explorer.
  - Preview PDFs (thumbnails, zoom, find, text selection), Word, PowerPoint (slide mode), Excel (rendered pages and a Sheets view), images, Markdown and CSV.
  - Edit text and code files with autosave that never overwrites a newer copy.
  - Browse and compare earlier versions, export a copy, or open the file in its default app.
  - Lori's edits to a document are checked and wait for your approval before they replace the file.
- **Point at what you mean** — drag a box on a PDF page or click a spreadsheet cell to add that context to your message.
- **Interactive answers** — charts, tables, key figures, calculators, simulations, timelines, step-by-step guides and diagrams appear inside responses, with copy and data download.
- **Study and presentation artifacts** — mind maps (collapsible, PNG export), quizzes with hints and explanations, flashcards, slide decks with speaker notes and a Present mode, and reports. Save any artifact to your workspace to reopen it, edit it and keep versions.
- **Files from this response** — every answer lists the files it produced, each one click away in the workspace.
- **Plugins** — connect Notion, Linear, GitHub, Slack, Asana, ClickUp, Miro, Intercom, Sentry and Exa, then browse each plugin's tools and example prompts. Work plugins and credentials are kept separate from Code.
- **Skills** — Documents, Spreadsheets, Presentations, PDFs, Research, Meeting preparation, Knowledge capture and Project planning. The four document skills are on by default.
- **Memory** — Lori remembers your preferences, across Work and for each project folder. Review, edit or forget notes in Settings → Memory, import earlier conversations, or turn memory off for a single conversation. Memory search understands meaning and works offline across languages, after a one-time download of about 135 MB.
- **Task lists** — on longer jobs, Lori keeps a checklist in the conversation as it works.
- **Find in conversation** — ⌘F / Ctrl+F searches current and earlier messages and highlights each match.
- **Notifications** — optional desktop alerts when background work finishes, fails or needs your approval. They never include conversation text, and they are off by default.
- **Work settings** — General, Appearance, Workspaces, Cloud projects, Memory, and History & learning, all searchable.

#### Work with Lori Enterprise

- **Organization controls** — administrators can turn Work on or off and require Ask me approvals. They can also turn memory off, choose which providers, models, plugins and skills members may use, and offer company-managed model connections whose keys never leave the server.
- **Cloud Work** — run a conversation on your organization's server instead of this computer, with the models your organization has granted for Cloud.
- **Projects** — personal and team projects with instructions, reference files and shared conversations.
  - Move chats into a project.
  - Open and edit project files, including spreadsheets in a live grid with formulas and undo.
  - Team projects appear once your administrator enables them.
- **Usage reporting** — Work usage, with estimated cost from exact model prices, is reported to your organization separately from Code. Conversation text, file contents and credentials are never sent.

### Improved

- **Windows and Linux shortcuts** — app shortcuts now use Ctrl (Ctrl+N, Ctrl+Comma, Ctrl+K, Ctrl+1–9, Ctrl+Backslash).
- **Window state** — Lori reopens at the size and position you left it.
- **Links in agent replies** — always open in your browser (middle-click included) and can no longer replace the Lori window.
- **Personal sign-in** — shows the device code with Open browser and Cancel buttons, and offers a clear retry when sign-in fails.
- **Lori Registry** — asks you to connect a personal Lori account before loading.
- **Sidebar resizing** — steadier dragging, and widths save correctly.
- **Chat task plans** — a cleaner checklist with wrapped text; a status label appears only for failed or cancelled tasks.
- **Provider icons** — refreshed Anthropic and OpenRouter icons that render correctly in light mode.

### Fixed

- **Enterprise status** — a late offline check no longer reports "Enterprise is unavailable" after the connection has recovered.
- **Background Code views** — the file viewer, review panel and terminal no longer take focus or react to shortcuts while Work is in front.

### Security

- Previews and generated content can no longer navigate or control the main Lori window.
- MCP app sign-in: token refresh is pinned to the authorization server you originally connected to, and stray callbacks can no longer cancel a sign-in in progress.
- Stricter checks on outgoing connections and on skill downloads from GitHub; connections to the local hook server are limited.
- Private app files are written with owner-only permissions.
- Telemetry uploads no longer rely on a key built into the app.
- Dependencies updated with upstream security fixes.

### Upgrade notes

- **MCP apps connected with OAuth** need to be reconnected once, the next time their sign-in refreshes.
- **Lori Enterprise members:** Work needs Lori Enterprise 0.2.0 or later. Until your server is updated, Work stays unavailable; Code is unaffected.
- **Getting started with Work:** Work is on by default for personal use. Add a model under Work → LLM Providers to begin.
- **Larger download:** the document runtime ships with Lori on macOS (Apple silicon), Windows and Linux (x86-64).

## [1.5.9] - 2026-09-25

Publish your own skills to Lori and discover reviewed skills alongside skills.sh.

### Added

- **Lori Skills Registry** — browse published skills, read their files, and install them for your coding agents.
- **Publish to Lori** — review a personal skill’s exact files and license before submitting it for admin review; follow its status and versions in the Dashboard.

### Improved

- **Skills discovery** — switch between Lori Registry and skills.sh, and see when a Registry skill is already installed.
- **Personal skills** — create or import locally first, then choose when to submit; manual updates retain your selected agents.

### Fixed

- **Registry updates** — protect local changes during updates and keep blocked-version warnings visible in Needs attention.

## [1.5.8] - 2026-09-17

A calmer, more consistent Lori shell with refined sidebars, onboarding, session tabs, and review panels.

### Improved

- **Onboarding** — clearer first-run flow, live shell preview, provider setup on the welcome path, and the option to remove sample workspaces.
- **Sidebars** — settings and workspace navigation share one layout; collapsed mode is a true icon rail with updated icons, spacing, and type scale.
- **Workspaces and sessions** — drag to reorder workspaces and sessions with light motion; cleaner session cards and tab titles, including untitled sessions.
- **Changes and review** — aligned commit bar, diff header, and review sidebar with clearer section headers and iconography.
- **App shell** — polished header, buttons, backgrounds, and right-sidebar activity bar for a more cohesive desktop feel.

### Fixed

- **Settings sidebar** — workspace control stays visible and aligned with the rest of settings navigation.
- **Diff view** — file header height stays stable when switching between changes.

## [1.5.7] - 2026-09-14

Clearer Enterprise controls in Settings, smoother Chat and source-control sidebars, and more reliable provider and extension setup.

### Added

- **Enterprise settings** — manage organization connection, devices, and policy visibility directly from Lori Settings when enrolled with Lori Enterprise.

### Improved

- **Chat conversations** — refined conversation layout, streaming, and controls for multi-agent sessions.
- **Source control sidebar** — clearer right-sidebar layout and actions while reviewing changes.
- **Provider setup** — hardened synchronization, bridge streaming, and local validation so provider routing fails less often in production.
- **File review** — smoother review and editing workflows across agent-generated changes.
- **Extensions marketplace** — stronger OAuth handling and safer extension installation paths.
- **Multi-agent switching** — more reliable tab and session switching when moving between agents in the same workspace.

### Fixed

- **Provider validation** — resolve failures during setup and prefer dependable local checks where appropriate.
- **Workspace sidebar** — safer reauthorization and sidebar actions when sessions recover or permissions change.

## [1.5.6] - 2026-08-30

New multi-agent Chat, one-click GitHub Skills, and simpler provider setup with more reliable workspace recovery.

### Added

- **Chat tabs** — dedicated conversations with Claude, Codex, OpenCode, Cursor, and Pi, including tool activity, approvals, and saved history.
- **GitHub Skills** — search and install catalog skills in one click, or preview a public GitHub repository before installing, without CLI commands.
- **Skill updates** — check for updates manually, inspect source revisions, and review local changes before replacing installed files.

### Improved

- **LLM Providers** — simpler navigation, prominent setup actions, clearer synchronization status, and explicit connection testing.
- **Extensions** — cleaner MCP setup and JSON import, richer details, compatibility guidance, and connection diagnostics.
- **Conversations and navigation** — smoother streaming, clearer agent activity, improved Chat titles, and more consistent tab controls.
- **Settings and coordination** — refreshed settings and usage views, with a preference for opening agent-created tabs beside the requesting agent.

### Fixed

- **Workspace recovery** — restore the last workspace, session, and tab more reliably while preserving history and worktree locations.
- **Chat and terminal lifecycle** — preserve rejected drafts, recover interrupted launches, and prevent split terminals and pending questions from becoming stuck.
- **Agent coordination** — repeated approval-gated tab launches no longer remain blocked behind an earlier launch.
- **Codex updates** — update and verify the installation Lori actually uses, with clearer recovery when automatic updating is unavailable.
- **Marketplace credentials** — migrate credentials to native secure storage with verified writes and safer failure handling.
- **MCP configuration** — preserve optional authentication fields, authorization templates, import selections, and supported legacy SSE routing.
- **Provider and skill safety** — preserve saved routes, reject unsafe provider URLs, restore failed provider changes, and correct skill installation and update edge cases.

## [1.5.5] - 2026-08-18

Native Claude and Codex conversations, complete source-control workflows, and safer parallel agent sessions in a calmer Lori workspace.

### Added

- **Structured Claude and Codex conversations** — work with both agents in a native conversation interface with live responses and reasoning, tool activity, plans, approvals, forms, context usage, subagents, and conversation controls.
- **Agent coordination** — Claude and Codex tabs in the same Lori session can discover peers, exchange messages, delegate work to new tabs, and return results. Settings includes spawn approvals, active-tab limits, and pending requests.
- **GitHub, GitLab, and Bitbucket workflows** — connect repositories, clone projects, create and review pull or merge requests, follow request status, and merge completed work from Lori.
- **Flexible worktree sessions** — create a new branch, attach an existing branch, check out a pull or merge request, or import an existing linked worktree. Custom worktree locations and sparse checkout are also supported.
- **Lori account sessions** — sign in through Lori Dashboard, inspect device and session details, manage connected devices, refresh verification, and continue through temporary offline periods.
- **Managed Claude runtime** — Lori can securely install, verify, repair, and update the runtime used by structured Claude conversations.

### Improved

- **New sessions** — the redesigned prompt-first composer lets you choose an agent, enter the first request, add an optional title, and configure worktree options before starting.
- **Conversation streaming** — responses now arrive smoothly without per-word flicker, while incomplete Markdown, links, lists, and code blocks remain stable and readable as they stream.
- **Reasoning display** — adjacent thoughts are grouped into a calm live view, completed reasoning collapses into an accessible summary, and light-theme shimmer keeps the underlying text readable.
- **Approvals** — simultaneous permission requests are presented one at a time in arrival order, with a clear count of requests still waiting.
- **Source control** — change-request status loads without holding up the Changes panel, request links stay matched to the active branch, and hosted Git operations are more predictable across forks and remotes.
- **Worktree management** — session creation, import, fan-out, rename, base updates, deletion, and interrupted-operation recovery now use durable lifecycle states with clearer repair guidance.
- **Navigation and files** — the sidebar, titlebar, tabs, panels, status area, and composer share a cleaner desktop layout with smoother reduced-motion-safe resizing and richer file-type icons.
- **Organization policies** — managed providers, plugins, and skills stay visibly attributed and continue following the last verified policy during temporary server outages.
- **Usage insights** — dashboard telemetry views and Enterprise usage synchronization provide clearer activity and usage reporting.

### Fixed

- **First prompt delivery** — the opening request is delivered exactly once and restored as an editable draft when Lori cannot confirm delivery, preventing lost or duplicated first turns after remounts, reconnects, or restarts.
- **Agent runtime recovery** — structured conversations recover more reliably from crashes, restarts, stale saves, queued prompts, authentication changes, and switches between terminal and structured interfaces.
- **Worktree ownership safety** — imported worktrees remain user-owned and are never force-removed during rollback or session deletion; local branches are preserved unless deletion is explicitly requested.
- **Worktree consistency** — legacy databases, hidden workspace collisions, checked-out branch eligibility, stale Git state, and interrupted creation or deletion no longer leave sessions pointing at unsafe or missing paths.
- **Pull and merge request accuracy** — Lori no longer selects an unrelated request with the same branch name, silently relies on failed remote fetches, or pushes a checked-out request to the wrong source branch.
- **Workspace removal** — removing the active workspace returns to the home screen instead of leaving an empty application shell, while its sessions, histories, branches, and worktrees remain available when re-added.
- **Agent coordination delivery** — peer messages are durably queued, delivered once, and never replayed when delivery is uncertain. Typed terminal input is protected, stale delivery claims expire safely, and completed messages are not later marked failed.
- **Peer-message trust** — transcript text cannot impersonate another Lori agent; peer presentation now requires verified sender, recipient, and message identity.
- **Enterprise offline enforcement** — temporary connectivity failures no longer relax organization restrictions; the last verified policy remains active until its authority expires.
- **Conversation rendering** — blank lifecycle rows no longer hide active reasoning, streamed content no longer produces glitch-like animation, and completed-response actions remain hidden until hovered or focused.

## [1.5.4] - 2026-07-27

Snappier Skills Explore installs and a simpler Settings header.

### Improved

- **Skills Explore** — charts and search stay on screen while they refresh, so Add stays clickable; installed skills update right away, and reopening Explore doesn’t flash an empty loading state.
- **Settings** — the sidebar header is a single back control instead of a stacked title row.

## [1.5.3] - 2026-07-25

Richer conversation handoffs when you switch agents — tool use, reasoning, and attachments come along, not just the text.

### Improved

- **Switch agents with full context** — moving a session between Claude, Codex, OpenCode, Cursor, Antigravity, Pi, and the other supported CLIs keeps the conversation looking like the real chat, including tools and attachments, instead of a flat text paste.
- **Simpler switch dialog** — Sync always carries history forward; the extra “fresh session” choice is gone so it’s clearer what will happen.

### Fixed

- Hand-offs into Pi, Codex, Cursor, OpenCode, and Antigravity open and show history more reliably, including chats that previously looked empty or missing messages after sync.

## [1.5.2] - 2026-07-25

Desktop controls in Settings, better workspace icons, and a cleaner Mac titlebar.

### Added

- **Desktop settings** — control close behavior, menu bar tray, notifications, launch at login, and idle session suspend from Settings.

### Improved

- **Workspace icons** — Lori finds more project logos for nested frontend apps and monorepos, and sidebar avatars fill their tiles without an extra frame.
- **macOS titlebar** — traffic lights sit centered in the overlay header.
- **Destructive confirms** — delete and similar actions use a clearer danger button on dark UI.

## [1.5.1] - 2026-07-24

Smoother Files and Changes workflows, plus a clearer path when no IDE is installed.

### Improved

- **Files panel** — the in-app editor syncs more reliably with disk, fills the panel cleanly, and keeps theme-aware syntax highlighting readable in light and dark modes.
- **Changes sidebar** — changed files show as a simple flat list (like VS Code), so it’s easier to scan and act on what’s dirty.
- **No IDE installed** — a quieter chip in the UI opens a short help panel instead of feeling like an error.

### Fixed

- Opening the IDE help panel no longer locks up the UI in a render loop.

## [1.5.0] - 2026-07-23

Lori is now available on Windows, with the same in-app updates you already get on Mac and Linux.

### Added

- **Windows** — download Lori for Windows from [GitHub Releases](https://github.com/loridotsh/lori-updates/releases), install it, and keep working with your agents in one workspace. After install, updates show up in the titlebar like on other platforms. Windows may warn on first open until broader Windows signing lands.

### Changed

- **Releases for every platform** — each Lori release now ships Mac, Linux, and Windows builds together, so you can pick the installer for your machine from the same release page.

### Fixed

- **Windows terminal** — agent output renders as a live terminal again instead of looking like frozen plain text, with clearer fonts and spacing in the packaged Windows build.
- **Windows browser tabs** — opening a browser tab no longer fails on Windows.
- **Closing Lori on Windows** — quitting from the window close button asks for confirmation so you don’t lose running sessions by accident.
- **Agent tabs** — closed tabs no longer come back as empty drafts after a refresh, and the “no CLI found” empty state no longer flashes while agents are still being discovered.

## [1.4.14] - 2026-07-22

More reliable Connections provider sync and a sturdier Anthropic translation bridge.

### Fixed

- **Provider sync races** — Connections config mutations are serialized so concurrent register/update/import flows no longer clobber each other; frontend register/sync edge cases from the providers audit are closed.
- **Anthropic bridge errors** — the translation bridge passes through HTTP status correctly, hardens SSE framing, and surfaces upstream failures more clearly instead of hanging or dropping the stream.
- **Provider URL detection** — clearer auto-detect for custom OpenAI-compatible endpoints when adding a provider.

## [1.4.13] - 2026-07-21

In-app file editing, git-aware Files explorer, smoother terminal scrolling, and local HTML previews in the embedded browser.

### Added

- **Edit files in-app** — the file viewer is now an editor: click the pencil (or open any text file) and type. Autosaves after a pause, ⌘S saves immediately, and Tab indents using the file's own style. Saves are crash-atomic (temp file + rename), keep the file's permissions and CRLF/LF line endings, and refuse to clobber: if the file changed on disk since you opened it, you choose to reload or overwrite. Editing stays disabled for binary, image, oversized (2 MB+), and non-UTF-8 files so a save can never destroy data.
- **Git status in the Files explorer** — changed files show status letters (M/A/D/R/U) and colored names, and folders with changes are tinted so you can spot dirty areas at a glance. New toolbar with collapse-all and refresh.
- **Local HTML in the browser** — open workspace HTML via `file://`, absolute paths, or `./` / `../` in the omnibox. Loads stay scoped to the session workspace so relative CSS/JS/images work without exposing the rest of the disk.

### Fixed

- **Terminal scrolling** — smoother stick-to-bottom while agents stream output, native macOS trackpad scrollback, and fewer layout-driven jumps when resizing the sidebar or Changes panel. Hidden and inactive panes keep flushing PTY output so backpressure acks never stall.

### Changed

- **Confirm dialogs** — cleaner, divider-free modal shell with neutral ink confirm actions (no saturated blue) for close-tab and other confirmations.
- **Untracked file actions are unambiguous** — untracked rows now show a "U" letter (previously the same green dot as added files), and deleting untracked files says "Delete permanently" everywhere, so it can't be mistaken for a reversible discard.

## [1.4.12] - 2026-07-20

Pi coding agent support, one-click CLI install, and an update-available popup with release notes.

### Added

- **Pi** — run the [Pi](https://pi.dev/) coding agent in Lori alongside your other tools. Start and resume sessions, sync marketplace skills into `~/.pi/agent/skills/`, see running/idle status via the Lori notify extension, and sync Connections providers into `~/.pi/agent/auth.json` and `models.json`.
- **Pi MCP marketplace sync** — Lori writes enabled MCP plugins to `~/.pi/agent/mcp.json` and ensures the community [`pi-mcp-adapter`](https://www.npmjs.com/package/pi-mcp-adapter) package is listed in Pi settings (installing it when the `pi` CLI is available).
- **One-click CLI install** — Settings → Coding tools shows an Install button for missing agents (official installer, npm, or Homebrew depending on the tool and OS), with a live log and copyable command.
- **Update available popup** — when a new Lori version is ready, a modal shows the release notes with Update & restart or Later (reminds again after a day).

## [1.4.11] - 2026-07-20

Richer prompt composer slash commands and real media previews in the Files panel.

### Added

- **Slash command palette** — type `/` in the prompt composer to insert agent CLI commands (Claude, Codex, OpenCode, Antigravity, Hermes, Cursor), ranked like `@` file mentions.
- **Skills in `/` menu** — enabled marketplace skills for the active agent show up alongside built-in commands, so you can insert `/skill-name` without leaving the composer.
- **Media previews** — the Files panel previews images, video, audio, and PDFs instead of showing binary placeholders.

### Changed

- **Slash catalogs** — per-agent command lists expanded to match current CLI docs, with fuller coverage for every supported agent.

## [1.4.10] - 2026-07-19

A richer prompt bar with @ file mentions, clearer marketplace and Ollama flows, and a handful of everyday reliability fixes.

### Added

- **Prompt composer** — a dedicated prompt input under agent terminals for multi-line messages (Enter to send, Shift+Enter for a new line), with drafts that stick around when you switch panes.
- **@ file mentions** — type `@` in the composer to search and insert workspace files as chips; toggle in Settings → Sessions.
- **Marketplace restart banner** — after you install or toggle an extension, tabs that need a restart show an in-tab “Restart now” prompt so the agent picks up the new config.
- **Status bar toggle** — Settings → Sessions can hide the terminal status strip if you want a cleaner bottom edge.

### Changed

- **Extensions library** — sturdier install/configure paths and clearer library browsing for apps, plugins, and memory tools.
- **Ollama model picking** — clearer installed-model selection when wiring Ollama in Connections.
- **Quit and resume copy** — quit confirmation explains that sessions and history are saved; suspended sessions say “Click to resume.”

### Fixed

- **Changes after agent turns** — git status in the Changes sidebar refreshes when an agent finishes a turn, so new edits show up without a manual refresh.
- **Claude provider switch** — switching Claude to another provider still works when the previous gateway’s API key was cleared.
- **OAuth reconnect** — abandoning a connect flow no longer leaves the callback port stuck for the next attempt.

## [1.4.9] - 2026-07-15

Smoother everyday use — easier folder access after restart, clearer agent switching, cleaner theming, and a few quality-of-life upgrades in the terminal and marketplace.

### Added

- **Re-authorize folder** — if macOS blocks a workspace after reboot (Desktop, Documents, and similar), Lori shows a clear fix: re-authorize the folder from the sidebar or Files panel without losing your sessions.
- **Terminal status bar** — a compact status strip under the terminal with useful session context, plus a review affordance in the titlebar when you have changes to look at.
- **Links open in Lori** — click a URL in the terminal and it opens in Lori’s built-in browser tab instead of bouncing you out to another app.

### Changed

- **Agent switcher** — only agents installed on your machine show up when you switch or replace an agent, so you aren’t offered tools you can’t run.
- **Marketplace Explore** — clearer browsing when discovering apps, plugins, and skills.
- **Files panel** — the file tree stays in sync as files change on disk.
- **Snappier sessions** — switching sessions, opening tabs, and everyday git/UI actions feel more responsive.
- **Color system** — semantic colors now use OKLCH for more consistent themes across light and dark Graphite, including the terminal.

### Fixed

- **Codex hand-off** — continuing a conversation from Codex into another coding agent keeps more of the prior chat, so the next agent isn’t starting from a blank slate.
- **Workspace access after Mac restart** — Lori no longer treats a blocked folder as “not a workspace”; you get a clear message and a path to restore access.
- **Claude session titles** — sessions that start with a local slash command no longer pick up the internal “Caveat…” harness text as their title.
- **OAuth app card** — connected-app fallback styling follows the active theme instead of a hardcoded indigo.
- **Model download progress** — Ollama download progress animates more smoothly without jank.

## [1.4.8] - 2026-07-12

More reliable connected apps in Hermes, and a cleaner Connections list.

### Fixed

- **Hermes connected apps** — authenticated MCP apps (Cloudflare, Notion, Canva, Hugging Face, and others) now send credentials correctly, so their tools load instead of failing to connect.

### Changed

- **Codex with local models** — choose which Ollama or vLLM model Codex uses from Connections, the same way you can for other providers.
- **Connections list** — provider rows show assigned agents as icons only, without repeating their names in the subtitle.

## [1.4.7] - 2026-07-11

Better provider support across Codex and Hermes.

### Added

- **Codex model picker** — choose which model Codex uses per provider in Connections, the same way you configure Claude.

### Changed

- **Custom providers for Hermes** — your custom OpenAI and Anthropic endpoints now sync into Hermes automatically instead of being skipped.
- **Provider settings copy** — clearer wording that applies to all agents, not just OpenCode.
- **Custom provider icons** — custom providers use the Lori mark for a more consistent look in Connections.

## [1.4.6] - 2026-07-11

Easier project setup and polish across onboarding and the sidebar.

### Added

- **Welcome actions** — open an existing folder, create a new project, or clone a repo right from the empty workspace screen.
- **Markdown preview** — view rendered markdown in the file viewer with a Preview / Raw toggle.

### Changed

- **Onboarding** — refreshed welcome flow with the Lori mark, real agent icons, and ⌘⏎ to continue on every step.
- **Menu bar icon** — Lori now uses the mark in the macOS menu bar.
- **Sidebar and syntax** — tidier hover states and shortcut hints; improved code highlighting in light mode.

## [1.4.5] - 2026-07-11

A refreshed sidebar, built-in browsing, and a smoother experience throughout Lori.

### Added

- **Browser tab** — open a web page right inside Lori alongside your agents and terminals, with back, forward, reload, and URLs that stick around when you come back.

### Changed

- **Sidebar layout** — Workspaces are now at the top so your projects and sessions are front and center; Extensions, Skills, Automations, and Connections sit at the bottom.
- **Cleaner look** — softer borders in the sidebar and Changes panel, and the titlebar flows into the sidebar as one surface.
- **Extensions** — easier to browse and spot what you can install, with nicer loading and empty states when a library is empty.
- **Welcome screen** — clearer prompts when you're getting started, including which agents Lori found on your machine.

### Fixed

- **Browser navigation** — fixed a crash that could happen when moving between pages in a browser tab.

## [1.4.4] - 2026-07-10

A cleaner, more consistent look across Lori.

### Changed

- **Buttons and alerts** — primary actions are easier to spot, and dialogs and notices feel more consistent everywhere you work in Lori.
- **Typography and color** — small labels and metadata are easier to read; accent colors look more cohesive across Automations, Changes, Marketplace, and Settings.

### Fixed

- **Dialog close button** — fixed a distracting highlight on the × button when a dialog first opens on macOS.

## [1.4.3] - 2026-07-09

### Added

- **What's New modal** — after updating Lori, a one-time changelog modal highlights what changed in the new version.

### Changed

- **OAuth success page** — the browser callback page after connecting an app now matches Lori's dark Graphite styling.

## [1.4.2] - 2026-07-09

Marketplace Apps expansion and faster Extensions loading.

### Added

- **More Apps in Extensions** — expanded catalog of remote MCP apps (Amplitude, ClickUp, Cloudflare, Context7, Dropbox, Exa, Heroku, Hugging Face, Miro, Plaid, PostHog, Prisma, Railway, Semgrep, Supabase, Wix, and more) with icons in the marketplace.

### Changed

- **Extensions list loads faster** — the Apps list no longer blocks on OAuth discovery probes while browsing; connection still validates when you connect an app.

### Fixed

- **Linux release builds** — remote AppImage fetch after Docker builds no longer fails due to a broken SSH listing command.

## [1.4.1] - 2026-07-08

Safer tab closes with clearer confirmation copy.

### Added

- **Close tab confirmation** — closing an agent or terminal tab now asks before tearing down the session, so a live agent or shell is not lost by accident.

### Changed

- **Close tab dialog** — clearer titles and messages for agent vs terminal tabs, including when a process is still active.

## [1.4.0] - 2026-07-08

Automations and Cursor join the workspace, with polish across the new Automations experience.

### Added

- **Automations** — run a coding agent task in an isolated git worktree, on demand or on a schedule. Open **Automations** from the sidebar to create jobs, pick a workspace and agent (Claude, Codex, or OpenCode), write an instruction, and choose **Manual** or **Schedule** (hourly, daily, weekly, or custom cron).
- **Automation controls** — set sandbox level (read-only, propose changes, or full write), optional base branch, max runtime, and concurrent run limits. Pause, resume, run now, or cancel in-flight runs from the list or detail view.
- **Automation run history** — each automation has a run log with live status (queued, running, needs permission, succeeded, failed, timed out). Open a run to see duration, branch, exit code, raw output, and a formatted **agent summary** when the CLI provides one.
- **Cursor** — run the Cursor Agent CLI in Lori alongside your other tools. Start and resume sessions, switch tabs like any other agent, and see when it's working, idle, or waiting on you.
- **Extensions and skills for Cursor** — marketplace installs sync into Cursor the same way they do for your other agents.
- **Cursor usage tracking** — token usage from Cursor runs appears in Settings → Usage when the agent reports it.

### Changed

- **Sidebar navigation** — **Automations** sits alongside Extensions, Skills, and Connections with a cleaner, divider-free nav. Re-clicking **Automations** returns you to the list when you're viewing a detail screen.
- **Automation form** — agent picker shows CLI icons; schedule setup uses clearer hour, minute, and weekday controls instead of raw cron by default.
- **Automation run results** — summaries render as formatted markdown in a resizable right sidebar instead of a modal, with a tidier toolbar for **Active** and **Run now**.
- **Overlay behavior** — opening a session from the sidebar closes Automations, and session highlighting clears while a full-panel overlay is open so the UI doesn't look like two places are active at once.
- **Non-git workspaces** — automations run in the project folder when a workspace isn't a git repo.

### Fixed

- **Codex automations** — unattended Codex runs no longer fail with an unexpected-argument error.
- **Cursor permission indicator** — the sidebar correctly shows when Cursor is waiting on shell or MCP approval.

## [1.3.1] - 2026-07-06

Polish for in-app updates and agent status at a glance.

### Changed

- **Update button** — when an update is available, the titlebar control is now a compact blue button that’s easier to spot.
- **Agent status** — running agents use a clearer spinner; permission prompts use a brighter amber pulse so “needs input” stands out from idle grey.

## [1.3.0] - 2026-07-06

Hermes joins the workspace, and Connections works better with more providers.

### Added

- **Hermes** — run Hermes in Lori alongside your other coding tools. Open and resume Hermes sessions, switch tabs like any other agent, and see when it’s working, idle, or waiting on you.
- **Providers for Hermes** — enable your LLM providers for Hermes in Connections; Lori keeps credentials in sync so you don’t have to copy keys by hand.
- **Extensions and skills** — marketplace installs sync into Hermes the same way they do for your other agents.
- **Easier first-time setup** — if you already use Hermes on its own, Lori can import your existing provider setup when you open Connections.

### Fixed

- **Claude Code on Groq and similar providers** — the Claude Code option and **Translated** label show again on OpenAI-style providers where Lori bridges requests locally.

## [1.2.0] - 2026-07-04

Linux support, simpler custom provider setup, and broader compatibility across agents.

### Added

- **Linux support** — Lori is now available on Linux alongside macOS. Download the AppImage, make it executable, and run it. In-app updates work after the first AppImage install.
- **Simpler custom providers** — add a provider with a single URL; Lori detects how to connect automatically.
- **Cross-agent provider routing** — use more custom endpoints with Claude, Codex, and OpenCode without manual setup for each combination.

### Changed

- Custom provider setup uses one URL field instead of separate connection-type choices.
- Clearer experience when pairing custom providers with Claude.

### Fixed

- Custom provider routing stays correct when Lori cannot infer the connection type from the URL alone.

### Platform notes

- **macOS** — Apple Silicon with in-app updates.
- **Linux** — x86_64 AppImage with in-app updates. Users on the legacy bare binary should switch to the AppImage once.
- **Windows** — not supported yet.

## [0.1.3] - 2026-07-03

Faster Changes sidebar, smarter branch switching, and clearer git actions in History.

### Added

- **Branch switch preflight** — before switching branches, Lori checks for conflicting uncommitted files and lets you bring everything along or remove only the conflicting paths.
- **Update from main** in History — on a feature branch in a shared session, pull the latest `main` into your branch without needing a remote tracking branch first.

### Changed

- **Changes file list** stays responsive with thousands of changed files.
- History **Push** and **Pull** show counts against your branch’s remote (`origin`), not misleading numbers vs `main`.
- History git actions are disabled when you’re only *viewing* another branch’s commits — switch to that branch in Changes first.

### Fixed

- Branch switching no longer fails silently on untracked files that would block checkout.
- Lori-owned stash entries are restored safely after a branch switch, with clear messaging if something needs your attention.

## [0.1.2] - 2026-07-03

Branch management and safer quit flow in the Changes sidebar.

### Added

- **Branch picker** in the Changes sidebar — switch to an existing branch or create a new one from the branch badge. Uncommitted changes are preserved when you switch.
- **Quit confirmation** — Lori asks before closing when you have active sessions, so a stray ⌘Q doesn't end your work.

### Changed

- Agent tab label updated from "Claude Code" to **Claude**.
- Refined branch picker and quit dialog styling for clearer actions in light and dark mode.
- Quit dialog shows how many active sessions will be closed.

### Fixed

- Switching to a branch that only exists on the remote now works from the branch picker.
- Creating a new branch from the picker is more reliable.
- Branch-switch warnings (e.g. when restoring your changes needs attention) are shown as notices instead of errors.

## [0.1.1] - 2026-07-02

Patch release with keyboard shortcut improvements, sidebar polish, and git status fixes since v0.1.0.

### Added

- **⌘1–⌘9** shortcuts to switch agent tabs in the active session (display order).
- Terminal find/search support via `@xterm/addon-search`.

### Changed

- Frontend design polish — motion, copy, design tokens, and signature styling.
- Workspace sidebar alignment, symmetry, and selection states.
- Session dialogs and git status refresh performance in the sidebar.

### Fixed

- **⌘N** (new session) works while the terminal (xterm) has focus.
- Git status parsing for renamed and quoted porcelain paths in the Changes sidebar.
- Agent lifecycle hooks transition from permission to running after `PostToolUse`.
- TypeScript errors that blocked production builds.

## [0.1.0] - 2026-07-01

**First release of Lori** — a local desktop control plane for agentic coding on macOS (Apple Silicon).

Lori unifies the AI coding CLIs you already use — Claude Code, Codex, OpenCode, and Antigravity — in one workspace. Configure your MCP servers, skills, and provider keys once, and Lori syncs them into each tool's native format. Move a live conversation from one agent to another without losing context. Everything runs on your machine.

### Highlights

- **One workspace for every agent** — full PTY terminals for Claude Code, Codex, OpenCode, and Antigravity, side by side.
- **Live handoff between tools** — switch a session from one CLI to another mid-conversation through a canonical transcript format.
- **One config plane** — install an MCP plugin, skill, or provider key once; Lori syncs it into each CLI automatically.
- **Lifecycle awareness** — running, idle, and permission states surfaced in the sidebar and macOS menu bar.
- **Full git workflow in-app** — right sidebar with nested file tree, turn-scoped diffs, commit history graph, and commit viewer.
- **Flexible provider routing** — per-agent provider assignment, dual-route gateways, and local inference via Ollama and vLLM.

### Added

#### Workspace & sessions
- Unified workspace running Claude Code, Codex, OpenCode, and Antigravity with full PTY terminals (xterm.js) and native macOS titlebar integration.
- Session model with create, resume, inline rename, restart tab, and switching across CLIs without losing context.
- Mid-session tool switching — hand off live conversations between CLIs via a canonical transcript format.
- Per-session git worktrees — each session can run on its own isolated branch; auto `git init` for non-repo folders. Default isolation mode is **shared** (opt into worktree isolation per session or in Settings).
- Per-agent launch arguments in Settings — pass custom flags to each CLI on session start.
- Onboarding wizard for workspace, appearance, providers, and marketplace setup.
- Optional onboarding email signup for Lori account and product updates (stored locally after server ack).

#### Right sidebar & git
- Right sidebar (`⌘L`) with **Changes**, **Files**, and **History** tabs.
- Nested file tree in the Changes sidebar for browsing staged and unstaged files.
- Turn-scoped Code HUD — syntax-highlighted before/after split diff view in the Changes "This turn" tab.
- Git history graph with commit list, filters, and a commit detail viewer.
- Full git workflow — stage, unstage, commit, push, pull, sync, and in-app PR creation (via `gh`).
- Differentiated Changes and History UX for worktree-isolated vs shared sessions.
- Session title breadcrumb with path-style branch context in the header.

#### Marketplace
- Discover, install, configure, and sync MCP plugins and skills into every supported CLI from a single UI.
- Apps (OAuth MCPs) — connect remote MCP servers (Slack, GitHub, Notion, and more) with native OAuth; no third-party gateway.
- Skill and plugin enable/disable toggles that sync symlinks into each CLI's native directory.
- In-app Ollama install and live hardware-gated model library.

#### LLM providers
- Configure provider API keys once and sync them into each CLI's native config.
- Auto-import and refresh of provider credentials from existing native CLI configs.
- Per-row provider assignment — toggle which agents each provider routes to, with native OpenCode slot support.
- Custom dual-route providers with searchable model pickers (Fireworks, Claude Code gateways, and custom endpoints).
- Multi-slot OpenCode import with active CLI indicators.
- Bundled providers including Anthropic, OpenAI, Google, Ollama, vLLM, Venice AI, and AkashML.
- Local inference support via Ollama (in-app model install) and vLLM (venv-aware detection).

#### Usage & telemetry
- Usage dashboard (Settings → Usage) with per-agent token totals, an activity heatmap, timeseries chart, and session streak stats — sourced from native CLI transcripts.
- Product analytics panels and improved telemetry dashboard metrics.
- Anonymous aggregate usage upload, on by default with opt-out in Settings → Usage.
- Token usage preserved when sessions or workspaces are removed.

#### Platform & settings
- Agent lifecycle hooks — running, idle, and permission states via a local hook server and per-CLI notify plugins; expanded per-agent hook coverage for lifecycle and Code HUD refresh.
- Menu bar tray with hide-on-close, background PTYs, session glance, and native macOS notifications.
- IDE deep-links to open project folders in Cursor, VS Code, JetBrains, and more.
- In-app auto-updater for signed, notarized releases delivered via the titlebar **Update** button.
- Light and dark themes that follow system preference, with full light-mode variants and a font smoothing toggle in Appearance settings.
- About settings tab with version info and worktree base branch configuration.
- Keyboard shortcuts — `⌘\` sidebar, `⌘,` Settings, `⌘N` new session, `⌘K` panel search, `⌘L` right sidebar, `Esc` close overlay.

### Changed

- Replaced violet accent theme with neutral graphite styling; toned-down dark mode with brighter text for clearer contrast.
- Redesigned sidebar agent rows — flat indent, stable status column, git context, and diff stats on session items.
- Redesigned Providers settings with macOS grouped layout, polished modals, and per-row agent controls.
- Default sidebar width set to 220px.
- Title bar is read-only; window dragging works via the native chrome.
- Disabled web-style text selection on app chrome and browser context menu / reload shortcuts in production builds.
- Speed up Changes sidebar and diff review with instant previews and virtualized code lines.
- Simplified worktree Changes header to a compact single row.
- Workspace chevron shown on hover instead of by default.

### Fixed

- Git workflow correctness in the Changes sidebar — fresh repos, untracked folders, stage/commit/push edge cases.
- Code HUD — preview new (untracked) files and reduced diff-panel latency.
- Claude Code token tracking for worktree and shared sessions.
- Antigravity lifecycle flicker — no longer idles on `PostInvocation`.
- Sidebar session indicators for suspended and unloaded sessions.
- Black screen when closing a fullscreen window on macOS.
- Terminal copy on Linux — selections written to the native clipboard when WebKitGTK does not emit a copy event.
- Dual-route provider models, OpenCode import, and Claude model mapping combobox issues.
- Agent switch menu opening unexpectedly when changing tabs.
- Skills explore list flashing on install.
- Telemetry uploads when install ID was never persisted.
- Workspace open/read permission issues.
- VirtualizedCodeLines viewport height initialization on mount.
- macOS tray icon rendering and pre-release UI pattern inconsistencies.

### Security

- macOS build is signed with an Apple Developer ID and notarized; hardened runtime entitlements allow spawning agent CLIs.
- Local hook server authenticates requests with a shared secret (`X-Lori-Secret` header).
- Security audit hardening across the desktop app and telemetry server — fail-closed auth in production, restricted marketplace/OAuth/git attack surfaces, path traversal protections, and safe URL handling in the UI.
- Provider and MCP credentials are stored locally under `~/.lori/`. They are stored in plaintext in this release; OS Keychain integration is planned.

### Known limitations

- macOS Apple Silicon only (Linux fixes are in-tree for future ports).
- Secrets are not yet stored in the OS Keychain.

### System requirements

- macOS 11+ on Apple Silicon (M1 or later).

[Unreleased]: https://github.com/loridotsh/lori/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/loridotsh/lori-updates/releases/tag/v1.6.0
[1.5.9]: https://github.com/loridotsh/lori-updates/releases/tag/v1.5.9
[1.5.8]: https://github.com/loridotsh/lori-updates/releases/tag/v1.5.8
[1.5.7]: https://github.com/loridotsh/lori-updates/releases/tag/v1.5.7
[1.5.6]: https://github.com/loridotsh/lori-updates/releases/tag/v1.5.6
[1.5.5]: https://github.com/loridotsh/lori-updates/releases/tag/v1.5.5
[1.4.1]: https://github.com/loridotsh/lori-updates/releases/tag/v1.4.1
[1.4.0]: https://github.com/loridotsh/lori-updates/releases/tag/v1.4.0
[1.3.1]: https://github.com/loridotsh/lori-updates/releases/tag/v1.3.1
[1.3.0]: https://github.com/loridotsh/lori-updates/releases/tag/v1.3.0
[1.2.0]: https://github.com/loridotsh/lori-updates/releases/tag/v1.2.0
[0.1.3]: https://github.com/loridotsh/lori-updates/releases/tag/v0.1.3
[0.1.2]: https://github.com/loridotsh/lori-updates/releases/tag/v0.1.2
[0.1.1]: https://github.com/loridotsh/lori-updates/releases/tag/v0.1.1
[0.1.0]: https://github.com/loridotsh/lori-updates/releases/tag/v0.1.0
