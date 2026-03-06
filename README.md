# claude-nudge

Auto-resume Claude Code agents when they hit usage limits in tmux.

Running a swarm of Claude Code agents in tmux panes? `claude-nudge` watches them, detects when they get rate-limited, sleeps until the reset window, and sends `continue` to wake them back up. Hands-free.

## How it works

```
$ claude-nudge my_swarm

[14:32:01] claude-nudge watching session my_swarm
[14:32:01] Mode: poll every 600s  (Ctrl-C to stop)

[14:32:01] ▸ Scanning 6 panes in session my_swarm...
[14:32:01] ▸ Pane %0: ok
[14:32:01] ▸ Pane %1: ok
[14:32:01] ▸ Pane %2: usage limit hit
[14:32:01] ▸ Pane %3: usage limit hit
[14:32:01] ▸ Pane %4: ok
[14:32:01] ▸ Pane %5: usage limit hit
[14:32:01] ▸ 3/6 panes blocked.
[14:32:01] ▸ Sleeping 3720s (wake at ~15:34:01)...
[15:34:01] ▸ Sleep complete.
[15:34:01] ▸ Nudging pane %2...
[15:34:01] ▸ Nudging pane %3...
[15:34:01] ▸ Nudging pane %5...
[15:34:02] ✓ Nudged 3 panes back to life.
```

It parses the reset time directly from Claude's output (handles `1pm`, `1:30pm`, `Mar 6 at 1pm`, etc.), sleeps until then plus a 2-minute buffer, and injects keystrokes into the blocked panes.

## Install

### Homebrew (macOS)

```bash
# Coming soon
```

### Manual

```bash
curl -fsSL https://raw.githubusercontent.com/li0nel/claude-nudge/main/claude-nudge -o /usr/local/bin/claude-nudge
chmod +x /usr/local/bin/claude-nudge
```

### From source

```bash
git clone https://github.com/li0nel/claude-nudge.git
cd claude-nudge
cp claude-nudge /usr/local/bin/
```

## Usage

```
claude-nudge [OPTIONS] [SESSION]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `SESSION` | tmux session name. If omitted, an interactive picker is shown. |

### Options

| Flag | Description |
|------|-------------|
| `-i, --interval SEC` | Polling interval in seconds (default: `600`) |
| `-1, --once` | Run a single check then exit |
| `-h, --help` | Show help |
| `-v, --version` | Show version |

### Examples

```bash
# Interactive session picker, poll every 10 minutes
claude-nudge

# Watch a specific session
claude-nudge my_swarm

# Poll every 5 minutes
claude-nudge -i 300 my_swarm

# Single check, no loop
claude-nudge --once my_swarm
```

## Requirements

- **bash** 4+
- **tmux** (the agents must be running in tmux panes)
- **gum** (optional, for a prettier interactive session picker &mdash; `brew install gum`)

## How the agent swarm works

The typical setup: you have N Claude Code agents running in tmux panes, each working on a piece of a larger task. When Anthropic's rate limiter kicks in, each agent prints something like:

> You've run out of extra usage until 1pm (US/Pacific)

`claude-nudge` detects this message, calculates when the limit resets, waits, then sends the `continue` command to resume each blocked agent automatically.

## License

MIT
