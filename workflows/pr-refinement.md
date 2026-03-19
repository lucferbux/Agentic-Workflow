# Workflow: PR Refinement

Iterate on a PR based on code review feedback - from CodeRabbit, peer reviews, and CI results.

## Overview

```
 PR feedback (comments, reviews) --> Refinement Session (worktree) --> Updated PR
```

After your PR is up and you've received feedback, use this workflow to efficiently address all comments.

## Step 1: Gather Feedback

Start a coding session on the existing PR branch:

```bash
# Create a worktree from the PR branch
git worktree add .claude/worktrees/pr-150-refine origin/feat-my-feature

# Launch Claude in that worktree
cd .claude/worktrees/pr-150-refine
claude -n "refine-pr-150"
```

Ask Claude to read all the feedback:

```
Read all review comments and feedback on PR #150 in opendatahub-io/odh-dashboard.
Include:
- CodeRabbit's automated review comments
- Peer review comments and requested changes
- PR review status (approved, changes requested, etc.)
Summarize what needs to be addressed.
```

Claude uses the **GitHub MCP** to pull:
- `get_pull_request_comments` - inline code comments
- `get_pull_request_reviews` - review summaries and status
- `get_pull_request_status` - CI check results

## Step 2: Address Feedback

Once Claude has the summary, work through the items:

```
Address all the review comments. For each one:
1. Make the code change
2. Note which comment it addresses

Start with the CodeRabbit suggestions, then the peer review comments.
```

## Step 3: Verify and Push

After changes are made:

```
Run the linter and type checker to make sure nothing is broken.
Then commit and push the changes.
```

You can also use the shell pane to run tests manually while Claude works.

## Step 4: Respond to Comments

Optionally, ask Claude to draft responses:

```
For each review comment we addressed, draft a short reply confirming the fix.
```

## Tips

- **Don't start fresh**: Use the existing PR branch in a worktree, not a new branch
- **Batch changes**: Address all feedback in one session rather than one comment at a time
- **Use `gh` CLI in the shell pane**: `gh pr view 150 --comments` is a quick way to see the latest state alongside Claude's session
- **Re-request review**: After pushing fixes, use `gh pr edit 150 --add-reviewer <handle>` or ask Claude to do it via GitHub MCP
