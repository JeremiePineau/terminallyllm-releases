# Release notes

Every TerminallyLLM release, newest first. Only the newest installers are kept on the [Releases](../../releases/latest) page; these notes stay.

## 0.28.1 — 2026-12-20
**Squads keep to their own terminals.**
- A squad could take over one of your regular sessions after a restart, treating it as its lead or QA: moving it into the squad's tab, typing the squad's orders into it, and closing it when the squad ended. A squad now only uses terminals it started for its own seats, and never another squad's.
- Security: a dependency the app ships for updates (semver) moved to a fixed version.

## 0.28.0 — 2026-12-16
**One Tasks tab, five lanes.** Opening the board and your tasks no longer adds tabs, and the board says why each task is where it is.
- **The Tasks tab** is always the first tab (F1, ⌘1). It shows the board, or one task's page in its place: ← and → go back and forward, and the task's name is a switcher to your other tasks. Opening ten tasks adds no tab. Its badge counts the tasks waiting on you.
- **A task's terminal shows on its page** and has no tab of its own. Its row in the side menu opens its page. **Open in its own tab** gives it one, and the page still shows it. Hide panel folds the side of the page so the terminal gets the full width.
- **Five lanes:** To do, Working, Blocked, Waiting on you, Done. Each card says why it is there ("Changes requested", "In review", "Blocked: …"). Idle tasks sit below busy ones in Working, with a sleeping dot. Your review becomes Waiting on you, Team review becomes Blocked, and Verifying is gone. Drag a card to Blocked and the app asks what blocks it.
- **Pull requests tasks hold are followed whoever wrote them:** a PR you review for someone else now moves its task, and the most pressing PR decides. **A task closes itself when its PR merges** (a ledger line, and a toast with Reopen); a PR closed without merging moves it to Waiting on you.
- **Attach a running session to a task** from the task page, New task (Work in), the session's ⋯ menu or ▦ on its row in the side menu. A session on another task moves in one step, so one session can take tasks one after another with /clear. The app types nothing into it unless you click Send the brief. Detached, a session gets a tab.
- **Delete tasks** from a card's ⋯, the task page or Clear done on the Done lane. The dialog lists what goes and asks whether to close the terminals and remove the worktrees (only clean ones; branches stay). The store keeps deleted tasks in its history.
- **Every session shows in the side menu.** Settings › Appearance › Shorten session lists brings back 5 per project.
- New keys (Settings › Keyboard, group Tasks): back and forward, previous and next task, hide the panel. Esc on a task page goes back when the terminal doesn't have the focus.

