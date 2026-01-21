# Acceptance Testing Patterns

Common patterns for HoneyBook acceptance tests, organized by testing scenario.

## Pattern 1: Basic Happy Path Test

Simple test verifying expected rendering and initial state.

```typescript
import { createFeatureHarness } from './Feature.harness';

describe('Feature tests', () => {
    it('renders feature with expected data', async () => {
        const items = [
            aDataItem({ status: 'active' }),
            aDataItem({ status: 'pending' })
        ];
        const { driver } = createFeatureHarness({ items });

        driver.checkContainerRendered();
        expect(driver.getAllItems().length).toEqual(2);
    });
});
```

## Pattern 2: Navigation Mocking (Best Practice)

**IMPORTANT:** Always use `mockUseNavigation()` to mock navigation. Never manually mock the `useNavigation` module or create custom navigation mocks.

### Harness Setup
```typescript
import { mockUseNavigation } from '~/utils/tests/navigationMock';

export function createFeatureHarness(options = {}) {
    const generator = new BaseRootStoreGenerator();
    generator.createUserWithAccount();
    const rootStore = generator.rootStore;

    // Always use mockUseNavigation - NOT manual jest.mock
    const navigationMock = mockUseNavigation();

    const ui = getRenderWrapper({
        rootStore,
        providerProps: { router: true, modal: true }
    })(<FeatureComponent />);

    return {
        driver: new FeatureDriver(ui),
        navigationMock  // Return for assertions
    };
}
```

### Test Usage
```typescript
it('should navigate to home after success', async () => {
    const { driver, navigationMock } = createFeatureHarness();

    await driver.submitForm();

    expect(navigationMock.navigate).toHaveBeenCalledWith(AppStates.HOME);
});

it('should navigate with params', async () => {
    const { driver, navigationMock } = createFeatureHarness();

    await driver.selectProject(projectId);

    expect(navigationMock.navigate).toHaveBeenCalledWith(
        AppStates.PROJECT,
        { id: projectId }
    );
});

it('should use navigateReplace for redirects', async () => {
    const { driver, navigationMock } = createFeatureHarness();

    await driver.completeOnboarding();

    expect(navigationMock.navigateReplace).toHaveBeenCalled();
});
```

## Pattern 3: User Interaction Flow

Testing complete user workflows with form submissions.

```typescript
it('should submit form with user data', async () => {
    const email = faker.internet.email();
    const name = faker.person.fullName();
    const { driver, adapter, navigationMock } = createFormHarness();

    await driver.enterName(name);
    await driver.enterEmail(email);
    await driver.submitForm();

    expect(adapter.wasRequestMadeTo('/api/submit')).toBe(true);
    expect(navigationMock.navigate).toHaveBeenCalled();
});
```

## Pattern 4: Validation Error Testing

Testing form validation and error messages.

```typescript
it('should display validation errors for empty fields', async () => {
    const { driver, submitMock } = createFormHarness();

    await driver.submitForm();

    expect(
        await driver.checkTextShown(driver.t('form.email.validation.required'))
    ).toBeVisible();
    expect(submitMock).not.toHaveBeenCalled();
});
```

## Pattern 5: Async Loading and Waiting

Testing components with async data loading.

```typescript
it('should show modal after async operation', async () => {
    const { driver } = createFeatureHarness({
        asyncResponse: { data: { status: 'pending' } }
    });

    await driver.clickTriggerButton();

    await waitFor(() =>
        expect(driver.confirmationModal).toBeVisible()
    );

    await driver.confirmModal();

    await waitFor(() =>
        expect(driver.successMessage).toBeInTheDocument()
    );
});
```

## Pattern 6: Hook Testing with renderHook

Testing custom hooks in isolation.

```typescript
import { renderHook } from '@testing-library/react';

it('should create a new item', async () => {
    const { adapter, wrapper } = createHookHarness({
        mockData: [existingItem]
    });

    const { result } = renderHook(
        () => useFeatureHook(),
        { wrapper }
    );

    const newItem = await result.current.createItem({
        type: ItemType.Default,
        data: { name: 'New Item' }
    });

    expect(newItem).toStrictEqual(
        expect.objectContaining({ id: expect.any(String) })
    );
});
```

