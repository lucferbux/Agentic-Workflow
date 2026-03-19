# Environment Setup

## Prerequisites

```bash
# Claude Code CLI
claude --version

# jq (used by status line script)
brew install jq

# terminal-notifier (macOS notifications with VSCode icon)
brew install terminal-notifier
```

## MCP Server Setup

Configure the following MCP servers in your `.mcp.json` (project root, gitignored):

- **Atlassian MCP** (`mcp-atlassian`) - Jira + Confluence access
- **GitHub MCP** (`github`) - PR and issue management

Refer to each MCP server's documentation for authentication setup.

## Git Worktree Strategy

Git worktrees let you have multiple branches checked out simultaneously in separate directories. Claude Code has built-in worktree support via the `--worktree` / `-w` flag.

```
odh-dashboard/                          # Main repo (your current branch)
+-- .claude/worktrees/
    +-- feat-mcp-tools/                 # Worktree 1: isolated branch
    +-- fix-model-registry/             # Worktree 2: isolated branch
    +-- refactor-auth/                  # Worktree 3: isolated branch
```

### Initial Setup

Ensure `.claude/worktrees/` and `.claude/local-specs/` are in your `.gitignore`:

```bash
# These should already be in .gitignore for this repo
echo ".claude/worktrees/" >> .gitignore
echo ".claude/local-specs/" >> .gitignore
```

### Creating Worktrees

**Claude-managed (recommended):**
```bash
# Claude creates the worktree, branches from default remote branch
claude -n "feat-mcp" -w feat-mcp
```

**Manual (for existing branches):**
```bash
git worktree add .claude/worktrees/pr-review-142 origin/pr-branch-142
cd .claude/worktrees/pr-review-142 && claude -n "pr-142-review"
```

### Cleanup

```bash
# List all worktrees
git worktree list

# Remove a specific worktree
git worktree remove .claude/worktrees/feat-mcp

# Prune stale references
git worktree prune
```

### Rules

1. **Coding sessions**: Always use `--worktree` to isolate file changes
2. **PR reviews**: Plan mode on the main repo, or check out the PR branch in a worktree
3. **Planning/specs**: No worktree needed - plan mode is read-only
4. **One session per worktree**: Never run two Claude sessions editing the same worktree

## Claude Code Configuration

### Global Settings (`~/.claude/settings.json`)

This configures hooks, notifications, and permissions for all sessions. The key sections are:

- **Model**: Set your default model (e.g., `claude-opus-4-6@default`)
- **Status line**: Shows model, context usage, branch, and cost
- **Notification hooks**: Fires macOS notifications when sessions need attention
- **Plugins**: Optional plugins like `code-simplifier`

Example configuration:

```json
{
  "model": "claude-opus-4-6@default",
  "enabledPlugins": {
    "code-simplifier@claude-plugins-official": true
  },
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 2
  },
  "hooks": {
    "Notification": [
      {
        "matcher": "idle_prompt",
        "hooks": [{
          "type": "command",
          "command": "terminal-notifier -title 'Claude Code' -subtitle \"Session: ${CLAUDE_SESSION_NAME:-unknown}\" -message 'Ready for next prompt' -sender com.microsoft.VSCode -group \"claude-${CLAUDE_SESSION_ID:-default}\""
        }]
      },
      {
        "matcher": "permission_prompt",
        "hooks": [{
          "type": "command",
          "command": "terminal-notifier -title 'Claude Code' -subtitle \"Session: ${CLAUDE_SESSION_NAME:-unknown}\" -message 'Needs your approval' -sound default -sender com.microsoft.VSCode -group \"claude-${CLAUDE_SESSION_ID:-default}\""
        }]
      },
      {
        "matcher": "elicitation_dialog",
        "hooks": [{
          "type": "command",
          "command": "terminal-notifier -title 'Claude Code' -subtitle \"Session: ${CLAUDE_SESSION_NAME:-unknown}\" -message 'Has a question for you' -sound default -sender com.microsoft.VSCode -group \"claude-${CLAUDE_SESSION_ID:-default}\""
        }]
      }
    ]
  }
}
```

### Status Line Script (`~/.claude/statusline.sh`)

Shows model, context usage, branch/worktree, and cost at the bottom of each session.

```bash
#!/bin/bash
input=$(cat)

MODEL=$(echo "$input" | jq -r '.model.display_name // "unknown"')
CTX_PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
COST=$(echo "$input" | jq -r '.cost.total_cost_usd // 0' | xargs printf '%.2f')
WORKTREE=$(echo "$input" | jq -r '.worktree.name // empty')
BRANCH=$(echo "$input" | jq -r '.git.branch // empty')

# Context color: green < 50%, yellow < 80%, red >= 80%
if [ "$CTX_PCT" -lt 50 ]; then
  CTX_COLOR="\033[32m"
elif [ "$CTX_PCT" -lt 80 ]; then
  CTX_COLOR="\033[33m"
else
  CTX_COLOR="\033[31m"
fi
RESET="\033[0m"

FILLED=$((CTX_PCT / 5))
EMPTY=$((20 - FILLED))
BAR=$(printf '%0.s=' $(seq 1 $FILLED 2>/dev/null))$(printf '%0.s-' $(seq 1 $EMPTY 2>/dev/null))

LOCATION=""
if [ -n "$WORKTREE" ]; then
  LOCATION=" \033[36m@ ${WORKTREE}\033[0m"
elif [ -n "$BRANCH" ]; then
  LOCATION=" \033[36m@ ${BRANCH}\033[0m"
fi

echo -e "${MODEL}${LOCATION} | ${CTX_COLOR}[${BAR}] ${CTX_PCT}%${RESET} | \$${COST}"
```

Install it:

```bash
cp docs/claude-code-workflows/setup/statusline.sh ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

### Project Settings (`.claude/settings.json`)

Optional project-level permissions. These allow common dev commands without prompting:

```json
{
  "permissions": {
    "allow": [
      "Bash(npx eslint:*)",
      "Bash(npm:*)",
      "Bash(npx tsc:*)",
      "Bash(go build:*)",
      "Bash(go test:*)",
      "Bash(npx jest:*)",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Bash(git status:*)",
      "Bash(git branch:*)",
      "Bash(git worktree:*)"
    ]
  }
}
```
