---
description: Open content in nvim in a new tmux pane next to this session. By default the content is Claude's last message. Use when the user runs /sidenote or asks to open something in a side pane or in nvim.
allowed-tools: Write, Bash(tmux split-window:*)
---

# /sidenote

Write the content to a file and open it in nvim in a new tmux pane.

## Steps

1. If the `TMUX` environment variable is empty, tell the user that `/sidenote` works only inside tmux, and stop.
2. Decide the content.
   - With no arguments: your last message before this command, verbatim. Do not summarize or reformat it.
   - With arguments: they say what to put in the note, for example "the plan" or "the SQL from above". Use that content, verbatim where it already exists in the conversation.
3. Write it with the Write tool to `/tmp/claude-sidenotes/<slug>.<ext>`.
   - `<slug>` is a short kebab-case name for the content. If the file exists, add `-2`, `-3`, and so on.
   - `<ext>` is `md` for prose, or the language extension (`py`, `sql`, `json`, ...) when the whole note is one piece of code, so nvim highlights it.
4. Open it next to this session's pane:
   `tmux split-window -h -l 30% -t "$TMUX_PANE" nvim "<file>"`
   The pane closes when nvim quits.
5. Reply with the file path, in one line.
