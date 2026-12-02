# Claude Session Bar

English | [繁體中文](README.md)

A menu bar dashboard for Claude Code sessions on macOS: it lists every open session, tells you what each one is waiting on, and jumps to the matching iTerm2 or Ghostty tab with one click.

> This is an unofficial personal project. It is not affiliated with or endorsed by Anthropic.

<p align="center"><img src="docs/screenshot-en.png" width="512" alt="The menu bar icon and the open session list"></p>

## Requirements

- macOS 14 or later, with the Xcode Command Line Tools (Swift 5.9+)
- [iTerm2](https://iterm2.com/) or [Ghostty](https://ghostty.org/) 1.3 or later — sessions must run in one of them for click-to-jump and opening new tabs (see "Terminals" below for Ghostty's limits)
- The [Claude Code](https://docs.claude.com/en/docs/claude-code) CLI (`claude`), logged in
- Optional: [GitHub CLI](https://cli.github.com/) (`gh`) for PR / CI status, Cursor, VS Code or another editor for opening branches

## Install

1. Make sure the Xcode Command Line Tools are installed (`swift --version` prints a version if they are; otherwise run):

   ```bash
   xcode-select --install
   ```

2. Clone, build and install:

   ```bash
   git clone https://github.com/kenhaowang/ClaudeSessionBar.git
   cd ClaudeSessionBar
   ./build.sh install                   # build, copy to ~/Applications/ClaudeSessionBar.app and launch
   ```

   The app is built and signed on your own Mac, so Gatekeeper does not block it.

3. Install the Claude Code hooks (they tell the app which session is waiting for a permission and which just finished):

   ```bash
   python3 install_hooks.py    # writes ~/.claude/settings.json, backing up any existing file first
   ```

   Claude Code reads hooks when a session starts, so sessions that are already open need a restart to pick them up.

4. Click the menu bar icon:
   - The first time you click a session or open a tab, macOS asks whether the app may control iTerm2 / Ghostty — click "Allow"
   - Turn on "Launch at Login" at the bottom if you like
   - The gear at the top right switches the interface language (繁體中文 / English)
   - Click ＋ → "Working directory: … (Change…)" at the bottom to set where new sessions start

## Update

```bash
cd ClaudeSessionBar
git pull
./build.sh install                       # quits the running copy and launches the new one
python3 install_hooks.py        # only needed when the hooks changed; safe to re-run
```

## Uninstall

```bash
/usr/bin/python3 install_hooks.py --uninstall
rm -rf ~/Applications/ClaudeSessionBar.app ~/.claude/session-dashboard
```

## Where the data comes from

| Information | Source |
|---|---|
| Session list, running / idle | `claude agents --json` |
| Title, branch, when you last spoke | `~/.claude/projects/**/<sessionId>.jsonl` |
| Waiting for permission, background work | hooks write to `~/.claude/session-dashboard/state/` |
| What it is waiting on, suggested name | `claude -p --model haiku` after each turn (uses your own Claude login and counts toward your usage), cached in `summaries/` |
| Custom names, manual states | `names.json`, `overrides.json` |

A manually set state goes back to automatic the next time you send that session a message.

## New session

＋ in the header opens a menu; each choice opens a new tab in the terminal's current window and runs `claude` in the working directory (see "Terminals" below for which terminal):

- "Just Open a New Tab": the session isn't put in any group
- "Put the new session in:" lists your groups; pick one and the new session lands there
- "New Folder…": name a new group, which is created with the new session in it
- "Working directory: <folder> (Change…)": change where new sessions start (your home directory by default; right-click ＋ → "Choose Folder…" works too)

New sessions start with `claude --session-id <pre-generated id>`, so they show up in the chosen group right away.

## Terminals

iTerm2 and Ghostty (1.3 or later) are supported. By default new tabs open in whichever of the two you used last; if neither has been used yet, in the one that is running, and otherwise in the one that is installed (iTerm2 first). To pin one, click the gear at the top right → "Terminal" and pick the iTerm2 or Ghostty app in the window that opens.

Clicking a session looks it up by tty in both. Ghostty 1.3.x does not expose ttys through AppleScript yet, so:

- it can only jump to the right tab when that is the only Ghostty tab open in the session's folder
- the "Current Tab" marker, syncing a rename to the tab title, and closing the tab when ending a session do not work with Ghostty 1.3.x

Once a Ghostty release exposes ttys, the app uses them automatically and these limits go away.

## Restoring sessions after a restart

The app records open sessions in `open-sessions.json`. Before macOS logs out, restarts or shuts down (including forced updates) it freezes that record; on the next launch it compares, and any session that did not come back is listed in a banner at the top. You can reopen them all, or one by one, with `cd <original dir> && claude --resume <id>` (`--resume` keeps the id, so groups and names carry over). Without a restart, a banner also appears when 3 or more sessions disappear at once (e.g. the terminal crashed).

## Recently closed sessions

The clock icon to the right of ＋ in the header lists sessions that ended recently (up to 20, newest first). Pick one to bring it back in a new tab with `cd <original folder> && claude --resume <id>`; its group and name carry over. A session leaves the list once it is running again (reopened here or resumed by hand), and “Clear List” empties it. The list is kept in `recently-closed.json`; sessions with no messages are not recorded.

## PR and CI status

A session's PR is the last PR link in its conversation that belongs to the same repo (by git origin). Status, reviews and CI (both check runs and commit statuses) come from `gh pr view`. Open PRs refresh every 2 minutes (every minute while CI runs), merged / closed ones every 30 minutes. Click `#number` to open the PR in the browser.

## Open a branch in an editor

A session's "⋯" menu lists the editors installed on your Mac, e.g. "Open <branch> in Cursor" and "Open <branch> in VS Code" (Cursor, VS Code, Windsurf, Zed, PyCharm and Sublime Text are recognised). If the branch is already checked out in a worktree (including the main checkout) the editor opens it directly; otherwise the row asks whether to create `.claude/worktrees/<branch, with / replaced by ->` and only runs `git worktree add` after you confirm.

The branch is the one the session itself created or moved to: made with `git worktree add -b`, worked on inside a worktree, or switched to by its own `git checkout`/`git switch`. Failing that, it is a branch you named in full in one of your messages and the session had checked out (names in Claude's replies do not count). With neither, no branch is shown and there is no "Open in editor" item: whatever happens to be checked out is never used as a stand-in.

## Groups

- The row of tabs under the title is All / Ungrouped / your groups; click a tab to show only that group, tabs wrap when they don't fit
- The number on a tab is its session count; the small orange badge is how many are waiting on you
- ＋ creates a group; or pick "Move to Group → New Group…" in a session's "⋯" menu to create one and file the session at once
- Drag a session onto a group tab to move it there; drag it onto "Ungrouped" to take it out
- Tabs can be reordered by dragging, "All" and "Ungrouped" included; a blue "|" marks the drop point — the left half of a tab inserts before it, the right half after it, and dropping on ＋ moves it to the end
- Right-click a group tab (or use the "⋯" next to the selected one) to rename it, move it left / right, or delete it (its sessions go back to Ungrouped)
- In "All", each session shows the group it belongs to
- Groups, tab order and the selected tab are stored in `groups.json`, keyed by sessionId

## Debugging

```bash
.build/release/ClaudeSessionBar --dump               # print the current state (including groups)
.build/release/ClaudeSessionBar --dump --summarize   # run the Haiku summaries first, then print
.build/release/ClaudeSessionBar --snapshot out.png   # render the popover offscreen to an image (add --dark for dark mode)

# Launch the real menu bar app, open its popover, take screenshots, then quit
build/ClaudeSessionBar.app/Contents/MacOS/ClaudeSessionBar --selftest /tmp/csb-selftest

# Show where "Open in <editor>" would go for each session (read-only)
.build/release/ClaudeSessionBar --worktree-plan

# Print each session's PR status (calls gh)
.build/release/ClaudeSessionBar --dump --prs

# Check the restart-restore logic (point it at an empty temp folder)
mkdir -p /tmp/csb-restore && CSB_DASHBOARD_DIR=/tmp/csb-restore .build/release/ClaudeSessionBar --check-restore

# Check that the AppleScript sent to iTerm2 / Ghostty compiles (compiles only, never runs)
.build/release/ClaudeSessionBar --check-terminals

# Check PR link parsing and CI evaluation
.build/release/ClaudeSessionBar --check-pr

# Check worktree creation (runs in a throwaway test repo, deleted afterwards)
.build/release/ClaudeSessionBar --check-worktree

# Check how a session's branch is worked out; --branch-of prints it for the given transcripts
.build/release/ClaudeSessionBar --check-branch
.build/release/ClaudeSessionBar --branch-of ~/.claude/projects/<project>/<sessionId>.jsonl

# Regenerate the README screenshot with made-up sessions (a real screen capture; the terminal needs
# Screen Recording permission, otherwise the app draws its own windows instead)
CSB_DEMO=1 CSB_LANG=en CSB_DASHBOARD_DIR=/tmp/csb-demo \
  build/ClaudeSessionBar.app/Contents/MacOS/ClaudeSessionBar --screenshot docs/screenshot-en.png

# Check group operations; always point it at a copy, or it edits your real groups.json
cp -R ~/.claude/session-dashboard /tmp/csb-copy && rm -f /tmp/csb-copy/groups.json
CSB_DASHBOARD_DIR=/tmp/csb-copy .build/release/ClaudeSessionBar --check-groups
```

## Version

Current version: **v1.4** ([all releases](https://github.com/kenhaowang/ClaudeSessionBar/releases))

### v1.4 (2026-12-02)

- New “Recently closed sessions”: the clock icon to the right of ＋ in the header lists sessions that ended recently (up to 20); pick one to bring it back in a new tab with `claude --resume`

### v1.3.3 (2026-11-27)

- A session working in a worktree it `cd`'d into now shows that worktree's branch, read from the worktree itself: it no longer shows "-" and loses "Open in editor"

### v1.3.2 (2026-11-18)

- A session that neither created nor switched to a branch, and whose branch you never named in a message, no longer shows whatever happens to be checked out: it shows no branch (and no "Open in editor" item)

### v1.3.1 (2026-11-18)

- Fixed the branch shown for a session (and opened by "Open in editor") often being the main checkout's branch: it now follows the branch the session itself created with `git worktree add -b`, worked on in a worktree, or switched to with its own `git checkout`/`git switch`

### v1.3 (2026-11-16)

- New "Menu Bar Icon" option in the settings menu (gear): "Standard" or "Tinted"
  - Tinted puts the icon and count on a pale capsule that follows the icon's colour (green, yellow, orange, red, pink), with the count in a deep shade of it, so it stays readable on both light and dark menu bars
  - "Standard" is the default and looks the same as before

### v1.2.1 (2026-11-02)

- Minor tweaks

### v1.2 (2026-11-02)

- Ghostty support (1.3 or later): ＋ opens new tabs, sessions are reopened after a restart, and clicking a session jumps to its tab
  - Ghostty 1.3.x does not expose ttys, so tabs are matched by title, then by folder; once a Ghostty release exposes ttys, they are used automatically
  - Not yet available with Ghostty 1.3.x: the "Current Tab" marker, syncing a rename to the tab title, and closing the tab when ending a session
- New tabs open in the terminal you used last (iTerm2 or Ghostty)
- New settings menu (the gear at the top right):
  - Terminal: pick the app new tabs open in
  - Language: 繁體中文 / English (moved here from the globe button)
- A session's "⋯" menu lists every installed editor (Cursor, VS Code, Windsurf, Zed, PyCharm, Sublime Text), not only Cursor

### v1.1.1 (2026-10-27)

- Fix the build with only the Command Line Tools and the macOS 27 SDK
- Fix `build.sh` not finding the binary with newer SwiftPM (the swiftbuild backend, default from Swift 6.4)
- Screenshots in the README

### v1.1 (2026-10-27)

- ＋ is now a menu: open a plain new tab, pick the group the new session goes into, or create a new folder for it on the spot
- The working directory is shown at the bottom of the ＋ menu and can be changed from there

### v1.0.0 (2026-10-22)

First public release.

- The menu bar icon changes with how many sessions are waiting on you
- Lists every open Claude Code session with its state (needs approval, needs reply, running, background, idle, done, …); click one to jump to its iTerm2 tab
- After each turn, Haiku works out what the session is waiting on and suggests a name
- Custom session names and manual states (back to automatic after your next message)
- Groups: create, rename, delete, reorder by dragging, drag sessions into a group
- ＋ opens a new iTerm2 tab running `claude`; the folder is set from its right-click menu
- After a restart or an iTerm2 crash, lists the sessions that didn't come back and reopens them with `claude --resume`
- Shows the PR status, reviews and CI for each session's PR (needs `gh`)
- Opens a session's branch in Cursor, creating a git worktree when needed
- Chinese / English UI, launch at login

## License

[MIT](LICENSE)
