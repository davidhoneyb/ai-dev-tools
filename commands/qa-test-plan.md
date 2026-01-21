# QA Test Plan Generator

Generate a comprehensive manual QA test plan by researching a feature in the codebase and producing actionable test cases.

## Usage

```
/qa-test-plan [feature-path-or-name]
```

- Provide a file path, directory path, or feature name to research
- Examples: `/qa-test-plan src/apps/main/Setup`, `/qa-test-plan InvoiceModal`, `/qa-test-plan booking flow`

## Instructions

### Phase 1: Feature Research

**This phase is critical - thoroughly explore the codebase before generating any test plan.**

#### 1.1 Identify Feature Scope

1. If a path is provided, start there. Otherwise, search for the feature by name
2. Identify all related files:
   - Main components (`.tsx`, `.jsx`)
   - Hooks and state management (`use*.ts`, `*.store.ts`)
   - API calls and services (`*.service.ts`, `*.api.ts`)
   - Types and interfaces (`*.types.ts`)
   - Tests for reference (`*.test.tsx`, `*.spec.ts`)

#### 1.2 Understand Feature Behavior

Read the code to understand:

1. **User Entry Points**: How does a user access this feature?
2. **User Flows**: What are the main paths a user can take?
3. **Conditional Rendering**: What shows/hides based on state, permissions, or feature flags?
4. **Form Validation**: What validations exist? What are the error states?
5. **API Interactions**: What data is fetched? What mutations occur?
6. **Edge Cases**: Empty states, loading states, error states
7. **Feature Flags**: Are parts of the feature behind flags (Statsig)?
8. **Permissions/Roles**: Does behavior differ by user type?

#### 1.3 Check Existing Tests

Review existing test files for:
- Test scenarios already covered
- Edge cases the developers thought important
- Mock data that reveals expected states

### Phase 2: Identify Test Cases

Organize test cases into these categories:

#### 2.1 Happy Path Tests
- Core functionality working as expected
- Main user flows from start to finish

#### 2.2 Input Validation Tests
- Required fields
- Field format validation (email, phone, etc.)
- Character limits
- Special characters handling

#### 2.3 State Tests
- Loading states (spinners, skeletons)
- Empty states (no data)
- Error states (API failures, network issues)
- Success states (confirmations, redirects)

#### 2.4 Conditional Logic Tests
- Feature flag variations
- Permission-based UI differences
- Device/viewport differences (mobile vs desktop)
- User type variations (new user vs existing)

#### 2.5 Integration Tests
- Navigation between related features
- Data persistence after actions
- Side effects (emails sent, notifications triggered)

### Phase 3: Generate Test Plan

#### What to INCLUDE:
- Functional behavior verification
- User interaction flows
- Data validation rules
- Error handling scenarios
- State transitions
- Navigation and routing
- Accessibility basics (keyboard navigation, screen reader labels)
- Responsive behavior at major breakpoints (mobile, tablet, desktop)

#### What to EXCLUDE:
- Animation durations or timing
- Exact pixel measurements for borders, margins, padding
- Exact font sizes or font weights
- Exact color hex values (unless critical to brand)
- Cross-browser compatibility testing
- Performance benchmarks
- Security penetration testing

### Phase 4: Output Files

Generate TWO files in the `.personal/qa-plans/` directory:

#### 4.1 Markdown File (`[feature-name]-qa-plan.md`)

Structure:
```markdown
# QA Test Plan: [Feature Name]

## Overview
Brief description of the feature and its purpose.

## Test Environment
- URL/Route to access feature
- Required user type/permissions
- Feature flags needed (if any)
- Test data requirements

## Test Cases

### 1. [Category Name]

#### TC-001: [Test Case Title]
**Objective**: What are we verifying?
**Preconditions**: What state must exist before testing?
**Steps**:
1. Step one
2. Step two
3. Step three
**Expected Result**: What should happen?
**Notes**: Any additional context

[Continue with more test cases...]

## Edge Cases & Error Scenarios
List of edge cases discovered during research.

## Out of Scope
Items explicitly not covered by this test plan.
```

#### 4.2 CSV File (`[feature-name]-qa-plan.csv`)

Format for Google Sheets import:
```csv
Test ID,Category,Title,Objective,Preconditions,Steps,Expected Result,Status,Tester,Notes
TC-001,Happy Path,User completes form,Verify form submission works,User is logged in,"1. Navigate to form\n2. Fill required fields\n3. Click Submit",Success message appears,Not Started,,
```

**CSV Columns**:
| Column | Description |
|--------|-------------|
| Test ID | Unique identifier (TC-001, TC-002, etc.) |
| Category | Test category (Happy Path, Validation, Error States, etc.) |
| Title | Short descriptive title |
| Objective | What is being verified |
| Preconditions | Required setup before test |
| Steps | Numbered steps (use `\n` for line breaks in CSV) |
| Expected Result | What should happen |
| Status | Default: "Not Started" |
| Tester | Leave empty |
| Notes | Additional context |

### Phase 5: Summarize Findings

After generating the files, provide:
1. Total number of test cases
2. Breakdown by category
3. Key areas of risk or complexity
4. Recommendations for test prioritization
5. Any gaps or areas needing clarification from the team

## Best Practices

### Test Case Writing
- Use clear, action-oriented language
- Each step should be atomic and verifiable
- Expected results should be specific and measurable
- Avoid assumptions - state preconditions explicitly

### Ordering
- Start with happy path tests
- Follow with validation tests
- Then error states
- End with edge cases

### Naming Convention
- Test IDs: `TC-XXX` (e.g., TC-001, TC-002)
- Categories: Use consistent category names
- Titles: Start with verb (Verify, Confirm, Check, Validate)

## Example Output

### Sample Test Case (Markdown):

```markdown
#### TC-003: User submits empty required field
**Objective**: Verify validation prevents submission with empty required fields
**Preconditions**: User is on the form page
**Steps**:
1. Leave the "Email" field empty
2. Fill all other required fields with valid data
3. Click "Submit" button
**Expected Result**:
- Form does not submit
- Error message "Email is required" appears below the field
- Field is highlighted in red
**Notes**: Check both inline validation (on blur) and form submission validation
```

### Sample CSV Row:
```csv
TC-003,Validation,User submits empty required field,Verify validation prevents submission with empty required fields,User is on the form page,"1. Leave Email field empty\n2. Fill all other required fields\n3. Click Submit","Form does not submit; Error message appears; Field highlighted",Not Started,,Check inline and submit validation
```