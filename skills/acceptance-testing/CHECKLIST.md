# Acceptance Test Checklist

Verification steps to ensure your acceptance tests follow HoneyBook patterns and best practices.

## Pre-Implementation

### Requirements Analysis
- [ ] Identified the component/feature to test
- [ ] Listed user interactions to cover
- [ ] Identified error states and edge cases
- [ ] Determined if async behavior needs testing
- [ ] Checked for existing test patterns in similar features

### File Setup
- [ ] Created test file: `FeatureName.acceptance.test.tsx`
- [ ] Created harness file: `FeatureName.harness.tsx`
- [ ] Created driver file: `feature-name.driver.ts`
- [ ] Files located in the same directory as the component (or in `test/` folder)

## Harness Implementation

### Root Store Setup
- [ ] Using `BaseRootStoreGenerator` for store creation
- [ ] Called `createUserWithAccount()` if user context needed
- [ ] Called `createCompany()` if company context needed
- [ ] Using custom generator if feature requires specialized setup

### Memory Adapters
- [ ] Converted relevant services with `convertToMemoryAdapter<T>()`
- [ ] Set initial mock data via adapter methods
- [ ] Set error responses for error testing scenarios
- [ ] Configured mocks/spies as needed

### Navigation Mocking (IMPORTANT)
- [ ] **Using `mockUseNavigation()` from `~/utils/tests/navigationMock`** (NOT manual jest.mock)
- [ ] Called `mockUseNavigation()` BEFORE rendering the component
- [ ] Returned `navigationMock` from harness for test assertions
- [ ] Using `navigationMock.navigate`, `navigationMock.navigateReplace`, etc. for assertions

### Provider Configuration
- [ ] Included `router` if component uses routing
- [ ] Included `modal` if component renders modals
- [ ] Included `dialog` if component uses dialogs
- [ ] Included `toast` if component shows toasts
- [ ] Included `statsig` if component uses feature flags
- [ ] Included `injector` if component uses Angular services
- [ ] Included `queryClient` if component uses React Query

### Harness Interface
- [ ] Options interface defined with optional properties
- [ ] Default values provided for all options
- [ ] Returns driver instance
- [ ] Returns adapters for assertion verification
- [ ] Returns any mocks needed for assertions

### Harness Return Object
```typescript
// Minimum return
return { driver };

// With adapters
return { driver, adapter };

// Complex scenario
return {
    driver,
    adapter,
    rootStore,
    navigationMock,
    toastStore,
    // ... any generated test data
};
```

## Driver Implementation

### Class Setup
- [ ] Extends `BaseDriver`
- [ ] Uses `i18n.getFixedT('en', NAMESPACES.FEATURE)` for translations
- [ ] Constructor calls `super(ui)`

### Query Properties
- [ ] Uses getter properties for element queries (`get element()`)
- [ ] Uses appropriate query method:
  - `getBy*` for elements that must exist
  - `queryBy*` for elements that may not exist
  - `findBy*` for async elements
- [ ] Test IDs follow pattern: `feature-element--type`

### Interaction Methods
- [ ] Returns promises for async operations
- [ ] Uses `this.type()` for text input
- [ ] Uses `this.click()` for click interactions
- [ ] Semantic method names (`submitForm()` not `clickSubmitButton()`)

### BaseItemDriver Usage
- [ ] Used for element-level interactions
- [ ] Provided `getElement`, `queryElement`, `findElement` as needed
- [ ] Composed in main driver for complex elements

### Driver Composition
- [ ] Child drivers initialized in constructor
- [ ] Exposes child driver methods or delegates appropriately

## Test File Implementation

### Structure
- [ ] Uses `describe()` for grouping related tests
- [ ] Each `it()` tests one specific behavior
- [ ] Test names start with "should"
- [ ] Clear Arrange-Act-Assert structure

### Data Setup
- [ ] Uses builder functions (`a*` pattern) for test data
- [ ] Uses `faker` for dynamic values
- [ ] No hardcoded strings for user-facing text

