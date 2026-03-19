# Claude Code Parallel Workflows

A guide for running multiple Claude Code sessions in parallel, using VSCode split terminals, git worktrees, and MCP integrations to streamline development workflows.

## Table of Contents

### Setup

- [Environment Setup](setup/environment.md) - Prerequisites, installation, and configuration
- [VSCode Terminal Layout](setup/vscode-terminals.md) - Multi-pane terminal setup and navigation
- [Notification System](setup/notifications.md) - macOS notification hooks for session awareness

### Workflows

- [Task Implementation](workflows/task-implementation.md) - Jira to spec to code: the full dev cycle
- [PR Review](workflows/pr-review.md) - Reviewing pull requests with full context
- [PR Refinement](workflows/pr-refinement.md) - Iterating on PR feedback and comments
- [RFE and Initiative Planning](workflows/rfe-planning.md) - Research, plan, and log initiatives in Jira

### Reference

- [Quick Reference](reference/cheat-sheet.md) - Commands, shortcuts, and tips
- [Future Enhancements](reference/future-enhancements.md) - Planned improvements to the workflow

## Architecture Overview

```
 VSCode Integrated Terminals (4-pane split via Cmd+Shift+4)
 +----------------------------+----------------------------+
 | Terminal 1: Coding         | Terminal 2: Coding         |
 | claude -n feat-a -w feat-a | claude -n fix-123 -w fix   |
 |                            |                            |
 +----------------------------+----------------------------+
 | Terminal 3: Review / Plan  | Terminal 4: Shell           |
 | claude -n pr-142 --plan    | git, builds, manual tests  |
 |                            |                            |
 +----------------------------+----------------------------+

 Worktrees:    .claude/worktrees/<name>/     (gitignored, isolated branches)
 Specs:        .claude/local-specs/<name>.md (gitignored, shared across worktrees)
 MCP servers:  Jira, Confluence, GitHub      (context from external systems)
```

### Session Types

| Type | Purpose | Mode | Worktree? |
|------|---------|------|-----------|
| **Coding** | Feature dev, bug fixes | Default | Yes |
| **Spec / Planning** | Design docs, RFE research | Plan mode | No |
| **PR Review** | Review PRs, check against Jira | Plan mode | No |
| **PR Refinement** | Iterate on PR feedback | Default | Yes (existing branch) |

### MCP Integrations

| Server | Used For |
|--------|----------|
| **Jira (Atlassian MCP)** | Read stories/bugs/tasks, create issues, log initiatives |
| **Confluence (Atlassian MCP)** | Read/write design docs, initiative templates |
| **GitHub MCP** | Read PR diffs, comments, reviews; create PRs; push code |
