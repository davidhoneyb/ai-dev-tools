# Create Jira Tickets from Tech Design

Use the `jira:jira-bulk-from-notion` agent to create Jira tickets from the following Notion tech design:

**Tech Design URL:** $ARGUMENTS

## Instructions

1. **Fetch the tech design** from Notion using the provided URL
2. **Create a parent Story** in Jira (ECO project) with the tech design title
3. **Create child Task tickets** for each task in the Tasks Breakdown table
4. **Update the Notion task table** - After creating the Jira tickets, update the "JIRA Ticket" column in the Tasks Breakdown database for each task with its corresponding Jira ticket URL (e.g., `https://honeybook.atlassian.net/browse/ECO-XXXX`)

## Important Notes

- All tickets should be created in the **ECO** project
- The parent Story should link to the Notion tech design in its description
- Each child task should be created as a Sub-task under the parent Story
- **Do not skip the Notion update step** - The JIRA Ticket column must be populated for traceability between Notion tasks and Jira tickets