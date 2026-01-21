# Feedback Cycle Report Generator

Generate a comprehensive feedback cycle report for a HoneyBook employee by searching GitHub across ALL repositories and Jira for contributions within a specified date range.

**Usage:** `/feedback-cycle-report [date-range] [optional: for Employee Name]`
**Examples:**
- `/feedback-cycle-report June 2025 December 2025` (defaults to David Lasry)
- `/feedback-cycle-report Jul 25 to Dec 25 for Haim Adrian`
- `/feedback-cycle-report Jan 2025 Jun 2025 for John Smith`

## Arguments

- `$ARGUMENTS` - Date range and optional employee name
  - Date formats accepted: "June 2025 December 2025", "Jun 25 to Dec 25", "January 2025 - June 2025"
  - Employee: If "for [Name]" is included, generate report for that person. Otherwise, default to David Lasry.

---

## CRITICAL: Multi-Repository Search

**HoneyBook employees are full-stack developers.** You MUST search across ALL these repositories:

| Repository | Language | Description |
|------------|----------|-------------|
| `HoneyBook/honeybook-react` | TypeScript/React | Main frontend application |
| `HoneyBook/ai-workflows` | Python | AI/ML workflows, LLM integrations |
| `HoneyBook/web_consumer` | Ruby | Web consumer service |
| `HoneyBook/honeybook-lambdas` | Various | Lambda functions |
| `HoneyBook/finance` | Various | Finance services |
| `HoneyBook/hbui` | TypeScript | Shared UI component library |
| `HoneyBook/DataHub` | Python | Data pipeline and analytics |
| `HoneyBook/go-payments-service` | Go | Payment processing |
| `HoneyBook/honeybook-mobile` | React Native | Mobile application |

---

## Step 1: Parse Arguments

Parse from: `$ARGUMENTS`

1. **Extract Date Range:**
   - Identify start month/year and end month/year
   - Handle various formats: "Jun 25", "June 2025", "Jun 2025"
   - If no dates provided, default to last 6 months

2. **Extract Employee Name:**
   - Look for "for [Name]" pattern (case insensitive)
   - If found, use that employee name
   - If not found, default to "David Lasry"

3. **Calculate Months:**
   - Generate list of all months in range (e.g., July 2025, August 2025, ...)

---

## Step 2: Get User Information

### Find GitHub Username
Search git log for the employee:
```bash
git log --all --format='%an|%ae' | grep -i "[Employee Name]" | head -5
```

Extract the GitHub username from the email (before @honeybook.com).

### Find Jira Account ID (if Atlassian MCP available)
Use `mcp__plugin_atlassian_atlassian__lookupJiraAccountId` with the employee name.

If MCP tools unavailable, skip Jira data and note it in the report.

---

## Step 3: Spawn Background Agents for GitHub Data

**CRITICAL: Use `run_in_background: true` for ALL agents to run them in parallel.**

### 3A: Monthly Agents for Primary Repo (honeybook-react)

For EACH month, spawn a background Task agent with `subagent_type: "general-purpose"`:

```
Prompt for [MONTH YEAR]:
---
Search for [EMPLOYEE NAME]'s contributions during [MONTH YEAR] in HoneyBook/honeybook-react.

GitHub Username: [USERNAME]

## Pull Requests Created
gh pr list --repo HoneyBook/honeybook-react --author [USERNAME] --search "created:[START_DATE]..[END_DATE]" --state all --limit 100 --json number,title,state,createdAt,mergedAt,url,additions,deletions

## PR Reviews Given
gh api "repos/HoneyBook/honeybook-react/pulls?state=all&per_page=100" --jq '.[] | select(.created_at >= "[START_DATE]" and .created_at < "[END_DATE]") | .number' | while read pr; do
  gh api "repos/HoneyBook/honeybook-react/pulls/$pr/reviews" --jq '.[] | select(.user.login == "[USERNAME]") | {pr: '$pr', state: .state}'
done

## Output Format
Return structured data:
- PRs Created: [count]
- PRs Merged: [count]
- Reviews Given: [count]
- Lines Added: [total]
- Lines Deleted: [total]
- PR List: [table with PR#, title, status, dates, lines]
---
```

