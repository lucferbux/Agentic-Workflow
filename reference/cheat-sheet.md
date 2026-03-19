# Quick Reference

## Launch Commands

```bash
# Coding session (isolated worktree)
claude -n "SESSION_NAME" -w WORKTREE_NAME

# Plan/review session (read-only)
claude -n "SESSION_NAME" --permission-mode plan

# Resume session by name
claude --resume SESSION_NAME

# Resume most recent session
claude --continue

# Interactive session picker (arrows to navigate, P to preview, / to search)
claude --resume
```

## VSCode Terminal Shortcuts

```
Cmd+`                    Toggle terminal panel
Cmd+Shift+4              Create 4-pane layout (custom keybinding)
Cmd+\                    Split current terminal
Alt+Cmd+Left/Right       Focus prev/next terminal pane
Right-click tab > Rename Name your terminals
```

## In-Session Commands

```
/clear          Clear context (keeps session)
/compact        Compress context to free space
/memory         View loaded CLAUDE.md files
/rename NAME    Rename current session
/status         View current status
```

## Git Worktree Commands

```bash
# List all worktrees
git worktree list

# Remove a specific worktree
git worktree remove .claude/worktrees/<name>

# Prune stale references
git worktree prune
```

## Key Paths

| Path | Purpose |
|------|---------|
| `.claude/worktrees/` | Git worktrees for isolated coding sessions (gitignored) |
| `.claude/local-specs/` | Spec files shared across worktrees (gitignored) |
| `~/.claude/settings.json` | Global Claude Code settings (hooks, model, status line) |
| `.claude/settings.json` | Project-level Claude Code settings (permissions) |

## Tips

- **Max parallel sessions**: 3-4 is practical (each session uses network, not local compute when using Vertex AI)
- **Context management**: Use `/compact` aggressively in long sessions
- **Worktree naming**: Use descriptive names matching your task (e.g., `fix-model-registry-pagination`)
- **Session naming**: Match worktree names for easy correlation
- **One session per worktree**: Never run two Claude sessions editing the same worktree
