# Workflow: RFE and Initiative Planning

Research, plan, and log RFEs (Request for Enhancement) and initiatives - from investigation to Jira issues.

## Overview

```
 Research --> RFE Document --> Initiative Template --> Jira Epic + Stories
```

This workflow is for larger planning efforts: investigating a problem space, writing up an RFE or initiative proposal, breaking it into tasks, and logging everything in Jira.

## Step 1: Start a Research Session

```bash
claude -n "rfe-feature-name" --permission-mode plan
```

Ask Claude to investigate the problem space:

```
I need to plan an initiative for [feature/improvement description].

Research the following:
- Current state of the codebase related to this area
- Existing Jira issues or past work (search Jira for relevant keywords)
- Any relevant Confluence docs or architecture decisions
- Technical constraints and dependencies
```

Claude will use the **Jira MCP** to search for related issues and the **Confluence MCP** to find existing documentation.

## Step 2: Draft the RFE

Once research is complete, ask Claude to write it up:

```
Based on this research, draft an RFE document covering:
- Problem statement
- Proposed solution
- Technical approach
- Impact and dependencies
- Acceptance criteria
- Risks and open questions

Save it to .claude/local-specs/rfe-feature-name.md
```

## Step 3: Format as Initiative

If this is a larger effort that needs to follow the team's initiative template:

```
Read our initiative template from Confluence at [page URL or space/title].
Reformat the RFE into the initiative template format.
Break down the work into:
- Epic-level objectives
- Individual stories/tasks with clear acceptance criteria
- Dependencies and sequencing
```

## Step 4: Log in Jira

Once the breakdown is approved, ask Claude to create the issues:

```
Create the following in Jira:
1. An Epic for the initiative: "[Epic Title]" in project RHOAIENG
2. Stories under the epic for each task we identified
3. Link any dependencies to existing issues we found during research

Use the acceptance criteria from the spec for each story.
```

Claude will use the **Jira MCP** to:
- Create the epic (`jira_create_issue` with type Epic)
- Create stories linked to the epic (`jira_link_to_epic`)
- Add labels, components, and links to related issues

## Tips

- **Keep the plan session for the full lifecycle**: Research, draft, format, and log all happen in the same session so Claude retains the full context
- **Review before logging**: Always review the Jira issues Claude proposes before asking it to create them - it's easier to edit a plan than to delete issues
- **Save intermediate work**: If the session is long, ask Claude to save progress to `.claude/local-specs/` so you can resume later
- **Use Confluence for the final doc**: Once the initiative is approved, ask Claude to publish the formatted version to Confluence via the MCP
