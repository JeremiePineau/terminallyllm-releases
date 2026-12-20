# TerminallyLLM

<p align="center"><img src="logo.svg" width="180" alt="TerminallyLLM logo: an IV bag with Claude's starburst dripping into a terminal prompt"></p>

<p align="center"><b><i>LLMs straight into my veins.</i></b></p>

**A desktop terminal built around Claude Code.** It's a multiplexer in the spirit of zellij, with a
visual layer showing what the plain CLI can't: how full each session's context is, which one is
waiting for you, which skills each prompt triggered, and the pages it publishes, one click away in your
browser. It runs the real `claude` CLI: your login, plugins and skills work as they do in any terminal.

<!-- release-status -->
> **Status:** v0.28.1, released 2026-12-20. Built and tested on Windows, Linux and macOS.

![TerminallyLLM: three Claude sessions working side by side in one tab](screenshots/hero.png)

**[Download the latest release](../../releases/latest)** for macOS, Windows or Linux.

## What it does

### Sessions side by side
Split panes in any direction and resize them. Each session shows its context gauge, what it's doing right now, and a mark when it needs you, even in the background. Sessions come back after a restart, Claude conversations included.

### Projects hold your work
Every session, task, squad and pull request belongs to one project, filed by its folder or where you put it; **Inbox** catches the rest. The project switcher at the top of the side menu scopes everything you see, from the board to Needs you, and says what waits in other projects. A project can tint its terminals, so production looks unmistakably red. **Tabs** (F1–F8, ⌘1–⌘8 on a Mac) still hold a layout of sessions each, after the Tasks tab, which is always first: drag a session onto a tab to move it, open a project's sessions in a tab with one click, or move a tab to a window of its own on a second monitor.

![Two tabs, Shop and Prod; the Prod sessions in red-tinted terminals](screenshots/tabs.png)

### The side menu
Three bands: your tools, the project switcher and what needs you on top; Today, Board, Reviews, Terminals, Squads and Ledger, then your sessions under their project and the dbt queue in the middle; new Claude sessions, squads and shells at the bottom, created in the project you're looking at. Each session's state is on its dot: working, waiting, needs you, idle or asleep. Sections fold, and the menu fits any width.

### Squads
A team of Claude sessions with a lead: you give the lead an order, it plans the tasks and hands them to the seats (a builder in its own git worktree, a reviewer…). The roster shows what each one is doing; the plan, feed and outputs show the work.

![A squad: the lead plans three tasks from an order and the builder works through them](screenshots/squad.png)

### Tasks
The first tab is always Tasks: a board of everything you're working on, in five lanes (To do, Working, Blocked, Waiting on you, Done), and each task's page opens in its place, so tasks never pile up as tabs. Give a task a terminal of its own (a Claude session in a fresh worktree, shown on its page), attach a session that's already running, or hand it to a squad, and its lane follows what they do; the card says why. A permission prompt moves it to Waiting on you, a PR waiting on reviewers to Blocked, and a merged PR closes it. Each task carries its context (issues, PRs, docs, notes, marked fresh or stale), and a project shares context with all its tasks. Paste a PR link or an issue key to make a task.

![The Tasks board: tasks in five lanes, each card saying why it is there](screenshots/board.png)

**The ledger:** every task's history in one list: what happened, notes and decisions, and who wrote each line (the app, a session or you). Filter it by project, kind and source; your standup and a project's weekly update are built from it, ready to copy. **Today** lists what needs you, with a daily brief.

![Today: tasks that need you or wait on your review, across projects](screenshots/today.png)

### PR reviews you can talk to
A task's PR tab rebuilds the pull request: its description and reviews, a file tree, reviewers' threads under their lines (jump between the open ones with n and p), and any file whole. On any line, **Ask session** puts a question to the review session (the answer stays in the app, and can become a comment), or **Comment** drafts your own. A session drafts comments too. When you're ready, **Submit review** lists every comment marked ready with a checkbox, and only the ones you check are posted, as one review; the rest wait for the next batch. A reply to a reviewer's thread posts from its own card, with an optional Resolve. It works on any PR in the project, yours included, and nothing reaches GitHub without your click on a card that shows all of it.

### Outward actions wait for your OK
A push, a post or a network call that writes from a session the app started is held on a card until you allow it, deny it with a reason Claude sees, or let Claude's own prompt decide. Every tool goes through this check. A command it can't read exactly waits for you too. If the check itself can't run, the call is refused, never let through. If you want more, those sessions can also run in Claude Code's sandbox (Settings › Projects, off by default): they write only to their project, reach only the package registries and hosts you allowed, and can't read your credentials.

![An approval card: a session wants to push, and waits for Allow or Deny](screenshots/approval.png)

### See what changed
**Changes** lists every repo your sessions touched, which session changed each file, and the diff, unified or side by side. The other tools sit beside it: session history, context hygiene, memory per session (idle ones sleep and wake where they left off), the library of skills, agents and MCP servers, and phone alerts.

![Changes: two repos, each file tagged with the session that changed it, and its diff](screenshots/changes.png)

### Three styles
**Workspace** (big labelled icons down the left), **Command deck** (terminal-native, with a status bar) or **Refined** (the classic layout), with any colour theme. Interface size fits the window to your screen.

| Workspace | Command deck | Refined |
|---|---|---|
| ![Workspace style](screenshots/style-workspace.png) | ![Command deck style](screenshots/style-deck.png) | ![Refined style](screenshots/style-refined.png) |

## Download
Get the newest build from **[Releases](../../releases/latest)**:

| Platform | File |
|---|---|
| macOS (Apple Silicon) | `TerminallyLLM-<version>-arm64.dmg` |
| macOS (Intel) | `TerminallyLLM-<version>.dmg` |
| Windows | `TerminallyLLM-Setup-<version>.exe` |
| Linux | `TerminallyLLM-<version>.AppImage`, or `terminallyllm_<version>_amd64.deb` |

**Updates:**
- **macOS, Windows, Linux AppImage:** from inside the app (Settings › Updates & about). Nothing downloads or installs without your click.
- **Signed updates (from 0.24.0):** every update feed is signed with TerminallyLLM's release key, and the app refuses an update whose signature doesn't check out.
- **`.deb`:** install each new version with your package manager.

**Signing:**
- **macOS:** builds are signed with a Developer ID and notarized by Apple.
- **Windows:** builds aren't code-signed, so SmartScreen warns the first time ("More info → Run anyway").

## Requirements
- **Claude Code** (the `claude` CLI), installed and signed in. TerminallyLLM runs it; it doesn't replace it.
- **Windows:** WSL, with Claude Code installed inside it.

## The other files on the release
- **`latest.yml`, `latest-mac.yml`, `latest-linux.yml`:** the update feeds the app reads.
- **`latest*.yml.sig`:** each feed's signature by the release key (Ed25519), checked by the app before it downloads an update.
- **`.zip` and `.blockmap` files:** the files those updates download.
- **`TerminallyLLM-provenance.sigstore.json`:** signed build provenance for every file.
- **`TerminallyLLM-<version>-sbom.cdx.json`:** the software bill of materials (CycloneDX): every JavaScript package inside the app, with its version.

## More
- **This repository:** installers and the update feed the app checks (readable without a token); the source is in a private repository.
- **What's new:** every release's notes, newest first, in [CHANGELOG.md](CHANGELOG.md). Only the newest installers are kept; the notes stay.
- **Verifying a download:** see [VERIFY.md](VERIFY.md).
- **Security issues:** report them privately, as described in [SECURITY.md](SECURITY.md).
- **Licence:** proprietary; see [LICENSE](LICENSE).
