# Workflow: Task Implementation

From Jira issue to merged PR - the full development cycle using spec and coding sessions.

## Overview

```
 Jira Issue --> Spec Session (plan) --> Spec File --> Coding Session (worktree) --> PR
```

This workflow uses two sessions:

1. **Spec session** (plan mode) - Read the Jira, explore the codebase, produce a spec
2. **Coding session** (worktree) - Implement the spec in an isolated branch

## Step 1: Start a Spec Session

Open a terminal pane and start a plan-mode session:

```bash
claude -n "spec-JIRA-1234" --permission-mode plan
```

In the session, ask Claude to pull the Jira context and plan the work:

```
Read Jira issue RHOAIENG-1234 and understand the requirements.
Then explore the codebase to find the relevant files and patterns.
Create a detailed implementation spec.
```

Claude will use the **Jira MCP** to fetch the issue details (description, acceptance criteria, linked issues) and then explore the codebase to understand the current state.

## Step 2: Save the Spec

Once the spec is ready, ask Claude to save it:

```
Save this spec to .claude/local-specs/RHOAIENG-1234-feature-name.md
```

**Why `.claude/local-specs/`?**
- **Gitignored**: Specs are personal working documents, not committed
- **Shared across worktrees**: All worktrees can read from the parent repo's `.claude/` directory
- **Persistent**: Survives session restarts

## Step 3: Start a Coding Session

In another terminal pane, launch a coding session with a worktree:

```bash
claude -n "impl-JIRA-1234" -w impl-JIRA-1234
```

Point Claude to the spec:

```
Read .claude/local-specs/RHOAIENG-1234-feature-name.md and implement all the changes described there.
```

Claude will read the spec and implement the changes in the isolated worktree branch.

## Step 4: Create the PR

Once the implementation is complete, ask Claude to create the PR:

```
Commit the changes, push the branch, and create a PR against master.
Link it to Jira issue RHOAIENG-1234.
```

Claude will use the **GitHub MCP** to create the PR with proper description and Jira references.

## Tips

- **Keep the spec session alive** while coding - you can reference it for clarifications
- **Use the shell pane** to run builds and tests manually while Claude works
- **Notifications will fire** when each session needs your attention, so you can work across panes without polling
- For small tasks (quick bug fixes), you can skip the spec session and go straight to a coding worktree