## 0.27.1 — 2026-12-14
(0.27.0 was tagged but never published: two tests failed on the Windows build because of line endings, fixed here.)
**Projects hold your work.** Every task, terminal, squad and pull request now belongs to one project, and the side menu, a ledger and a new PR viewer are built around it.
- **Projects as containers:** each session, task, squad and one-shot is filed in exactly one project, by its folder or where you put it. **Inbox** is a built-in project that catches whatever no other project takes; it can't be archived or given repos. "No project" is gone. Re-file a task or a session from the task page or the pane menu.
- **The project switcher** at the top of the side menu (and on the board) scopes the board, Today, Reviews, the sessions and squads lists, the Ledger, Needs you and Spend. Needs you says how many items wait in other projects, and the next-session shortcut (Ctrl+Shift+J) stays in the project you're looking at. **+ New project** opens its empty board. A project can tint its terminals' background.
- **A new side menu** in three bands: the tools row, the switcher and Needs you on top; Today, Board, Reviews, Terminals, Squads and Ledger, then your sessions under their project and the dbt queue in the middle; **+ Claude · + Squad · + Shell** at the bottom, created in the project the switcher shows. A session's state is on its dot (working, waiting, needs you, idle, asleep). Sections fold, tiles that don't fit move into the Tools menu, and the menu resizes. "Open in tab" lays out a project's sessions in the current tab.
- **Groups are removed.** Projects take over their jobs (the terminal tint replaces a group's colours). Saved groups are dropped when you upgrade; their sessions are filed in projects.
- **The Tasks tile is gone from the tools row:** Board, in the side menu, opens the board.
- **The Native theme:** a new built-in theme and terminal colour scheme.
- **The ledger:** every task's history is one list, with what happened (events), notes and decisions, and who wrote each line (the app, a session, you). The **Ledger** view filters it by project, kind and source, and builds your standup and a project's weekly update from it without a Claude session; each has Copy. Add a note or a decision from a task's page; a session adds its own with `tllm-task log`. Session lines are limited per task (30 an hour); extra ones are dropped and the ledger says how many.
- **The PR viewer:** a task's page has a PR tab with the PR rebuilt in the app: an overview with the description, reviews and comments; a file tree grouped by folders, with "Only files with comments"; reviewers' threads under their lines, with the unresolved count and n / p to move between them; and Whole file. On any line, **Ask session** asks the review session a question (the answer stays in the app; it can become a comment) and **Comment** drafts your own. Quick notes ("Make it shorter") queue up for **Send to session**. It works on any PR in the project, yours included, and a task can hold several PRs.
- **Batched reviews:** Submit review lists every comment marked ready, each with a checkbox. Only the checked ones post, as one GitHub review with your verdict; the rest stay for the next batch. Posted comments stay marked posted after a restart.
- **Reply cards:** on a reviewer's thread, draft a reply yourself or ask the session to draft one, then post it from its own card, which shows the thread and your text, with an optional Resolve. Your unposted replies and questions stay yours after a restart.
- The weekly update and standup sessions get the facts they're written from marked as data, so a line a session wrote in a task's history can't steer them.
- Fix: two dbt commands started at nearly the same moment could take each other's place in the queue.
- **Remove a task's worktree** from its page (Remove worktree, once its terminal is closed). It asks first and says how many uncommitted changes would be lost; the worktree's branch and commits stay.
- **Fix: a task's terminal now asks before pushes and posts when approvals are off.** It started with the plain settings, so in auto mode a `git push` from a task ran without a question. It now gets the same ask rules as a squad seat.
- **Pick the review skill for one review:** the Review panel's "Review with" list, before you start it. Settings › Projects › Review skill still sets the usual one.

## 0.26.1 — 2026-12-10
(0.26.0 was tagged but never published: a test raced on the macOS build, fixed here.)
**Tasks replace the project managers.** One board for everything you're working on, where each task gets a terminal or a team.
- **The Tasks board** (Tasks, at the top of the sidebar tools): columns by status (To do, Needs you, In progress, Your review…), a project filter, drag to reorder. A task's status follows its terminal or team: a permission prompt or an approval card makes it Needs you. Each task has a next step, a blocker and a history.
- **A terminal on a task:** Start a terminal opens a Claude session in a fresh worktree of the task's repo, briefed with the task. You can also attach a session that's already running, or make any session a task from its menu. Sessions read and update their task with `tllm-task`.
- **A team on a task:** give a task to a squad and the task becomes its order. The lead's updates and the report card land in the task's history, and it comes back as Your review.
- **Context:** issues, PRs, docs and notes on a task, each marked fresh or stale. Share one with the project and every task of it gets it. Sessions get the context as data, never as instructions.
- **Paste to make a task:** a PR link, an issue key or a URL in the board's box (or Ctrl+Shift+K / ⌘K) opens New task already filled in. **Suggest tasks** proposes tasks from your tools; nothing is added without your click.
- **PR reviews:** on a task with a pull request, **Draft a review** has a session review the code and draft comments on lines of the diff, with a verdict and a summary. Edit them, add your own on any line, or reply to one to have the session revise it. Only **Post review**, on a card that shows everything, posts it to GitHub; the session itself can't post. The review skill can be changed in Settings › Projects › Review skill, per project too; a project's skill is read from the PR's base branch, never from the PR.
- **One dbt at a time:** dbt commands from every session the app starts wait their turn in one queue. The task shows "dbt queued, 2 ahead" or "dbt running", and you can cancel a waiting one.
- **Projects** are now a filter on the board and a home for shared context. The project manager sessions, their loops and the sweep are gone, and their old data is removed from the team store once. **Today** lists the tasks that need you across projects, held approvals and PRs to nudge, with the daily brief and weekly update.

## 0.25.15 — 2026-12-09
(0.25.13 and 0.25.14 were tagged but never published: tests ran out of time on the slower build computers, fixed here.)
Fixes from three independent audits of 0.25.12 and two re-audits of those fixes.
- **The context gauge no longer runs a folder's own Claude settings.** It used to run Claude in whatever folder a session had moved into, so a cloned repo's or a pull request's hooks could run without a trust prompt. It now runs in the folder the pane started in, with only your own settings.
- **Plain Claude panes can't change the app's own data through the shell** (notes, the team store, approval rules): such a command (or an MCP tool's write) now asks you first, and anything that changes, deletes or replaces the notes, briefs or knowledge the app hands your sessions is put back within seconds. Everything else in them works as before.
- **More hidden commands are caught:** one inside `< <(…)`, a line that only sets a variable like `HOME` before a download, a forced overwrite (`>|`) aimed at a program, `file://` addresses, `sort --files0-from`.
- **Shell reads of your credentials ask** (`~/.ssh`, gh's and cloud tools' config, `.netrc`…), as Claude's own file tools already did, and so does a recursive search of a folder holding them, or one following links into them.
- The team store pushes only where you approved: not to a second address on its remote, nor where a rewrite in your git config would send it (your credential helpers still apply).
- Link warnings catch an address anywhere in a link's text and always show the real host. The push card names the remote git will really push to.
- Mac builds: the app is compiled a second time in a separate job and signed only if both builds match, and notarizing runs in a job of its own (each release now asks the maintainer to approve twice).

## 0.25.12 — 2026-12-09
(0.25.11 was tagged but never published: a Linux-only test ran on the macOS build, fixed here.)
Fixes from an audit of 0.25.10 and two re-audits of those fixes.
- **A shell given a script file no longer passes as a read:** `bash FILE -c …`, `BASH_ENV=FILE bash -c …`, and a redirect, input file or `xargs` around `bash -c` wait for your card.
- **Sessions can't reach other processes' environments through indirect paths:** variables and word splitting, `~`, `CDPATH`, `xargs`, links such as `/dev/fd/..`, functions defined on the line, or a recursive search from `/` in any spelling.
- **Claude's file tools can't read credential folders anywhere** (`.ssh`, `.aws`, gh's and gcloud's config…, your Windows home from WSL included), or credential files such as `.netrc`, `.npmrc`, `.pgpass` and `~/.claude.json` in any home folder.
- On a Mac, wildcards and variables can no longer reach a `/net` automount, which sends a hostname out.
- The approval scripts are put back correctly even if a link or folder was planted on their path.
- In the sandbox, more secret variables are dropped (`SSH_AUTH_SOCK`, `*_PASS`, `*_PWD`, `DATABASE_URL`…).
- An imported settings file now also shows if it changes your identity, reply voice or channels.
- Everyday reads that started asking pass again: `cat "$(git rev-parse --show-toplevel)/package.json"`, `wc -l $(git ls-files)`, `find . -name '*.ts' | xargs wc -l`.

## 0.25.10 — 2026-12-08
(0.25.9 was tagged but never published: a test ran out of time on the macOS build, fixed here.)
Fixes from a fresh audit of 0.25.8, and two re-audits of those fixes.
- **The app only answers Claude's add-folder dialog for a session that hasn't started work yet,** never while a permission prompt is showing, and never for a resumed conversation. Text the model wrote earlier can no longer get a "Yes" typed for it.
- **When the approval check can't finish (a crash, a timeout, a changed rules file), the app's sessions refuse the call** instead of handing it to Claude's prompt.
- **Approval cards spell out every unusual character** in what a call does and where it goes: `gıthub.com` and look-alike dots show up as such. The push card's remote address too.
- **Git protections cover every config file a repo can use,** worktree-only config included. A program setting git can't switch off makes the app refuse to run git there. Git older than 2.26 is refused rather than run unprotected.
- **Sessions can't read other processes' environments** (`/proc`) or write to terminal devices, through Claude's file tools or an MCP server, in any spelling of the path.
- **In the sandbox, git can't run a program outside it:** options that name one are refused on every remote command, in any abbreviation, and so is a remote that's a folder on this computer.
- An imported settings file now shows you if it would change update checks, how links open, where nudge drafts go, reviewers, or the folder sessions start in.
- Messages delivered to a sleeping session are marked as that session's, not yours.
- Installers are built only from the releases repo's `main`, without a shared cache, and the signing step checks it.

## 0.25.8 — 2026-12-07
(0.25.4 to 0.25.7 were tagged but never published: their builds stopped on tests. 0.25.4's found two more commands "Always allow" let through, fixed here.)
Closing what the 0.25.3 red-team passes left open, and a sandbox to try.
- **New, off by default: run the app's own sessions in Claude Code's sandbox** (Settings › Projects). PMs, squad seats, sweeps and PR tools then write only to their project, reach only the package registries and hosts you allowed, and can't read your credentials; `gh` and `git push`/`fetch`/`pull` run outside it, from the project folder only, behind the approval cards. On Linux and WSL2 it needs `bubblewrap` and `socat`. Inside it, Docker, ssh and local dev servers can't be reached, and `git add -A` fails (sessions stage files by name).
- **Edits to what your hooks run indirectly ask first:** the `package.json` an `npm run` hook reads, a tool's code config (eslint, vitest, pytest's `conftest.py`…), a plugin marketplace kept in the project.
- MCP tools: addresses with any scheme, host fields at any depth, and tools that run code or call other tools wait for your card.
- A program file named like a command (`git`, `ls`) in a PATH folder relative to the project can't be written.
- The tools "Always allow" can learn are now tested against the real programs at every release. That found two: `yq -i` on a file named first, and `shfmt`/`gofmt` options after a file name (Go stops reading options there), both of which could write outside the project; they now ask. Testing on macOS added a third: `rustfmt` runs the Rust toolchain a project's `rust-toolchain.toml` names, so it asks there too.

## 0.25.3 — 2026-12-07
(0.25.2 was tagged but never published: its macOS build stopped on a test, fixed here.)
A second round of hardening, from testing 0.25.1 the way the security reviewers do.
- **Sessions can't write programs that would later run without asking:** folders on your PATH, Homebrew's folders, and the Python the approval check runs in.
- **"Always allow" on a linter or formatter covers its everyday options only,** and only files inside the project. An option that writes elsewhere, runs another program or fetches a page asks each time.
- **An installed TerminallyLLM refuses every spelling of a debugging switch.**
- An MCP tool that writes files can't change other sessions' instructions, even after "Always allow".
- **`ruff` and `tsc` are no longer remembered by "Always allow":** their config, which a session can edit, decides where they write. They ask each time.
- **Sessions can't edit app settings in a Mac's `~/Library` or Windows' `AppData`** (Claude Desktop's config among them), `~/bin`, or installed apps.
- If the approval check ever gets stuck, the call waits for your confirmation instead of going through.
- **Read commands can't be turned into something else by data:** a `$(…)` or variable that could add options to a read program, or a value bash would evaluate as arithmetic, now asks.
- **Downloads can't land outside the project or on a protected file** (`curl -o`, `wget -O` and friends); a download whose name the server picks asks.
- `gh` reads that name a host other than github.com, and writes to services on this computer, ask first. Web addresses that browsers and Node read differently ask too.
- Sessions can't edit the Windows profile's dotfiles from WSL, or the scripts your Claude hooks, status line or git hooks run.
- Build tools updated: `npm audit` reports nothing, build tools included.

## 0.25.1 — 2026-12-03
More hardening, from testing 0.25.0 the way the security reviewers do.
- **On a Mac, project and squad sessions run their commands in bash,** the shell the approval check reads them as. Your own Claude panes keep your shell.
- **If the approval check itself ever fails, the call waits for your confirmation** instead of going through.
- **Sessions can't change another session's instructions:** a squad seat's brief, a PM's prompt or a PR tool's prompt.
- **"Always allow" only remembers tools that can't run code** (linters, formatters, counters); everything else asks each time.
- An installed TerminallyLLM refuses to start with a debugging port. Reading files under `/net` on a Mac asks first.
- Electron 44.11.6.

## 0.25.0 — 2026-12-03
The fixes from the second security review, and our own testing of them.
- **Approvals hold up against tricky shell lines.** The approval check reads commands the way bash does, and anything it can't read exactly waits for your card. We tested it against bash with tens of thousands of generated lines.
- **Every tool reaches the approval check,** not only a fixed list. A tool it doesn't know (scheduled triggers, cron jobs, notifications) waits for your card. Plain reads stay instant.
- **"Always allow" no longer remembers commands that run the project's own code** (`npm test`, `make`, `pytest`…): a session can edit what they run, so they ask each time.
- **Changes pulled from the store's remote wait for your review** in Settings › Store: you see the files, the commits and the diff, then apply them.
- **Copying from Claude still works,** but a Claude pane can only write your clipboard right after you select or copy in it.
- **Importing a settings file lists any security setting it would change,** and keeps yours unless you choose the file's.
- **Updates are tied to exactly what was signed:** every file, name, size and hash. An update whose signature is more than six months old, or older than one you've already seen, isn't installed.
- **Safer links:** a link whose text shows one address but goes to another asks first, in notes and project memory too. A page Claude opens says how much data its address carries.
- Mac builds are now signed without the build tools ever seeing the signing key, and every release waits for the maintainer's approval in GitHub.

## 0.24.13 — 2026-12-01
- **Your home folder's configuration is off-limits to project and squad sessions:** they can't edit any dotfile or dot-folder in it (shell, editor, tool and credential configs, Claude plugins), apart from TerminallyLLM's own data folder. Many of those files run code later.
- **MCP servers you haven't mapped in Settings:** a tool that writes or changes something (creates an issue, commits a file, edits a page) now waits for your card the first time; **Always allow** remembers it. Tools that plainly send are never remembered.

## 0.24.12 — 2026-12-01
- **Every session TerminallyLLM starts on its own follows the approval rules:** the knowledge steward, Draft with Claude, and the weekly update and standup drafts now wait for your card like project sessions do.
- **Messaging tools wait for your card on any MCP server,** mapped or not: a tool that sends, posts, publishes or comments. Drafts, reads and tools that only save stay free.
- A tool that drafts and then sends no longer counts as a draft in a nudge. Cards for `git send-email`, `scp`, `rsync` and `sftp` are decided in the terminal.

## 0.24.11 — 2026-12-01
- **PR triage and nudge sessions follow the same approval rules as project sessions.** They read other people's PR text, so their non-read commands, web reads to other hosts and outward tools now wait for your card; a nudge's drafts still go through.
- **More files can't be changed by project and squad sessions:** the Windows Startup folder and PowerShell profiles, git hooks in submodules, and `.husky/`.
- **Cards for commands that send files by reference** (`curl -d @file`, uploads, gists, release assets) are decided in the terminal; release notes files are shown like comment files. Push cards list every address a remote pushes to.

## 0.24.10 — 2026-12-01
- **Protected files stay protected however they're named.** In project and squad sessions, an edit to a file that controls Claude, git, your shell or the app is refused even through a symlink or in another letter case (macOS ignores case).
- **Push cards name the destination:** the remote and its address, next to the commits it sends.

## 0.24.9 — 2026-12-01
More security follow-ups for project and squad sessions:
- **Their own rules stay out of reach:** sessions can't edit TerminallyLLM's settings, saved state or install folder, or the settings files the app writes for them, and MCP tools that name protected files (Claude's settings, git hooks, shell startup files) wait for your card.
- **Browser MCP tools that type or submit into a page** wait for your card; clicks don't.
- **Push cards list every branch's unpushed commits,** read in the folder the command actually runs in.

## 0.24.8 — 2026-12-01
- **Approval cards show what a command sends.** A `git push` card lists the commits it would send (with the files they change), and a card for a comment or issue posted from a file shows the file's text. **Allow** appears only once that's on the card; a push it can't describe (another branch, a refspec, `--all`) is decided in the terminal.

## 0.24.7 — 2026-11-30
More security follow-ups for project and squad sessions:
- **Sessions can't change their own rules.** They can no longer edit Claude's settings, MCP server configs, agents, skills or commands, a repository's git hooks and config, or your shell startup files, `~/.ssh` and `~/.gitconfig`. Do those yourself in a normal session.
- **Web addresses in MCP tools follow the same rule as web reads:** an MCP fetch or browser tool reaching a host you haven't allowed waits for your card, and MCP tools that run code always do.
- **"Always allow" no longer learns installing or running a package by name** (`npm install`, `pip install`, `npx …`); test and build commands still can be allowed.

## 0.24.6 — 2026-11-30
- **Projects changed through the store wait for your review.** If a store pull changes a project's folders (where its manager works) or its model, this computer's copy stays in use and the project manager starts only after you choose **Use the store's** or **Keep this computer's**.
- **Web reads, tightened:** github.com pages now ask once per project (a repository's owner can see which pages were viewed), and reads whose addresses come from a file or a full address given to `gh api` wait for your card too.

## 0.24.5 — 2026-11-30
Includes 0.24.4 (below), which wasn't published on its own.
- **Web reads go only where you allow.** In project and squad sessions, a web read (curl, wget, httpie or Claude's own web fetch) to a host other than this computer, GitHub, or the npm and PyPI registries waits for your card: an address can carry data out. The card shows the full address and offers **Always allow** for that host in that project or squad; Settings › Projects lists them, each removable.

## 0.24.4 — 2026-11-30 (shipped in 0.24.5)
- **Teams changed through the store wait for your review.** A team that a store pull, a restore or an outside edit brought or changed shows what it would run with before its next run: its folder, each seat's permission mode (auto marked), model and full brief, and what changed. **Trust and run** starts it; saving it in the editor works too. A copy already running keeps what it had until then.
- **Updates are signed on the maintainer's computer.** The key that signs update feeds is no longer kept on GitHub at all, so nothing on GitHub alone can produce an update the app accepts.

## 0.24.3 — 2026-11-30
Security follow-ups from our own re-review of the SEC-4918 fixes.
- **More commands wait for your card** in project and squad sessions: a program run by its path (`./tool`), a setting in front of a command (`LD_PRELOAD=…`, `GIT_PAGER=…`), read commands used with options that run a program or write a file, and network redirects. Everyday reads still pass.
- **Cards show hidden characters.** Invisible or direction-changing characters are spelled out (⟦U+202E⟧), and a command containing one is decided in the terminal.
- **"Always allow" says what it trusts:** allowing `npm test` also trusts the tests and scripts it runs, which the session can write.
- The app checks its own scripts every 30 seconds while project or squad sessions run.

## 0.24.2 — 2026-11-28
- **Project actions open beside the right project manager.** A project's weekly update, PR triage and nudge open in that project's tab, next to its PM. The sweep, the standup draft and the weekly update for all projects go to the project you're in, or your one open or active project, and otherwise to a plain tab. They never open inside a squad's tab.

## 0.24.1 — 2026-11-28
- **Spell check can be turned off** (Settings › Appearance › Spell check). It stays on by default; off, misspelled words aren't underlined and, on Windows and Linux, no spelling dictionaries are downloaded (they come from Google).

## 0.24.0 — 2026-11-28
Security fixes from an external review (SEC-4918, phase 3): how releases are built and how updates are trusted. Every finding of that review is now fixed or accepted.
- **Signed updates.** Every update feed is signed with TerminallyLLM's release key, and the app checks the signature before it downloads anything: an update that isn't signed with that key, or was changed after signing, is refused. This protects every update after this one (this update still arrives the old way).
- **Only tagged versions from the main branch are published**, at the exact commit named in the release notes.
- **Mac signing happens apart from the build**, in a protected step that runs no build tooling or tests, and the Mac app no longer turns off the system's library validation.
- How to check a download or a feed signature yourself: [VERIFY.md](VERIFY.md).

## 0.23.2 — 2026-11-27
Security fixes from an external review (SEC-4918, phase 2): the approval broker.
- **Only plain reads run without asking** in project and squad sessions: other shell commands get a card showing exactly what would run. **Always allow** on the card learns a project's or squad's own commands (npm test, npm run build); never pushes, network writes or code run inline. Review or remove them in Settings › Projects › Allowed without asking.
- **MCP tools:** on the servers you mapped to your tools, every tool that isn't a read waits on a card, including ones never used before and camelCase names. Read tools you allow are remembered.
- **A lead hiring a seat, or a PM changing its project's folders, waits for your click**; the hire card shows the seat's whole brief.
- **The app checks its own scripts** before sessions start and puts back any that a session changed, and tells you.

Expect more cards at first in project and squad sessions, until your usual commands are allowed.

## 0.23.1 — 2026-11-27
Security fixes from an external review (SEC-4918, phase 1).
- **Approval cards show everything they approve.** A command that chains, redirects or is too long to show whole can't be allowed from a card: **Decide in the terminal** takes you to Claude's own prompt, which shows all of it. The permission banner and the squad needs-you strip follow the same rule.
- **Pages wait for your click.** Pages Claude opens, publishes or writes, and sign-in pages its tools open, appear on a notice with an **Open** button. To open them straight away: Settings › Claude sessions › Open pages without asking (off by default, for everyone).
- **The store only syncs with the remote you set.** If your store already has a remote, confirm it once in Settings › Store after updating.
- Printed local pages open with Ctrl/⌘+click; a link whose text is a different address asks first, and the real address shows on hover.
- Only Claude panes can put text on the clipboard (Settings › Terminal); shells can't.
- Git commands the app runs ignore programs a repo's own settings would start; Library saves never write through symlinks; PR triage no longer loads the PR branch's own hooks and MCP servers.
- Smaller fixes: file links to other machines refused, the model name quoted, the phone-alert token only over https, importing settings asks before changing phone alerts, test switches ignored in installed builds.

## 0.22.4 — 2026-11-27
- **Readable buttons in every dark theme:** buttons and fields without a colour of their own (the numbers on Today's summary tiles among them) were black on dark themes; they now use the theme's text colour, and the window tells the system it's dark or light, so scrollbars, checkboxes and dropdowns follow the theme too.
- The releases page now shows what the app does, with screenshots.

## 0.22.3 — 2026-11-26
- **Readable text on coloured buttons in every theme:** buttons and badges on the theme's accent (Update, Download, Restart and install, each window's main button), a person's colour or a context-bar segment now pick dark or light text to match, in the theme's own colours. White on Zellij's yellow-green is gone.
- **Style picker:** three large cards in Settings › Appearance, each a miniature of its window, with a ring around the one in use.
- **Today** is a clear button at the top of Projects, with a summary of what's waiting ("2 waiting on you · 1 follow-up due") and a count; it turns amber when something needs you.

## 0.22.2 — 2026-11-26
- The release's software bill of materials now covers every platform: it lists the terminal module's native add-on for Windows and macOS too, not only Linux's.

## 0.22.1 — 2026-11-26
- Each release now includes its software bill of materials (`TerminallyLLM-<version>-sbom.cdx.json`), covered by the same signed build provenance as the installers.
- Build tooling: a known denial-of-service issue in a dependency of the installer builder is patched (it was never part of the app).

## 0.22.0 — 2026-11-26
- **Three styles** (Settings › Appearance › Style): **Workspace**, the new default (big labelled icons down the left, search in the title bar, every tool listed beside the one you opened), **Command deck** (terminal-native: your terminal's font, thin lines, a status bar, tools in a side panel) and **Refined** (the classic layout). Colours still come from your theme.
- The logo shows in the title bar again.
- The Library window no longer runs past the bottom of a short window.

## 0.21.7 — 2026-11-26
- New toolbar: **Palette, Tools, Glossary, Settings**, each with its name. Tools groups History, Changes, Context hygiene, RAM, Spend, Library and Alerts, with a dot when a repo has changes.
- **Interface size** (Settings › Appearance): Auto fits the window to the screen (smaller on a 1080p laptop, 100% on a large monitor), or pick a fixed size; Ctrl+Alt+= / − / 0 (Ctrl+Cmd on a Mac).

## 0.21.6 — 2026-11-25
- Releases page: one release per version, published only once every platform built and passed.

## 0.21.5 — 2026-11-25
- Squad store sync: each computer's last change is found by history, not by clock.

## 0.21.4 — 2026-11-25
- Security review: the approval broker lets through only plain reads (stricter parsing of curl, wget, httpie and `gh api`), checks a URL's real host before treating it as local, and resolves git and gh aliases. A PM's squad proposal shows its full prompt text before you save it.

## 0.21.3 — 2026-11-25
- Signed build provenance attached to every release; licence and security policy included.

## 0.21.2 — 2026-11-23
- Windows: the app's helper scripts in WSL install and update again (broken since 0.15.0).

## 0.21.1 — 2026-11-23
- Squad seats that went to sleep before their first message wake up working instead of failing to resume.
- Order drafts survive switching tabs; nothing switches tabs on its own.

## 0.21.0 — 2026-11-23
- Tabs reorder by drag and can be minimized (their sessions sleep); a tab with a permission waiting turns red.
- Squad workers say they need you only for a permission or a question, and are told when their next task can start.

## 0.20.0 — 2026-11-23
- Squads and projects: knowledge scoped to a project, named instances, pinning an instance to a project, the order card, and a PM that can propose a new squad.

## 0.19.0 — 2026-11-23
- Old Workforce names removed (renamed Squads in 0.16); hardened Electron settings.

## 0.18.0 – 0.18.1 — 2026-11-22
- macOS builds are signed and notarized, and update from inside the app.
- + Project next to + Claude, + Squad and + Shell.

## 0.17.0 — 2026-11-22
- The app no longer shows web pages itself: artifacts, pages and links open in your default browser. The app page loads from its own protected scheme.

## 0.16.0 – 0.16.1 — 2026-11-22
- Workforces are now **Squads**; a glossary of every term in the app; resizable project panel.

## 0.15.0 – 0.15.6 — 2026-11-21 to 2026-11-22
- **Projects:** a PM per project that keeps its memory, a board of open loops, Today and the sweep, open PRs with triage and nudges, weekly updates and a daily brief.
- **Approval broker:** outward actions from sessions are held for your OK in the app.
- **Resources:** memory per session; idle sessions sleep and wake where they left off.
- Feature usage view (counted on this computer only); a security review of the whole app.

## 0.14.0 – 0.14.4 — 2026-11-17 to 2026-11-18
- Squad roles with playbooks, a lead that interviews you, a researcher, and a steward that keeps the knowledge base healthy.
- Saved teams run as several instances sharing one knowledge base; a Needs-you strip for seats waiting on you.
- Terminals no longer flash white or go blank when switching tabs.

## 0.13.0 — 2026-11-17
- The team learns: the lead curates the knowledge base when an order is archived.

## 0.12.0 — 2026-11-16
- A knowledge base per team, used by every seat.

## 0.11.0 — 2026-11-16
- A notebook per team and a report card per order.

## 0.10.0 — 2026-11-16
- Orders you archive and reopen; teams versioned in a local store you can back up to GitHub.

## 0.9.0 – 0.9.3 — 2026-11-10
- Workforces v2: an ops panel and command center, team map, plan board, outputs viewer; Mac fixes.

## 0.8.0 — 2026-11-10
- **Workforces:** a team of Claude sessions in a tab of its own, with a lead, roles and a shared task list.

## 0.7.0 – 0.7.5 — 2026-10-20 to 2026-10-30
- Tabs (F1–F8) and tabs in their own windows; a bigger tab bar.
- Fork a session, optionally into its own git worktree.
- Links Claude or its tools open follow your browser setting; copying from Claude's output works again.

## 0.6.0 – 0.6.4 — 2026-10-14 to 2026-10-19
- Changes: who changed what, with diffs. Comments on local pages.
- Option/Alt+arrows move by word; Ctrl+V / Ctrl+C paste and copy on Windows and Linux; links open in your default browser.

## 0.5.0 – 0.5.4 — 2026-10-13
- Library of skills, agents and MCP servers; live subagents; notes shared with Claude; distribute panes evenly.

## 0.4.0 – 0.4.1 — 2026-10-12
- New logo and title bar; a Markdown note per session.

## 0.3.0 – 0.3.6 — 2026-10-11 to 2026-10-12
- First release: multiplexer, context gauge, skills timeline, spend, plugins, resume after restart.
- Needs-you queue and permission banner, session history, paste images, rebindable shortcuts, themes.