### Assertions
- [ ] Uses `expect()` with appropriate matchers
- [ ] Uses `waitFor()` for async assertions
- [ ] Uses `toBeInTheDocument()` for presence checks
- [ ] Uses `toBeVisible()` for visibility checks
- [ ] Uses `toHaveBeenCalled()` for mock verification

### Async Handling
- [ ] Uses `async/await` appropriately
- [ ] Uses `waitFor()` when waiting for UI changes
- [ ] Cleans up timers with `jest.useRealTimers()`

### Mock Management
- [ ] Module mocks defined outside `describe()`
- [ ] Mock functions reset in `beforeEach()`
- [ ] Date mocks cleaned up in `afterEach()`

## Test Coverage

### Scenarios to Include
- [ ] Happy path / successful flow
- [ ] Validation errors
- [ ] API errors
- [ ] Empty states
- [ ] Loading states
- [ ] User cancellation
- [ ] Edge cases (boundaries, limits)

### Interaction Types
- [ ] Form submission
- [ ] Button clicks
- [ ] Navigation
- [ ] Modal interactions
- [ ] Dropdown selections
- [ ] Date selections (if applicable)

## Common Mistakes to Avoid

### Test File
- [ ] NOT testing implementation details
- [ ] NOT using hardcoded text (using i18n instead)
- [ ] NOT sharing state between tests
- [ ] NOT forgetting to await async operations

### Harness
- [ ] NOT missing required providers
- [ ] NOT forgetting to clean up mocks/timers
- [ ] NOT using real API calls
- [ ] NOT manually mocking `useNavigation` with `jest.mock()` (use `mockUseNavigation()` instead)

### Driver
- [ ] NOT exposing implementation details
- [ ] NOT using incorrect query methods
- [ ] NOT forgetting to handle async elements

## Final Review

### Code Quality
- [ ] TypeScript types are correct
- [ ] No `any` types without justification
- [ ] Consistent naming conventions
- [ ] No console.logs or debugging code

### Test Reliability
- [ ] Tests pass consistently (no flaky tests)
- [ ] Tests are independent (can run in any order)
- [ ] Tests complete in reasonable time

### Documentation
- [ ] Complex harness options are documented
- [ ] Non-obvious driver methods have clear names
- [ ] Test file organization is logical

## Quick Reference: File Structure

```
Feature/
├── Feature.tsx                      # Component
├── Feature.acceptance.test.tsx      # Test file
├── Feature.harness.tsx              # Harness
├── feature.driver.ts                # Driver
└── test/                            # Alternative location
    ├── Feature.acceptance.test.tsx
    ├── Feature.harness.tsx
    └── feature.driver.ts
```

## Quick Reference: Import Checklist

```typescript
// Test file imports
import { createFeatureHarness } from './Feature.harness';
import { waitFor } from '@testing-library/react';
import { faker } from '@faker-js/faker';

// Harness imports
import { BaseRootStoreGenerator } from '~/utils/tests/base-root-store-generator';
import { getRenderWrapper } from '~/utils/test-renderer.utils';
import { convertToMemoryAdapter } from '~/testing/kits-infra/memory-adapter';
import { mockUseNavigation } from '~/utils/tests/navigationMock';
import { FeatureDriver } from './feature.driver';

// Driver imports
import { BaseDriver, BaseItemDriver } from '~/common/base.driver';
import i18n, { NAMESPACES } from '~/i18n';
```

## Quick Reference: Common Provider Props

| Provider | When to Use |
|----------|-------------|
| `router: true` | Component uses React Router |
| `router: { initialEntries: ['/path'] }` | Start at specific route |
| `modal: true` | Component renders modals |
| `dialog: true` | Component uses dialog components |
| `toast: true` | Component shows toast notifications |
| `statsig: true` | Component uses feature flags |
| `statsig: { gates: {...} }` | Set specific feature flags |
| `injector: true` | Component uses Angular services |
| `queryClient: true` | Component uses React Query |
| `queryParam: true` | Component reads URL params |
| `dnd: true` | Component uses drag and drop |