## Pattern 7: Parameterized Tests with it.each

Testing multiple scenarios with shared structure.

```typescript
const dateTestCases = [
    { name: 'same day event', item: { start: '2024-01-18', end: '2024-01-18' }, expected: 'Jan 18' },
    { name: 'multi-day event', item: { start: '2024-01-18', end: '2024-01-19' }, expected: 'Jan 18-19' },
    { name: 'cross-month event', item: { start: '2024-01-30', end: '2024-02-02' }, expected: 'Jan 30 - Feb 2' }
];

it.each(dateTestCases)('renders $name correctly', async ({ item, expected }) => {
    const { driver } = createCalendarHarness({ itemProps: item });

    expect(driver.getEventDate()).toHaveTextContent(expected);
});
```

## Pattern 8: Mock Date Control

Testing time-dependent behavior.

```typescript
import MockDate from 'mockdate';

describe('Time-dependent feature', () => {
    beforeEach(() => {
        MockDate.set('Jun 11, 2024 10:00:00');
    });

    afterEach(() => {
        MockDate.reset();
    });

    it('displays correct month based on current date', async () => {
        const { driver } = await createCalendarPageHarness();
        expect(driver.getCalendarTitle()).toHaveTextContent('June 2024');
    });
});
```

## Pattern 9: Jest Fake Timers

Testing time-based functionality like delays and debouncing.

```typescript
it('should show button after delay', async () => {
    jest.useFakeTimers();

    const { driver } = createFeatureHarness();
    const actionSpy = jest.spyOn(service, 'performAction');

    // Verify button is initially hidden
    expect(driver.queryActionButton()).not.toBeInTheDocument();

    // Advance timers to trigger behavior
    jest.advanceTimersByTime(30000);

    await waitFor(() => {
        expect(driver.actionButton).toBeInTheDocument();
    });

    jest.useRealTimers();

    await driver.clickActionButton();

    await waitFor(() => {
        expect(actionSpy).toHaveBeenCalled();
    });
});
```

## Pattern 10: Module Mocking with Reset

Testing components that use external hooks/services.

```typescript
const mockTrackLoad = jest.fn();
const mockTrackClick = jest.fn();

jest.mock('~/common/useAnalytics', () => ({
    __esModule: true,
    default: () => ({
        trackLoaded: mockTrackLoad,
        trackClick: mockTrackClick
    }),
    useDataAnalytics: () => ({
        trackClick: mockTrackClick,
        trackLoaded: mockTrackLoad
    })
}));

describe('Feature with analytics', () => {
    beforeEach(() => {
        mockTrackLoad.mockReset();
        mockTrackClick.mockReset();
    });

    it('should track load on render', async () => {
        const { driver } = createFeatureHarness();

        await waitFor(() => {
            expect(driver.container.element).toBeVisible();
        });
        expect(mockTrackLoad).toHaveBeenCalledTimes(1);
    });

    it('should track click on button', async () => {
        const { driver } = createFeatureHarness();

        await driver.clickTrackableButton();

        expect(mockTrackClick).toHaveBeenCalledWith(
            expect.objectContaining({ action: 'button_clicked' })
        );
    });
});
```

## Pattern 11: Toast Store Assertions

Testing toast notifications.

```typescript
it('should show error toast on failure', async () => {
    const { driver, toastStore } = createFeatureHarness({
        submitError: 'server_error'
    });

    await driver.enterData('test');
    await driver.submitForm();

    expect(toastStore.toasts).toContainEqual(
        expect.objectContaining({
            text: driver.t('errors.generic'),
            type: ToastType.Error
        })
    );
});
```

## Pattern 12: Responsive Testing

Testing mobile vs desktop behavior.

