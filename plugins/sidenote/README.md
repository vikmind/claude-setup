# sidenote

Opens content in nvim, in a new tmux pane next to the Claude Code session. By
default the content is Claude's last message, so you can read, copy, or edit a
long answer without scrolling the terminal.

- `/sidenote:sidenote` opens the last message.
- `/sidenote:sidenote <what>` opens something else from the conversation, for
  example `/sidenote:sidenote the migration plan`.

## How it works

Claude writes the content to `/tmp/claude-sidenotes/<name>.md` (or a code
extension when the note is one piece of code), then runs
`tmux split-window -h -l 40% -t "$TMUX_PANE" nvim <file>`. `$TMUX_PANE` is the pane
of the session, so the split appears next to it even when another pane has
focus. The pane closes when you quit nvim. macOS clears `/tmp` at reboot.

## Install

```
/plugin marketplace add vikmind/claude-setup
/plugin install sidenote@claude-setup
```

Claude Code always prefixes plugin commands with the plugin name. For a bare
`/sidenote`, create `~/.claude/skills/sidenote/SKILL.md` with this content:

```
---
description: Shortcut for /sidenote:sidenote - open content, by default the last message, in nvim in a new tmux pane.
---

Invoke the `sidenote:sidenote` skill with the same arguments, and follow it.
```

## Requirements

tmux and nvim on `PATH`. Claude Code must run inside tmux.

## License

MIT. See `LICENSE`.
