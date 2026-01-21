# Interview for Feature Spec

Interview the user about a feature to generate a comprehensive specification document. Asks in-depth, non-obvious questions about technical implementation, UI/UX, concerns, and tradeoffs.

## Arguments

The feature description is passed via `$ARGUMENTS`. Example: `/interview Add chord transposition feature`

## Workflow

### Phase 1: Initial Analysis

1. Parse `$ARGUMENTS` for the feature description
2. Generate a slug from the feature name using format: `YYYY-MM-DD-<short-slug>`
3. Identify key areas that need clarification based on the request

### Phase 2: Adaptive Interview

Conduct an in-depth interview using `AskUserQuestion`. The goal is to uncover non-obvious requirements, edge cases, and tradeoffs.

**Question Guidelines:**

- Ask 1-4 questions per round (use multi-question capability)
- Questions should be NON-OBVIOUS - avoid surface-level clarifications
- Probe implications and second-order effects
- Focus on what could go wrong, not just what should go right
- Ask about what's explicitly NOT included in scope

**Areas to Cover:**

1. **Technical Implementation**

   - How does this interact with existing features?
   - What state needs to be managed and where?
   - What happens in offline/error scenarios?
   - Are there performance implications at scale?
   - What existing patterns should this follow or break from?

2. **UI/UX**

   - What's the user's mental model for this feature?
   - How does the user know it's working?
   - What happens when things go wrong (error states)?
   - How does this affect existing workflows?
   - Mobile vs desktop considerations?

3. **Scope & Tradeoffs**
   - What's the minimum viable version vs full vision?
   - What are we explicitly NOT building?
   - What technical debt might this introduce?
   - What dependencies or blockers exist?
   - Is there a simpler alternative we should consider?

**When to Stop Interviewing:**

- All critical areas have been explored
- User explicitly indicates they're satisfied ("that's enough", "let's write the spec")
- Questions start becoming low-value or repetitive
- Sufficient clarity exists to write a meaningful spec

Typically 2-4 rounds of questions, but adapt based on complexity.

### Phase 3: Generate Spec

After the interview, create the spec file:

1. **Create directory**: `ai_docs/features/<slug>/` (if it doesn't exist)
2. **Write spec**: `ai_docs/features/<slug>/spec.md`

Use this template:

```markdown
# Feature Spec: <Feature Name>

**Created**: YYYY-MM-DD
**Status**: Draft

## Summary

<Brief description from the initial prompt>

## Requirements

<Bullet list of core requirements extracted from the initial prompt>

## Interview Findings

### Technical Implementation

<Q&A pairs from the interview with key decisions captured>

### UI/UX

<Q&A pairs from the interview with key decisions captured>

### Scope & Tradeoffs

<What's included, what's explicitly excluded, and why>

## Technical Approach

<High-level approach based on interview findings - NOT a detailed implementation plan>

## Open Questions

<Any remaining uncertainties that should be resolved during implementation>
```

## Critical Rules

1. **DO NOT implement anything** - This command only produces the spec
2. **DO NOT proceed to planning** - Use `/plan` separately after spec is complete
3. **DO NOT ask obvious questions** - "What should the button look like?" is too surface-level
4. **DO probe deeply** - "What happens if the user is mid-edit when sync fails?" is good
5. **DO capture tradeoffs** - Document what was considered and rejected

## Example Usage

```
/interview Add keyboard shortcuts for common actions
/interview Implement offline mode for chord editing
/interview Add collaborative editing for sessions
```

## Example Interview Questions

Good (non-obvious):

- "If two users edit the same chord simultaneously, how should conflicts resolve?"
- "Should keyboard shortcuts work when a modal is open, or only in the main view?"
- "What's the recovery path if offline edits conflict with server state?"

Avoid (too obvious):

- "What color should the button be?"
- "Where should the feature be located?"
- "Should there be a confirmation dialog?"
