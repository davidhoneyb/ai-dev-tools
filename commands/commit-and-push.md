# Commit and Push Changes

Commit and push the current staged/unstaged changes to the remote repository.

## Instructions

1. Run `git status` to see all changes
2. Run `git diff` to review the changes
3. Run `git log -3 --oneline` to see recent commit style
4. Stage all relevant changes with `git add`
5. Create a commit with a descriptive message following the repository's commit style
6. Push to remote with `git push --no-verify`
7. After pushing, provide a clickable link:
   - First check if a PR exists for this branch using `gh pr view --json url -q .url 2>/dev/null`
   - If a PR exists, display the PR URL. If no PR exists, create one with a clear and concise title and description, then display the PR URL

## Jira Ticket in PR

If the branch name contains a Jira ticket reference (e.g., ECO-1234, HON-5678, HBOOK-9999):

- **PR Title**: Include the ticket in square brackets at the beginning of the title
  - Example: `chore: cleanup feature gate code [ECO-1234] `
- **PR Description**: Add the ticket in square brackets at the end of the description body
  - Example: `[ECO-1234]`

## Jira Status Update

After successfully pushing, check if the branch name or commit message contains a Jira ticket reference (e.g., ECO-1234 or HON-5678):

- **ECO project tickets**: Automatically transition the ticket to "Code Review" status
  - Use `mcp__plugin_atlassian_atlassian__getTransitionsForJiraIssue` to get available transitions
  - Use `mcp__plugin_atlassian_atlassian__transitionJiraIssue` to perform the transition
- **HON project tickets**: Do not update status (no Code Review status exists in this workflow) 

## Commit Message Format

Follow conventional commits format:
- `feat:` for new features
- `fix:` for bug fixes
- `test:` for adding or updating tests
- `refactor:` for code refactoring
- `chore:` for maintenance tasks
- `docs:` for documentation changes

Do not add a footer