# Create FE Tech Design

Create a Frontend Tech Design document in Notion for HoneyBook with codebase exploration, task breakdown, and testing plan.

## Input

**User provides:** $ARGUMENTS

This can be:
- A brief description of the feature
- A Backend Tech Design
- A Jira ticket ID or URL
- Any combination of the above

## Workflow

Execute these phases in order, using the specialized agents:

### Phase 1: Gather Requirements

**Analyze the requirements** to understand:
   - Feature name and purpose
   - Key functionality
   - Related resources

### Phase 2: Explore Codebase

Launch the `fe-codebase-explorer` agent with the feature details:

```
Explore the HoneyBook codebase for: [feature name/description]

Focus areas:
- [specific components or features mentioned]
- [areas of the app this relates to]

Return structured findings for the tech design.
```

This agent will return:
- Existing patterns to follow
- Reusable components and hooks
- Files to modify/create
- Potential risks

### Phase 3: Create Notion Page & Databases

Launch the `notion-tech-design-creator` agent with:

```
Create FE Tech Design page for: [Feature Name]

Requirements summary:
[Brief description from Phase 1]

Codebase exploration results:
[Results from Phase 2]

Resources:
- Figma: [url if provided]
- Jira: [url if provided]
```

This agent will:
1. Create the main page with proper structure
2. Create Tasks and Testing databases
3. Embed databases **inline** in the page (not as links)
4. Return page URL and database IDs

**Important:** Databases must appear as inline tables in the Notion page, not as links. If databases appear as links, the agent needs to use `replace_content_range` with the `<database>` tag syntax including `inline="true"` and `data-source-url` attributes.

### Phase 4: Split into Tasks

Launch the `task-splitter` agent to decompose the feature into implementation tasks:

```
Feature: [Feature Name]

Requirements:
[Summary from Phase 1]

Codebase exploration:
[Results from Phase 2]

Resources:
- Figma: [url if provided]
- Jira: [url if provided]
```

This agent will return a structured JSON with 5-10 tasks:
```json
{
  "tasks": [
    {
      "name": "Task name",
      "description": "What this task accomplishes",
      "type": "Infrastructure | Core UI | Feature | Analytics | Polish | Testing",
      "milestone": "M1 | M2",
      "files": ["src/apps/main/Feature/Component.tsx"],
      "dependencies": ["Other task name if depends on it"],
      "estimatedComplexity": "Small | Medium | Large"
    }
  ]
}
```

**Why a dedicated agent?** Task splitting is a distinct skill that benefits from:
- Focused prompting on decomposition logic
- Independent iteration and testing
- Reusability across other workflows
- Explicit output contract (not implicit decisions)

### Phase 5: Write Task Pages

Launch multiple `tech-design-task-writer` agents in parallel with the tasks from Phase 4:

```
Create tasks for: [task group name]

Tasks database data_source_id: [from Phase 3]
Testing database data_source_id: [from Phase 3]

Tasks to create:
[JSON array of tasks from Phase 4]

Codebase context:
[Relevant findings from Phase 2]
```

Each agent will:
- Verify codebase state for each task
- Create task pages with verified implementation details
- Create corresponding test cases

## Task Categories Reference

The `task-splitter` agent uses these standard categories (defined in `.claude/agents/task-splitter.md`):

| Category | Milestone | Examples |
|----------|-----------|----------|
| **Infrastructure** | M1 | Route setup, store creation, API services |
| **Core UI** | M1 | Page container, primary components, loading states |
| **Features** | M1-M2 | Individual interactions, forms, data display |
| **Analytics** | M1-M2 | Page loads, user interactions (ALWAYS separate) |
| **Polish** | M2 | Error handling, accessibility, animations |
| **Testing** | Throughout | Unit tests, integration tests, E2E |

## Notes

- All tasks must include verification of codebase state
- Follow existing HoneyBook patterns (see CLAUDE.md)
- No separate `.styles.ts` files - styles go in component files
- Extract all copy to translation files with snake_case keys