# Workflow: PR Review

Review pull requests with full context from the code, the PR discussion, and the linked Jira issue.

## Overview

```
 PR (GitHub) + Jira Issue --> Review Session (plan) --> Review comments / approval
```

## Start a Review Session

```bash
claude -n "review-pr-150" --permission-mode plan
```

Plan mode is read-only, which is exactly what you want for reviews - Claude can read everything but won't modify files.

## Review with Full Context

Ask Claude to gather context from both GitHub and Jira:

```
Review PR #150 in opendatahub-io/odh-dashboard.
- Read the PR description, diff, and existing comments
- Check the linked Jira issue for requirements and acceptance criteria
- Evaluate the code against our project conventions
```

Claude will use the **GitHub MCP** to read:
- PR description and metadata
- File diffs (changed files)
- Existing review comments and discussions
- CI/CD status

And the **Jira MCP** to read:
- Linked issue description and acceptance criteria
- Related issues or blockers

## What to Ask For

Once Claude has the context, you can ask targeted questions:

```
# High-level review
Does this PR fully address the Jira acceptance criteria?

# Code quality
Are there any patterns that don't match our project conventions?

# Testing
Does the test coverage look adequate for the changes?

# Security
Any potential security concerns in the changes?
```

## Leave Review Comments

If you want Claude to draft review comments:

```
Draft review comments for the issues you found. Format them as GitHub PR review comments
with file path and line references.
```

You can then use these as a basis for your actual review on GitHub, or ask Claude to post them directly via the GitHub MCP (this requires switching out of plan mode or using a separate session).

## Tips

- **Plan mode is safe**: Claude can't modify files, so there's no risk of accidental changes
- **Cross-reference Jira**: Always check that the PR actually addresses the acceptance criteria, not just the surface-level description
- **Check CI status**: Ask Claude to check the PR's CI status via GitHub MCP to understand if tests are passing
