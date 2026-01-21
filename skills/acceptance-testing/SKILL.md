---
name: acceptance-testing
description: Write acceptance tests for React components using the HoneyBook testing architecture (harness, driver, test-kit patterns). Use when writing tests, creating test files, adding acceptance tests, testing components, testing hooks, or when the user mentions harness, driver, or test-kit.
---

# HoneyBook Acceptance Testing

Write comprehensive acceptance tests following HoneyBook's three-layer testing architecture: Test-Kit (infrastructure), Harness (environment), and Driver (UI interaction).

## When This Skill Applies

- Writing new acceptance tests for React components
- Creating test harnesses for feature testing
- Building drivers for UI interaction
- Testing hooks with renderHook
- Adding test coverage to existing features
- Migrating or refactoring existing tests
- Creating parameterized test cases
- Testing responsive behavior
- Testing async flows and timers

## Core Principles

1. **Three-Layer Architecture** - Separate concerns: Test-Kit for infrastructure, Harness for environment setup, Driver for UI interactions
2. **Semantic Interactions** - Drivers provide meaningful methods (`submitForm()`) not implementation details (`clickButton()`)
3. **Realistic Data** - Use builder functions (`a*` pattern) with Faker for test data, never hardcode values
4. **i18n Independence** - Use translation keys in drivers, never hardcode user-facing text
5. **Single Responsibility** - Each test verifies one behavior with clear Arrange-Act-Assert structure

## Quick Reference

### Test File Structure

```typescript
import { createFeatureHarness } from './Feature.harness';
import { waitFor } from '@testing-library/react';

describe('Feature tests', () => {
    it('should render correctly', async () => {
        const { driver } = createFeatureHarness();
        expect(driver.getTitle()).toBeInTheDocument();
    });

    it('should handle user interaction', async () => {
        const { driver, adapter } = createFeatureHarness();

        await driver.enterEmail('test@example.com');
        await driver.submitForm();

        expect(adapter.wasRequestMadeTo('/api/submit')).toBe(true);
    });
});
```

### Basic Harness

```typescript
interface HarnessOptions {
    initialData?: DataType;
    isError?: boolean;
}

export function createFeatureHarness(options: HarnessOptions = {}) {
    const generator = new BaseRootStoreGenerator();
    generator.createUserWithAccount();
    generator.createCompany();
    const rootStore = generator.rootStore;

    const adapter = convertToMemoryAdapter<ServiceAdapter>(
        rootStore.featureService
    );

    if (options.initialData) {
        adapter.setData(options.initialData);
    }

    const ui = getRenderWrapper({
        rootStore,
        providerProps: { router: true, modal: true }
    })(<FeatureComponent />);

    return {
        driver: new FeatureDriver(ui),
        adapter,
        rootStore
    };
}
```

### Basic Driver

```typescript
export class FeatureDriver extends BaseDriver {
    t = i18n.getFixedT('en', NAMESPACES.FEATURE);

    // Query properties
    get submitButton() {
        return this.ui.getByTestId('feature-submit--button');
    }

    get emailInput() {
        return this.ui.getByTestId('feature-email--input');
    }

    // Interaction methods
    async enterEmail(email: string) {
        return this.type(this.emailInput, email);
    }

    async submitForm() {
        return this.click(this.submitButton);
    }

    // Assertion helpers
    checkFormVisible() {
        expect(this.ui.getByTestId('feature-form--container')).toBeVisible();
    }
}
```

## Reference Documentation

- [Patterns](PATTERNS.md) - Common testing patterns and structures
- [Examples](EXAMPLES.md) - Real examples from the HoneyBook codebase
- [Checklist](CHECKLIST.md) - Verification steps for test implementation

## File Naming Conventions

| File Type | Convention | Example |
|-----------|------------|---------|
| Test file | `*.acceptance.test.tsx` | `Login.acceptance.test.tsx` |
| Harness | `*.harness.tsx` | `Login.harness.tsx` |
| Driver | `*.driver.ts` | `login.driver.ts` |
| Test-Kit | `*.test-kit.ts` | `user.test-kit.ts` |
| Builder | `a*` function | `aUser()`, `aProject()` |
| Test ID | `feature-element--type` | `login-email--input` |