### 3B: Repository-Specific Agents

Spawn SEPARATE background agents to search each additional repository:

```
Prompt for [REPO_NAME]:
---
Search for [EMPLOYEE NAME]'s contributions in [REPO_NAME] from [START_DATE] to [END_DATE].

GitHub Username: [USERNAME]

## Pull Requests
gh pr list --repo HoneyBook/[REPO_NAME] --author [USERNAME] --search "created:[START_DATE]..[END_DATE]" --state all --limit 100 --json number,title,state,createdAt,mergedAt,url,additions,deletions

## PR Reviews
gh api "repos/HoneyBook/[REPO_NAME]/pulls?state=all&per_page=100" --jq '.[] | select(.created_at >= "[START_DATE]" and .created_at < "[END_DATE]") | .number' | xargs -I {} gh api "repos/HoneyBook/[REPO_NAME]/pulls/{}/reviews" --jq '.[] | select(.user.login == "[USERNAME]")'

## Return
- Total PRs: X
- Merged: X
- Reviews: X
- Lines +/-: X
- List of PRs with details
---
```

---

## Step 4: Collect Results

Use `TaskOutput` with `block: true` to collect all agent results.

Aggregate:
1. **Per-repository totals** (PRs, reviews, lines)
2. **Monthly breakdown** (for primary repo)
3. **Overall totals** (sum across all repos)

---

## Step 5: Generate Markdown Report

Create file: `.personal/feedback-reports/feedback-report-[START]-to-[END]-[YEAR]-[employee-name].md`

**For employees OTHER than David Lasry**, use their name in the filename (lowercase, hyphenated).

Include:
- Executive Summary with repository breakdown
- Monthly breakdown table
- Per-repository contribution details
- Key achievements (derived from PR titles and patterns)
- Projects & feature areas
- Technical impact summary

---

## Step 6: Create Notion Page

**CRITICAL: Follow this EXACT template structure. Do not deviate.**

### Page Title
`Feedback Cycle Report: [Employee Name] ([Start Month] - [End Month] [Year])`

### Page Content (Notion Markdown)

