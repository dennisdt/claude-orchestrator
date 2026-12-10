# claude-orchestrator

A tmux-based harness for running multiple persistent Claude Code sessions from one "orchestrator" Claude. You talk to the orchestrator in natural language; it spawns, lists, and kills Claude Code windows in a shared tmux session.

## What's in here

- `CLAUDE.md` — the orchestrator's system prompt. Loaded automatically when you run `claude` from this directory.
- `bin/claude-revive` — a bash respawn loop around `claude --dangerously-skip-permissions --remote-control`. On any exit it restarts with `--continue` so history is preserved. If the cwd already has prior Claude history on disk, it resumes from the very first launch (not just on respawn). Ctrl+C during the 5-second grace window stops the loop.
- `bin/claude-rc-watchdog` — external watchdog for relay drops. Polls every pane in a tmux session (default `work`), looks at the bottom slice of the pane for claude's status footer (the unique `Model: <provider> <ver> ... | Ctx: <value>` line, NBSP-tolerant) and the `Remote Control active` indicator. The footer wraps across multiple lines in narrow/unattached (e.g. 80-col) panes, so the RC indicator is matched anywhere in that bottom slice rather than on the Model line itself — checking only the Model line treated every healthy narrow pane as RC-missing and SIGTERMed it on a ~2-min loop. When the indicator is missing for `THRESHOLD` consecutive checks it SIGTERMs claude on that pane's tty — `claude-revive` then respawns with `--continue`, re-registering with the relay. After a SIGTERM the pane gets a per-pane cooldown (`CLAUDE_RC_WATCHDOG_COOLDOWN`, default 120s) during which miss-counting is suppressed, so the watchdog doesn't re-kill the session mid-boot before its relay websocket has re-registered (this also avoids the rapid registration churn that makes the relay reject with "Session creation failed"). Also auto-dismisses the "Resume from summary" modal that `--continue` shows on large-context resumes (sends synthetic `Enter` via tmux when both modal option lines appear at the pane bottom and no footer is rendered) so panes don't blackhole on the modal after a SIGTERM. Tunable via `CLAUDE_RC_WATCHDOG_{SESSION,INTERVAL,THRESHOLD,GRACE,COOLDOWN}` env vars; supports `--dry-run` and `--once` for testing. Designed to run as a LaunchAgent (`com.claude-rc-watchdog`) so it survives logout and tmux server restarts.
- `bin/codex-revive` — Codex counterpart of `claude-revive`. Runs `codex --remote unix:// --dangerously-bypass-approvals-and-sandbox resume --last` in a respawn loop. Codex remote access is machine-wide: the wrapper ensures the `codex remote-control` app-server daemon is up (pair the Mac once with `codex remote-control pair`, then ChatGPT app → Codex → Remote → Enter code manually), and the TUI attaches to it so its threads show in the ChatGPT app. `resume --last` is cwd-scoped — it continues this directory's newest thread or starts fresh. Tracked in state with kind `codex`; window names end in `-codex`.
- `bin/claude-send` — sends text or a slash command to a named orchestrator window. For cron/CI/external-tool triggers, e.g. `claude-send example-api /compact`. Inside the orchestrator you'd just ask it in English — this helper exists for non-Claude callers.
- `bin/claude-state` — TSV-based session tracker at `~/.claude-orchestrator/sessions.txt`. The orchestrator calls `claude-state add` after spawning, `claude-state remove` after killing, and `claude-state missing` on startup to detect sessions that should be restored after a reboot.
- `scripts/start-work.sh` — creates (or attaches to) a tmux session named `work`, with an orchestrator Claude running in this directory under `claude-revive`. Accepts `--no-attach` for headless use (the LaunchAgent calls it this way).
- `scripts/install.sh` — one-shot macOS setup for the tmux-Keychain bridge.
- `scripts/install-launchd.sh` — installs (or removes with `--uninstall`) the LaunchAgent that brings the orchestrator up at every login.
- `launchd/com.claude-orchestrator.plist.template` — orchestrator plist (rendered with your repo's absolute path).
- `launchd/com.claude-rc-watchdog.plist.template` — relay-drop watchdog plist; same render flow.
- `.claude/settings.json` — project-scoped Claude Code permission allowlist for the tmux commands the orchestrator needs.
- `tmux.conf.example` — the one-line `~/.tmux.conf` snippet the installer adds.

## Prerequisites

- macOS (the Keychain fix is macOS-specific; the rest works anywhere)
- [Homebrew](https://brew.sh)
- [tmux](https://github.com/tmux/tmux) (`brew install tmux`)
- [Claude Code](https://docs.claude.com/en/docs/claude-code) logged in (`claude` on PATH)

## Install

Clone the repo anywhere — the scripts resolve the repo root from their own location, and `scripts/start-work.sh` exports `CLAUDE_ORCHESTRATOR_HOME` into the tmux server environment so child windows can find `bin/claude-revive` regardless of where you put the repo.

```bash
git clone https://github.com/dennisdt/claude-orchestrator.git
cd claude-orchestrator
scripts/install.sh
```

The installer will:

1. `brew install reattach-to-user-namespace`
2. Append `set-option -g default-command "reattach-to-user-namespace -l ${SHELL}"` to `~/.tmux.conf` (skipped if already present).
3. Warn you to run `tmux kill-server` if a tmux server is already running — the config only reloads on a fresh server.

After the kill-server, any tmux-hosted `claude` can reach the login Keychain normally. This is the fix for [the `/login` credential prompt loop inside tmux](https://www.junyi.dev/en/posts/tmux-keychain/); the short version is that the long-lived tmux daemon inherits a stale macOS security session, so child processes can't see your Keychain.

## Usage

Start the orchestrator from inside the repo (or via its absolute path):

```bash
./scripts/start-work.sh
```

This creates a tmux session named `work` with a single window — `orchestrator` — running Claude in this directory under `claude-revive`. Claude loads `CLAUDE.md` from the cwd, so it boots straight into orchestrator mode.

Then just talk to it:

> "Start a session for my example-api repo"
> "Kill the example-ui window"
> "List the running sessions"

Under the hood, the orchestrator runs standard tmux commands:

```bash
# Spawn
tmux new-window -t work -c <directory> -n <short-name>
tmux send-keys -t work:<short-name> '$CLAUDE_ORCHESTRATOR_HOME/bin/claude-revive' Enter
$CLAUDE_ORCHESTRATOR_HOME/bin/claude-state add <short-name> <directory>

# List
tmux list-windows -t work

# Kill
tmux kill-window -t work:<short-name>
$CLAUDE_ORCHESTRATOR_HOME/bin/claude-state remove <short-name>
```

Each spawned window runs Claude under `claude-revive`, so if Claude crashes the wrapper respawns with `--continue`. Relay drops (where Claude stays alive but the websocket to the cloud relay dies, taking the mobile app and any external triggers offline) are handled by the separate `claude-rc-watchdog`, which polls panes for the `Remote Control active` footer and SIGTERMs Claude when it goes missing — letting `claude-revive`'s respawn loop re-register the websocket.

## Auto-start at login (optional)

If you want the orchestrator + any sessions it manages to come up automatically every time you log in, install the LaunchAgents:

```bash
scripts/install-launchd.sh
```

This installs two agents:

- `com.claude-orchestrator` — runs `scripts/start-work.sh --no-attach` at login, bringing the tmux session up in the background. Open your terminal and run `start-work.sh` (or `tmux attach -t work`) to connect. Logs to `/tmp/com.claude-orchestrator.log`.
- `com.claude-rc-watchdog` — runs `bin/claude-rc-watchdog` continuously (KeepAlive) so relay drops are detected and Claude is force-restarted into a fresh `--remote-control` registration. The plist wraps the daemon in `caffeinate -i`, which holds a `PreventUserIdleSystemSleep` assertion for the daemon's lifetime — without it, when all panes go quiet the Mac enters Idle Sleep, the relay websockets time out, and the watchdog only runs in recovery mode (the lid-close and scheduled-sleep paths are unaffected). Logs to `/tmp/claude-rc-watchdog.log`.

Both plists are rendered from `launchd/<label>.plist.template` with your repo's absolute path and dropped at `~/Library/LaunchAgents/`. Pass `--orchestrator-only` to skip the watchdog. Uninstall both with:

```bash
scripts/install-launchd.sh --uninstall
```

## Restoring sessions after a reboot

Claude Code writes every conversation to `~/.claude/projects/<encoded-cwd>/*.jsonl` on every turn, so per-project histories survive any reboot, crash, or `tmux kill-server`. What doesn't survive is the tmux windows themselves — they need to be respawned.

`claude-orchestrator` tracks spawned windows in `~/.claude-orchestrator/sessions.txt` (TSV: `<name>\t<path>\t<kind>[\t<flags>]`; recorded extra flags such as `--chrome` are reapplied on restore). After a reboot (or any tmux server restart), `scripts/start-work.sh` — invoked either by the LaunchAgent or manually — brings the orchestrator window back AND auto-respawns every tracked project session whose directory still exists. Each comes back under `claude-revive`, which resumes with `--continue` and its full prior history. Stale entries (project dir removed) are skipped with a WARN in `/tmp/claude-orchestrator.log`; on its first response, the orchestrator checks `claude-state missing` as a fallback and surfaces any still-missing sessions so you can confirm respawn or drop them from state.

## Layout

```
claude-orchestrator/
├── CLAUDE.md                 # orchestrator system prompt
├── README.md
├── tmux.conf.example         # the one-line Keychain bridge
├── .claude/
│   └── settings.json         # project-scoped tmux permission allowlist
├── bin/
│   ├── claude-revive         # respawn loop
│   ├── claude-rc-watchdog    # external relay-drop watchdog
│   ├── claude-send           # external trigger helper
│   └── claude-state          # session state tracker (for restore-on-reboot)
├── launchd/
│   ├── com.claude-orchestrator.plist.template
│   └── com.claude-rc-watchdog.plist.template
└── scripts/
    ├── install.sh            # brew + tmux.conf setup
    ├── install-launchd.sh    # login auto-start (optional)
    └── start-work.sh         # create/attach the "work" tmux session
```