## Test ID Naming

Follow the pattern: `<feature>-<element>--<type>`

```tsx
// Component
<button data-testid="login-submit--button">Submit</button>
<input data-testid="login-email--input" />
<div data-testid="login-error--container" />
```

## Query Selection Guide

| Method | Returns | Use When |
|--------|---------|----------|
| `getBy*` | Element | Element must exist (throws if not found) |
| `queryBy*` | Element \| null | Element may not exist |
| `findBy*` | Promise<Element> | Element loads asynchronously |
| `getAllBy*` | Element[] | Multiple elements must exist |
| `queryAllBy*` | Element[] | Multiple elements may exist |
| `findAllBy*` | Promise<Element[]> | Multiple elements load async |

## Provider Configuration

The `getRenderWrapper` function supports these providers:

```typescript
getRenderWrapper({
    rootStore,
    providerProps: {
        theme: boolean | IFlowTheme,      // Styled-components theme
        router: boolean | MemoryRouterProps, // React Router
        modal: boolean,                    // Modal dialogs
        dialog: boolean,                   // Dialog modals
        toast: boolean,                    // Toast notifications
        queryParam: boolean,               // Query parameter state
        injector: boolean | PartialDeep,   // Legacy Angular services
        statsig: boolean | StatsigTestProps, // Feature flags
        queryClient: boolean,              // React Query
        dnd: boolean,                      // React DnD
        ai: boolean,                       // AI features
    }
})
```

## Guidelines

### Do
- Use `BaseDriver` for component drivers, `BaseItemDriver` for element drivers
- Compose drivers for complex components
- Use `waitFor` for async assertions
- Return adapters from harness for request verification
- Use `faker` for generating realistic test data
- Reset mocks in `beforeEach` blocks

### Don't
- Hardcode user-facing text (use i18n)
- Test implementation details
- Share state between tests
- Use `getBy*` for elements that may not exist
- Forget to clean up timers (`jest.useRealTimers()`)
- Make assertions without waiting for async operations

## Common Test Patterns

### Navigation Mocking (IMPORTANT)
Always use `mockUseNavigation()` to mock the `useNavigation` hook. Do NOT manually mock the module or create custom navigation mocks.

```typescript
// In harness file
import { mockUseNavigation } from '~/utils/tests/navigationMock';

export function createFeatureHarness() {
    // ... root store setup ...

    const navigationMock = mockUseNavigation();

    // ... render component ...

    return {
        driver,
        navigationMock  // Return for test assertions
    };
}

// In test file
it('should navigate after action', async () => {
    const { driver, navigationMock } = createFeatureHarness();

    await driver.submitForm();

    expect(navigationMock.navigate).toHaveBeenCalledWith(AppStates.HOME);
});
```

### Async Waiting
```typescript
await waitFor(() => expect(driver.modal).toBeVisible());
```

### Mock Verification
```typescript
expect(adapter.wasRequestMadeTo('/api/endpoint')).toBe(true);
expect(mockFn).toHaveBeenCalledWith(expect.objectContaining({ key: 'value' }));
```

### Toast Assertions
```typescript
expect(toastStore.toasts).toContainEqual(
    expect.objectContaining({
        text: driver.t('error.message'),
        type: ToastType.Error
    })
);
```

### Timer Control
```typescript
jest.useFakeTimers();
jest.advanceTimersByTime(30000);
// ... test
jest.useRealTimers();
```

## Key File Locations

```
src/
├── common/
│   ├── base.driver.ts          # BaseDriver class
│   ├── form.driver.ts          # FormDriver
│   └── hbui.driver.ts          # HbuiDriver
├── testing/
│   └── kits-infra/
│       └── test-kits/          # All test-kits
└── utils/
    ├── test-renderer.utils.tsx # getRenderWrapper
    └── tests/
        └── base-root-store-generator.ts
```