```markdown
<callout icon="📊" color="blue_bg">
	**Period:** [Start] - [End] | **Employee:** [Name] | **Generated:** [Date]
</callout>

---

# Executive Summary

<columns>
	<column>
		<callout icon="🚀" color="green_bg">
			**PRs & Code**
			- **PRs Created:** X
			- **PRs Merged:** X
			- **Merge Rate:** X%
		</callout>
	</column>
	<column>
		<callout icon="💻" color="purple_bg">
			**Code Impact**
			- **Lines Added:** +X
			- **Lines Deleted:** -X
			- **Net Change:** +X
		</callout>
	</column>
	<column>
		<callout icon="👀" color="orange_bg">
			**Reviews**
			- **PR Reviews:** X
			- **Review Ratio:** X:1
		</callout>
	</column>
</columns>

---

# 📁 Repository Breakdown

<table fit-page-width="true" header-row="true">
<colgroup>
<col color="blue_bg">
<col>
<col>
<col>
<col>
</colgroup>
<tr>
<td>**Repository**</td>
<td>**PRs Created**</td>
<td>**PRs Merged**</td>
<td>**Reviews**</td>
<td>**Lines (+/-)**</td>
</tr>
<tr color="gray_bg">
<td>**honeybook-react**</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>+X/-Y</td>
</tr>
<tr>
<td>**ai-workflows**</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>+X/-Y</td>
</tr>
[Add rows for each repo with contributions, alternating gray_bg]
<tr color="green_bg">
<td>**TOTAL**</td>
<td>**X**</td>
<td>**X**</td>
<td>**X**</td>
<td>**+X/-Y**</td>
</tr>
</table>

---

# 📅 Monthly Breakdown

<table fit-page-width="true" header-row="true">
<colgroup>
<col color="blue_bg">
<col>
<col>
<col>
<col>
</colgroup>
<tr>
<td>**Month**</td>
<td>**PRs**</td>
<td>**Reviews**</td>
<td>**Lines +/-**</td>
<td>**Key Focus**</td>
</tr>
[Add row for each month, alternating gray_bg for odd rows]
</table>

---

# 🏆 Key Achievements

<callout icon="✅" color="green_bg">
	**[Achievement 1 Title]** - [Detailed description of the achievement, impact, and scope]
</callout>

<callout icon="✅" color="blue_bg">
	**[Achievement 2 Title]** - [Detailed description]
</callout>

<callout icon="✅" color="purple_bg">
	**[Achievement 3 Title]** - [Detailed description]
</callout>

<callout icon="✅" color="orange_bg">
	**[Achievement 4 Title]** - [Detailed description]
</callout>

---

# 📁 Project Contributions

▶# 🗂️ [Project 1 Name]
	<callout icon="🎯" color="blue_bg">
		**Impact:** [Business/technical impact description]
	</callout>

	**Technical Stack:**
	- [Technology 1]
	- [Technology 2]

	**Key Deliverables:**
	- [Deliverable 1]
	- [Deliverable 2]

	<callout icon="🎫" color="gray_bg">
		**Related PRs:** #X, #Y, #Z
	</callout>

▶# 🚀 [Project 2 Name]
	<callout icon="🎯" color="green_bg">
		**Impact:** [Description]
	</callout>

	**Key Features:**
	- [Feature 1]
	- [Feature 2]

	<callout icon="🎫" color="gray_bg">
		**Related PRs:** #X, #Y, #Z
	</callout>

[Add more projects as toggle sections with different emoji/colors]

---

# 🛠️ Technical Highlights

<columns>
	<column>
		<callout icon="🏗️" color="blue_bg">
			**Code Quality & Architecture**
			- [Point 1]
			- [Point 2]
			- [Point 3]
		</callout>
	</column>
	<column>
		<callout icon="⚡" color="yellow_bg">
			**Performance & Reliability**
			- [Point 1]
			- [Point 2]
			- [Point 3]
		</callout>
	</column>
</columns>

---

# 📊 Summary

<callout icon="🎉" color="green_bg">
	**[Performance Summary Title]**

	[Summary paragraph highlighting key metrics and accomplishments]
</callout>

<table fit-page-width="true" header-row="true">
<colgroup>
<col color="blue_bg">
<col>
</colgroup>
<tr>
<td>**Achievement**</td>
<td>**Details**</td>
</tr>
<tr>
<td>🚀 **Feature Delivery**</td>
<td>[Description]</td>
</tr>
<tr color="gray_bg">
<td>⚡ **High Velocity**</td>
<td>[Description]</td>
</tr>
<tr>
<td>💻 **Technical Excellence**</td>
<td>[Description]</td>
</tr>
<tr color="gray_bg">
<td>👀 **Code Review Leadership**</td>
<td>[Description]</td>
</tr>
</table>

---

<callout icon="📄" color="gray_bg">
	**Full markdown report:** `.personal/feedback-reports/[filename].md`
</callout>

---

*🤖 Generated with [Claude Code](https://claude.ai/code)*
```

### Toggle Section Rules

**CRITICAL for toggle headers (▶#):**
- ALL content inside toggles MUST be indented with a TAB character
- Each toggle should have a unique emoji
- Use different callout colors for variety (blue_bg, green_bg, purple_bg, orange_bg)

### Emoji Requirements

| Section | Required Emoji |
|---------|---------------|
| Executive Summary callouts | 🚀 💻 👀 📈 |
| Key Achievements | ✅ (in callout icon) |
| Project toggles | 🗂️ 🚀 🎁 🔄 🤖 ⚛️ etc. |
| Technical Highlights | 🏗️ ⚡ ✅ 🧹 |
| Summary | 🎉 |
| Section headers | 🏆 📁 📅 🛠️ 📊 🎫 |

---

## Step 7: Display Results

Show:
1. Link to the Notion page
2. Path to the markdown file
3. Quick summary table of key metrics
4. List of repositories searched (with contribution counts)

---

## Important Notes

- **ALWAYS search ALL repositories** - employees work across multiple repos
- Use `run_in_background: true` for all agents
- Date format for GitHub: YYYY-MM-DD
- If GitHub username not found, search by email in commits
- If a repository has 0 contributions, don't include it in tables
- CloudId for HoneyBook Jira: "honeybook"