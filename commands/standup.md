# Morning Standup Prep

Generate a comprehensive standup report for David Lasry with all relevant Jira tickets from ECO and HON projects, personal tasks, and GitHub activity.

**IMPORTANT: The "Notes for Standup" section MUST appear at the very top of the report (right after the title) for quick reference during standup meetings.**

## Instructions

Use the Python script for Jira data, GitHub CLI for PR/activity data, read personal tasks, and generate a markdown report.

### Step 1: Fetch All Jira Data (Single Script Call)

Run the Python script that fetches all Jira data in parallel:

```bash
python3 /Users/davidlasry/dev/honeybook/honeybook-react/.personal/scripts/jira_standup.py
```

This script returns a JSON object with:
- `current_work`: Tickets in progress, open, to do, in review
- `yesterday_activity`: Tickets updated in the last day
- `recently_completed`: Tickets completed in the last 2 days

Each issue includes: key, url, summary, status, priority, created, updated, resolved, assignee, reporter, labels.

**If the script fails with a credentials error**, inform the user they need to set env vars in `~/.zshrc`:
```bash
export JIRA_EMAIL="your.email@honeybook.com"
export JIRA_API_TOKEN="your-token"  # https://id.atlassian.com/manage-profile/security/api-tokens
```

### Step 2: Fetch All GitHub Activity (Single Script Call)

Run the shell script that fetches all GitHub data:

```bash
/Users/davidlasry/dev/honeybook/honeybook-react/.personal/scripts/github_standup.sh
```

This script returns a JSON object with:
- `commits`: Array of commit messages from the last day
- `prs_created`: PRs created in the last 24 hours
- `prs_reviewed`: PRs reviewed in the last 24 hours
- `prs_merged`: PRs merged since last working day (Thursday if Monday, otherwise yesterday)
- `prs_open`: All open PRs with review status

For open PRs, categorize them as:
- **Pending Review**: `reviewDecision` is null or "REVIEW_REQUIRED"
- **Changes Requested**: Has reviews requesting changes
- **Approved**: Ready to merge
- **Draft**: `isDraft: true`

### Step 3: Read Personal Tasks

Read the personal tasks file at `.personal/tasks.md`:
- Extract tasks from "In Progress" section
- Extract tasks from "Backlog" section
- Note any tasks "On Hold"
- Include the task title, category, and any notes

### Step 4: Generate Markdown Report

Create a well-formatted markdown file at `.personal/standups/standup-[YYYY-MM-DD].md`.

**CRITICAL: The report MUST follow this EXACT section order. "Notes for Standup" MUST be the FIRST section after the title. Do NOT put it at the bottom.**

```markdown
# Standup Report - [Date]

## Notes for Standup (THIS MUST BE FIRST!)

**Yesterday:**
- [Key accomplishments from yesterday - tickets worked on, PRs merged/created]

**Today:**
- [Key items to work on today]

**Blockers:** None

---

## 🔴 PRs Pending Review (Action Needed)
PRs waiting for teammate reviews - consider pinging reviewers in standup!

| PR | Title | Waiting Since | Requested Reviewers |
|----|-------|---------------|---------------------|
| [#123](url) | Fix dropdown styling | 2 days | @teammate1, @teammate2 |

## Currently Working On (In Progress)
| Ticket | Summary | Status | Priority | Last Updated |
|--------|---------|--------|----------|--------------|
| [TICKET-123](url) | Summary text | In Progress | High | 2024-12-16 |

## Open / To Do
| Ticket | Summary | Status | Priority | Created |
|--------|---------|--------|----------|---------|

## GitHub Activity (Last 24 Hours)

### Commits
| Repository | Commits | Description |
|------------|---------|-------------|
| honeybook-react | 3 | Fix dropdown, update tests, etc. |

### PRs Created
| PR | Title | Status |
|----|-------|--------|
| [#456](url) | Add new feature | Open |

### PRs Reviewed
| PR | Repository | Title |
|----|------------|-------|
| [#789](url) | honeybook-react | Teammate's PR title |

### PR Status Summary
| Status | Count | PRs |
|--------|-------|-----|
| ✅ Approved | 1 | #111 |
| 🔄 Changes Requested | 0 | - |
| 📝 Draft | 1 | #222 |

### Recently Merged PRs (Yesterday)
PRs merged since the last working day (yesterday, or since Thursday if today is Monday)

| PR | Title | Merged |
|----|-------|--------|
| [#789](url) | Fix critical bug | 2024-12-16 |

*If no PRs were merged, show "No PRs merged yesterday"*

## Personal Tasks (Non-Sprint)

### In Progress
| Task | Category | Notes |
|------|----------|-------|
| Task title | `category` | Additional context |

### Backlog
| Task | Category | Notes |
|------|----------|-------|

### On Hold
| Task | Category | Notes |
|------|----------|-------|

## Yesterday's Jira Activity
| Ticket | Summary | What Changed | Updated |
|--------|---------|--------------|---------|

## Recently Completed (Last 2 Days)
| Ticket | Summary | Resolved |
|--------|---------|----------|
```

### Step 5: Display Summary

After creating the file, display:
1. A brief summary of the report
2. The file path where it was saved
3. Key points for the standup meeting

## Important Notes

### Jira
- The Python script reads `JIRA_EMAIL` and `JIRA_API_TOKEN` from shell environment
- If credentials are missing, guide user to set them in `~/.zshrc`
- Make ticket IDs clickable links to Jira (URLs are provided in the script output)
- Highlight any high-priority items
- If a ticket has been in progress for more than 3 days, flag it

### GitHub
- Calculate "Waiting Since" as days since PR was created or last review was requested
- Flag PRs pending review for more than 1 day - these should be mentioned in standup
- Use GitHub PR URLs in the format: `https://github.com/nicetohave/honeybook-react/pull/[NUMBER]`
- Include requested reviewers' GitHub usernames to make it easy to ping them
- If there are no commits/PRs/reviews in the last 24 hours, note "No GitHub activity yesterday"

### General
- Create the standups directory if it doesn't exist: `.personal/standups/`
- Use today's date in ISO format (YYYY-MM-DD) for the filename
- The "Notes for Standup" section should appear at the very top for quick reference during standup