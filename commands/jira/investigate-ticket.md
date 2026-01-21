# Investigate Jira Ticket

Use the `jira-issue-investigator` agent to investigate the following Jira ticket:

**Jira Ticket:** $ARGUMENTS

## Instructions

1. **Retrieve ticket details** from Jira using the provided ticket ID or URL
2. **Analyze the codebase** to understand the root cause of the issue
3. **Propose a solution** with a clear explanation of the fix
4. **Export investigation report** to `.personal/investigations/<TICKET-NUMBER>-<short-description>.md` with:
   - Ticket summary and context
   - Root cause analysis
   - Proposed solution
   - Relevant code references
5. **Wait for approval** before implementing any changes

## Important Notes

- This agent investigates bugs and issues, understanding root causes before proposing fixes
- The proposed solution requires user approval before implementation
- Provide the ticket as either a full URL (e.g., `https://honeybook.atlassian.net/browse/ECO-1234`) or just the ticket ID (e.g., `ECO-1234`)