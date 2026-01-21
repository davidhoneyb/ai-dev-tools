---
name: review-plan
description: |
  Deep review of feature implementation plans and tech designs. Analyzes completeness, technical coherence, codebase alignment, risks, scope, testability, and task sequencing. Compares against spec/PRD if provided. Use when you have a tech design or implementation plan (.md file or any format) that needs thorough review before implementation. Trigger: /review-plan path/to/design.md [optional-spec-path-or-notion-url]
---

# Tech Design Review

Perform a comprehensive review of a tech design or implementation plan, producing actionable feedback.

## Workflow

### 1. Gather Inputs

Prompt for required information if not provided as arguments:
- **Design file path** (required): Path to the tech design/implementation plan
- **Spec source** (optional): Path to .md file OR Notion page URL containing the spec/PRD

### 2. Read the Design

Read the design file using the Read tool.

### 3. Fetch the Spec (if provided)

- **For .md files**: Use Read tool
- **For Notion URLs**: Use Notion MCP tools if available, otherwise WebFetch

### 4. Explore Codebase for Context

Use the Task tool with `subagent_type: "Explore"` to verify technical claims and gather context. Launch sub-agents to:
- Verify that referenced components, hooks, stores, and utilities exist
- Check if proposed patterns align with existing codebase conventions
- Identify related code that the design might have missed
- Validate API endpoints, types, and interfaces mentioned

Example prompts for Explore agents:
- "Find how [component X] is currently implemented and what patterns it uses"
- "Search for existing implementations of [feature type] to identify patterns"
- "Verify that [API/hook/store] exists and check its interface"

### 5. Produce the Review

Write a comprehensive review covering ALL of the following criteria:

#### Completeness
- Missing information or undefined behavior
- Edge cases not addressed
- Error handling gaps
- Loading/empty/error states
- Accessibility considerations
- Mobile/responsive considerations

#### Technical Coherence
- Do the proposed pieces fit together logically?
- Are there contradictions or inconsistencies?
- Is the data flow clear and sensible?
- Are component boundaries well-defined?

#### Codebase Alignment
- Does it follow existing patterns and conventions?
- Are there similar features to reference or reuse?
- Does it leverage existing utilities, hooks, or components?
- Is it consistent with the project's architecture?

#### Risk Identification
- What could go wrong during implementation?
- Performance concerns
- Security considerations
- Breaking changes or backward compatibility
- Dependencies on external systems or teams

#### Scope Assessment
- Is the scope well-defined and reasonable?
- Signs of scope creep or over-engineering
- Features that could be deferred
- MVP vs nice-to-have clarity

#### Testability
- How will this be tested?
- Are there clear acceptance criteria?
- Unit test considerations
- Integration test considerations

#### Dependencies & Sequencing
- Are tasks in a logical order?
- Are dependencies between tasks clear?
- Are there blockers or prerequisites identified?
- Could tasks be parallelized?

#### Spec Alignment (if spec provided)
- Does the design address all spec requirements?
- Are there gaps between spec and implementation plan?
- Does the design add things not in the spec?

### 6. Structure the Output

Format the review with clear sections:
- Executive summary (2-3 sentences)
- Strengths (what's good about the design)
- Concerns by category (using the criteria above)
- Open questions (things that need clarification)
- Suggestions (specific improvements)
- Recommended next steps

### 7. Save the Review

Write the review to `plan-review.md` in the same folder as the design file.

## Output Example

```markdown
# Tech Design Review: [Design Title]

## Summary
[2-3 sentence overview of the design and overall assessment]

## Strengths
- [What the design does well]

## Concerns

### Completeness
- [Specific gaps identified]

### Technical Coherence
- [Inconsistencies or unclear areas]

### Codebase Alignment
- [Deviations from existing patterns]

### Risks
- [Potential issues]

### Scope
- [Scope concerns]

### Testability
- [Testing gaps]

### Dependencies & Sequencing
- [Ordering issues]

## Open Questions
1. [Question needing clarification]
2. [Another question]

## Suggestions
1. [Specific improvement suggestion]
2. [Another suggestion]

## Recommended Next Steps
1. [Action item]
2. [Action item]
```

## Important Notes

- Be thorough but constructive - the goal is to improve the design, not criticize it
- Prioritize concerns by impact (high/medium/low)
- Be specific - reference exact sections, line numbers, or quotes from the design
- When suggesting improvements, explain the "why" not just the "what"
- If codebase exploration reveals patterns the design should follow, include code references