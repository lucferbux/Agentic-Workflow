# VSCode Terminal Layout

## 4-Pane Split Terminal

Add this custom keybinding to your VSCode `keybindings.json` (`Cmd+Shift+P` > "Preferences: Open Keyboard Shortcuts (JSON)"):

```json
{
  "key": "cmd+shift+4",
  "command": "runCommands",
  "args": {
    "commands": [
      "workbench.action.terminal.new",
      "workbench.action.terminal.split",
      "workbench.action.terminal.new",
      "workbench.action.terminal.split"
    ]
  }
}
```

This creates 4 terminal panes in a 2x2 grid with a single shortcut (`Cmd+Shift+4`).

## Navigating Between Terminals

| Shortcut | Action |
|----------|--------|
| `` Cmd+` `` | Toggle terminal panel |
| `Alt+Cmd+Left/Right` | Focus previous/next terminal pane |
| `Cmd+Shift+[` / `Cmd+Shift+]` | Switch terminal tabs |
| Click on terminal tab | Direct selection |

## Terminal Naming

Right-click a terminal tab and select **Rename** to give each pane a descriptive name that matches your session (e.g., `feat-mcp`, `fix-bug`, `pr-review`, `shell`).

## Typical Layout

```
 +----------------------------+----------------------------+
 | Terminal 1: "feat-xyz"     | Terminal 2: "fix-123"      |
 | Coding session (worktree)  | Coding session (worktree)  |
 +----------------------------+----------------------------+
 | Terminal 3: "review"       | Terminal 4: "shell"        |
 | Plan/review session        | Git, builds, manual tests  |
 +----------------------------+----------------------------+
```

The fourth terminal is intentionally kept as a plain shell for running builds, git operations, and manual testing without interrupting any Claude session.