```typescript
import { setWindowSize } from '~/utils/tests/global.utils';

describe('Responsive feature', () => {
    let originalWidth: number;

    beforeEach(() => {
        originalWidth = window.innerWidth;
    });

    afterEach(() => {
        window.innerWidth = originalWidth;
    });

    it('should render mobile view on small screens', async () => {
        setWindowSize('small');
        const { driver } = createFeatureHarness();

        expect(driver.getMobileView()).toBeInTheDocument();
        expect(driver.queryDesktopView()).not.toBeInTheDocument();
    });

    it('should render desktop view on large screens', async () => {
        setWindowSize('large');
        const { driver } = createFeatureHarness();

        expect(driver.getDesktopView()).toBeInTheDocument();
        expect(driver.queryMobileView()).not.toBeInTheDocument();
    });
});
```

## Pattern 13: Error State Testing

Testing error scenarios and error handling.

```typescript
it('should handle API error gracefully', async () => {
    const { driver, navigationMock } = createFeatureHarness({
        apiError: { data: { error_type: 'NotFoundError' } }
    });

    await driver.loadData();

    await waitFor(() =>
        expect(driver.errorMessage).toBeVisible()
    );
    expect(driver.getErrorText()).toContain(driver.t('errors.not_found'));
    expect(navigationMock.navigate).not.toHaveBeenCalled();
});
```

## Pattern 14: Async Harness with Initial Wait

For complex harnesses that need async setup.

```typescript
export const createFeatureHarness = async ({
    initialData,
    waitForLoad = true
}: HarnessOptions = {}) => {
    const generator = new BaseRootStoreGenerator();
    generator.createUserWithAccount();
    generator.createCompany();

    const adapter = convertToMemoryAdapter<FeatureAdapter>(
        generator.rootStore.featureService
    );

    // Async setup operations
    const item = await adapter.createItem({
        userId,
        ...initialData
    });

    const ui = getRenderWrapper({
        rootStore: generator.rootStore,
        providerProps: { router: true, modal: true }
    })(<FeatureComponent />);

    const driver = new FeatureDriver(ui);

    // Wait for initial render if needed
    if (waitForLoad && initialData) {
        await waitFor(() => expect(driver.getContainer()).toBeInTheDocument());
    }

    return {
        driver,
        adapter,
        createdItem: item
    };
};
```

## Pattern 15: Inner Component Pattern for Hook Testing

Testing hooks that require context.

```typescript
export function createHookHarness({ hookProps, contextProps }: Props) {
    const generator = new BaseRootStoreGenerator();
    generator.createUserWithAccount();
    generator.createCompany();

    // Inner component that uses hooks
    const ToRender = () => {
        const { state, dispatch } = useFeatureHook(hookProps || {});

        return (
            <FeatureContext.Provider value={{ state, dispatch }}>
                <FeatureComponent {...contextProps} />
            </FeatureContext.Provider>
        );
    };

    const ui = getRenderWrapper({
        rootStore: generator.rootStore,
        providerProps: { modal: true, injector: true }
    })(<ToRender />);

    return { driver: new FeatureDriver(ui) };
}
```

## Pattern 16: WebSocket Testing

Testing real-time features.

```typescript
export function createRealTimeFeatureHarness(options) {
    const generator = new BaseRootStoreGenerator();
    generator.createCompany();
    generator.createUserWithAccount();

    // Connect WebSocket for real-time features
    generator.connectToWebSocket();

    const ui = getRenderWrapper({
        rootStore: generator.rootStore,
        providerProps: { router: true }
    })(<RealTimeFeature />);

    return {
        driver: new RealTimeFeatureDriver(ui),
        webSocketsService: generator.rootStore.webSocketsService
    };
}

// In test
it('should update on websocket message', async () => {
    const { driver, webSocketsService } = createRealTimeFeatureHarness();

    // Simulate websocket message
    webSocketsService.emit('update', { id: '123', status: 'completed' });

    await waitFor(() =>
        expect(driver.getItemStatus('123')).toHaveTextContent('completed')
    );
});
```