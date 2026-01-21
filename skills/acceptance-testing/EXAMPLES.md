# Acceptance Testing Examples

Real-world examples from the HoneyBook codebase demonstrating the testing architecture.

## Example 1: Login Flow Test

Complete login flow with error handling.

### Test File: `Login.acceptance.test.tsx`

```typescript
import { createLoginHarness } from './Login.harness';
import { faker } from '@faker-js/faker';
import { waitFor } from '@testing-library/react';

describe('Login tests', () => {
    describe('successful login', () => {
        it('should login with email correctly', async () => {
            const email = faker.internet.email();
            const password = faker.internet.password();
            const { driver, loginMock, navigationMock } = createLoginHarness({ email });

            await driver.enterEmail(email);
            await driver.enterPassword(password);
            await driver.submitLoginForm();

            expect(loginMock).toHaveBeenCalledWith(
                expect.objectContaining({ email, password })
            );
            expect(navigationMock.navigate).toHaveBeenCalled();
        });
    });

    describe('validation errors', () => {
        it('should display validation error for empty email', async () => {
            const { driver, loginMock } = createLoginHarness();

            await driver.submitLoginForm();

            expect(
                await driver.checkTextShown(driver.t('login_form.email.validation.required'))
            ).toBeVisible();
            expect(loginMock).not.toHaveBeenCalled();
        });
    });

    describe('error handling', () => {
        it('should show expired password modal', async () => {
            const email = faker.internet.email();
            const password = faker.internet.password();
            const { driver, navigationMock } = createLoginHarness({
                loginError: { data: { error_type: 'HBPasswordExpiredError' } }
            });

            await driver.enterEmail(email);
            await driver.enterPassword(password);
            await driver.submitLoginForm();

            await waitFor(() =>
                expect(driver.expiredPasswordModal).toBeVisible()
            );
        });
    });
});
```

### Harness: `Login.harness.tsx`

```typescript
import { BaseRootStoreGenerator } from '~/utils/tests/base-root-store-generator';
import { getRenderWrapper } from '~/utils/test-renderer.utils';
import { convertToMemoryAdapter } from '~/testing/kits-infra/memory-adapter';
import { mockUseNavigation } from '~/utils/tests/navigationMock';
import { LoginDriver } from './login.driver';
import { LoginPage } from './LoginPage';

interface LoginHarnessOptions {
    email?: string;
    loginError?: { data: { error_type: string } };
}

export function createLoginHarness(options: LoginHarnessOptions = {}) {
    const generator = new BaseRootStoreGenerator();
    generator.createUserWithAccount();
    const rootStore = generator.rootStore;

    const authAdapter = convertToMemoryAdapter<AuthAdapter>(
        rootStore.authService
    );

    if (options.loginError) {
        authAdapter.setLoginError(options.loginError);
    }

    const loginMock = jest.fn();
    authAdapter.setLoginCallback(loginMock);

    const navigationMock = mockUseNavigation();

    const ui = getRenderWrapper({
        rootStore,
        providerProps: {
            router: { initialEntries: ['/login'] },
            modal: true,
            toast: true
        }
    })(<LoginPage />);

    return {
        driver: new LoginDriver(ui),
        loginMock,
        navigationMock,
        authAdapter,
        rootStore
    };
}
```

### Driver: `login.driver.ts`

```typescript
import { BaseDriver } from '~/common/base.driver';
import i18n, { NAMESPACES } from '~/i18n';

export class LoginDriver extends BaseDriver {
    t = i18n.getFixedT('en', NAMESPACES.LOGIN);

    // Query Properties
    get emailInput() {
        return this.ui.getByTestId('login-email--input');
    }

    get passwordInput() {
        return this.ui.getByTestId('login-password--input');
    }

    get loginButton() {
        return this.ui.getByTestId('login-submit--button');
    }

    get expiredPasswordModal() {
        return this.ui.queryByTestId('expired-password-modal--container');
    }

    // Interaction Methods
    async enterEmail(email: string) {
        return this.type(this.emailInput, email);
    }

    async enterPassword(password: string) {
        return this.type(this.passwordInput, password);
    }

    async submitLoginForm() {
        return this.click(this.loginButton);
    }

    // Assertion Helpers
    async checkTextShown(text: string) {
        return this.ui.findByText(text);
    }
}
```

## Example 2: Calendar Page with Multiple Drivers

Complex page with sidebar and toolbar composition.

### Harness: `CalendarPage.harness.tsx`

```typescript
import MockDate from 'mockdate';
import { BaseRootStoreGenerator } from '~/utils/tests/base-root-store-generator';
import { getRenderWrapper } from '~/utils/test-renderer.utils';
import { convertToMemoryAdapter } from '~/testing/kits-infra/memory-adapter';
import { mockUseNavigation } from '~/utils/tests/navigationMock';
import { CalendarPageDriver } from './calendar-page.driver';
import { CalendarSidebarDriver } from './calendar-sidebar.driver';
import { aCalendarProject, calendarItemData } from '~/utils/builders/common.builders';

jest.mock('~/apps/main/App/hooks/useStateParams');
import { setMockStateParams } from '~/apps/main/App/hooks/useStateParams';

export interface CalendarPageHarnessProps {
    doesCalendarProviderExist?: boolean;
    calendarProvideType?: string;
    isVendor?: boolean;
    isNylasAllowed?: boolean;
    calendarItemProps?: Partial<CalendarItemProps>;
    injectorProps?: Record<string, any>;
}

export const createCalendarPageHarness = async ({
    doesCalendarProviderExist = true,
    calendarProvideType = 'GoogleCalendarProvider',
    isVendor = true,
    isNylasAllowed = true,
    calendarItemProps = {},
    injectorProps = {}
}: CalendarPageHarnessProps = {}) => {
    // Set mock date for consistent testing
    MockDate.set('Jun 11, 2024 10:00:00');

    // Setup state params mock
    const extractedStateParams = injectorProps.$stateParams ?? {};
    setMockStateParams(extractedStateParams);

    // Create root store with user/company
    const generator = new BaseRootStoreGenerator();
    generator.createUserWithAccount({
        userProps: {
            system_user_type: isVendor ? 'vendor' : 'client',
            nylas_calendar_feature_allowed: isNylasAllowed
        }
    });
    generator.createCompany();
    const rootStore = generator.rootStore;
    const userId = rootStore.userStore.currUser._id;

    // Convert services to memory adapters
    const usersMemoryAdapter = convertToMemoryAdapter<UserAdapter>(
        rootStore.globalContext.userService
    );

    // Set up calendar providers
    if (doesCalendarProviderExist) {
        usersMemoryAdapter.setCalendarProviders(userId, [{
            provider_name: calendarProvideType,
            provider_email: 'user@example.com'
        }]);
    }

    // Create calendar items
    const calendarItem = await usersMemoryAdapter.createCalendarItem({
        userId,
        ...calendarItemProps
    });
    usersMemoryAdapter.setCalendarProjects(userId, [aCalendarProject()]);

    // Mock navigation
    const navigationMock = mockUseNavigation();

    // Render with all providers
    const ui = getRenderWrapper({
        rootStore,
        providerProps: {
            router: { initialEntries: ['/calendar'] },
            modal: true,
            dialog: true,
            queryParam: true,
            injector: injectorProps,
            statsig: true
        }
    })(
        <CalendarProviderWrapper>
            <CalendarPage />
        </CalendarProviderWrapper>
    );

    return {
        driver: new CalendarPageDriver(ui),
        sidebarDriver: new CalendarSidebarDriver(ui),
        history: ui.history,
        usersMemoryAdapter,
        userId,
        navigationMock,
        calendarItem
    };
};

// Cleanup helper
afterEach(() => {
    MockDate.reset();
});
```

### Driver with Composition: `calendar-page.driver.ts`

```typescript
import { BaseDriver } from '~/common/base.driver';
import { CalendarToolbarDriver } from './calendar-toolbar.driver';
import i18n, { NAMESPACES } from '~/i18n';

export class CalendarPageDriver extends BaseDriver {
    t = i18n.getFixedT('en', NAMESPACES.CALENDAR);
    calendarToolbarDriver: CalendarToolbarDriver;

    constructor(ui: RenderResult) {
        super(ui);
        this.calendarToolbarDriver = new CalendarToolbarDriver(this.ui);
    }

    // Query Properties
    get container() {
        return this.ui.getByTestId('calendar-page--container');
    }

    get calendarTitle() {
        return this.ui.getByTestId('calendar-title--text');
    }

    getCalendarTitle() {
        return this.calendarTitle;
    }

    getEventDate() {
        return this.ui.getByTestId('calendar-event-date--text');
    }

    // Navigation
    async goToNextMonth() {
        return this.calendarToolbarDriver.clickNextMonth();
    }

    async goToPreviousMonth() {
        return this.calendarToolbarDriver.clickPreviousMonth();
    }
}
```

## Example 3: Bank Settings with BaseItemDriver

Using BaseItemDriver for element-level interactions.

### Driver: `bank-settings.driver.ts`

```typescript
import { BaseDriver, BaseItemDriver } from '~/common/base.driver';
import i18n, { NAMESPACES } from '~/i18n';

export class BankSettingsDriver extends BaseDriver {
    t = i18n.getFixedT('en', NAMESPACES.BANK_SETTINGS);

    // BaseItemDriver composition
    editButton = new BaseItemDriver({
        getElement: () => this.ui.getByTestId('bank-settings-edit--button'),
        queryElement: () => this.ui.queryByTestId('bank-settings-edit--button'),
        findElement: () => this.ui.findByTestId('bank-settings-edit--button')
    });

    accountNumberInput = new BaseItemDriver({
        getElement: () => this.ui.getByTestId('bank-settings-account-number--input'),
        queryElement: () => this.ui.queryByTestId('bank-settings-account-number--input')
    });

    saveButton = new BaseItemDriver({
        getElement: () => this.ui.getByTestId('bank-settings-save--button'),
        queryElement: () => this.ui.queryByTestId('bank-settings-save--button')
    });

    // Collection handling
    get ownerCards() {
        return this.ui
            .queryAllByTestId(/bank-owner-card--item/)
            .map(element => new OwnerCardDriver({ getElement: () => element }));
    }

    // Interaction Methods
    async clickEdit() {
        return this.editButton.click();
    }

    async enterAccountNumber(number: string) {
        return this.accountNumberInput.type(number);
    }

    async save() {
        return this.saveButton.click();
    }

    // Assertions
    checkEmptyStateNotRendered() {
        expect(this.ui.queryByTestId('bank-settings-empty--container')).not.toBeInTheDocument();
    }
}

class OwnerCardDriver extends BaseItemDriver {
    get nameText() {
        return this.ui.getByTestId('owner-name--text');
    }

    get percentageText() {
        return this.ui.getByTestId('owner-percentage--text');
    }

    getName() {
        return this.nameText.textContent;
    }

    getPercentage() {
        return this.percentageText.textContent;
    }
}
```

### Test: `BankSettings.acceptance.test.tsx`

```typescript
import { createBankSettingsPageHarness } from './BankSettings.harness';
import { aStripeBankAccount, aStripeBankAccountOwner } from '~/utils/builders/bank.data';

describe('Bank Settings', () => {
    it('renders bank account with owners', async () => {
        const owners = [
            aStripeBankAccountOwner({ ownership_percentage: 30 }),
            aStripeBankAccountOwner({ ownership_percentage: 70 })
        ];
        const { driver } = createBankSettingsPageHarness({
            bankAccount: aStripeBankAccount(),
            owners
        });

        driver.checkEmptyStateNotRendered();
        expect(driver.ui.getAllByText('edit-owner-info').length).toEqual(2);
        expect(driver.ownerCards.length).toEqual(2);
        expect(driver.ownerCards[0].getPercentage()).toContain('30%');
    });

    it('allows editing account information', async () => {
        const { driver, adapter } = createBankSettingsPageHarness({
            bankAccount: aStripeBankAccount()
        });

        await driver.clickEdit();
        await driver.enterAccountNumber('123456789');
        await driver.save();

        expect(adapter.wasRequestMadeTo('/api/bank-account')).toBe(true);
    });
});
```

## Example 4: Dropdown and Form Drivers

Testing complex form interactions.

### Driver: `feature-form.driver.ts`

```typescript
import { BaseDriver } from '~/common/base.driver';
import { DropdownDriver, DatepickerDriver } from '~/common/form.driver';
import i18n, { NAMESPACES } from '~/i18n';

export class FeatureFormDriver extends BaseDriver {
    t = i18n.getFixedT('en', NAMESPACES.FEATURE);

    // Dropdown with portal
    categoryDropdown = new DropdownDriver({
        getElement: () => this.ui.getByTestId('feature-category--dropdown'),
        portalToBody: true,
        isAsync: false
    });

    // Async dropdown (loads options)
    userDropdown = new DropdownDriver({
        getElement: () => this.ui.getByTestId('feature-user--dropdown'),
        portalToBody: true,
        isAsync: true
    });

    // Datepicker
    startDatePicker = new DatepickerDriver({
        getElement: () => this.ui.getByTestId('feature-start-date--datepicker')
    });

    // Interaction Methods
    async selectCategory(category: string) {
        return this.categoryDropdown.select(category);
    }

    async selectUser(userName: string) {
        return this.userDropdown.select(userName);
    }

    async selectStartDate(date: Date) {
        await this.startDatePicker.click();
        return this.startDatePicker.selectDate(date);
    }

    // Assertions
    expectStartDate(date: Date) {
        this.startDatePicker.expectValue(date);
    }
}
```

## Example 5: Hook Testing Harness

Testing custom hooks with wrapper pattern.

### Harness: `useFeatureHook.harness.ts`

```typescript
import { BaseRootStoreGenerator } from '~/utils/tests/base-root-store-generator';
import { convertToMemoryAdapter } from '~/testing/kits-infra/memory-adapter';
import { renderHookWrapper } from '~/utils/test-renderer.utils';

interface HookHarnessOptions {
    mockData?: DataType[];
    initialState?: Partial<StateType>;
}

export function createFeatureHookHarness({
    mockData = [],
    initialState = {}
}: HookHarnessOptions = {}) {
    const generator = new BaseRootStoreGenerator();
    generator.createCompany();
    generator.createUserWithAccount();

    const { rootStore } = generator;
    const adapter = convertToMemoryAdapter<FeatureAdapter>(
        rootStore.featureService
    );

    adapter.setData(mockData);

    const wrapper = renderHookWrapper(rootStore, {
        injector: true,
        queryClient: true
    });

    return {
        adapter,
        wrapper,
        rootStore
    };
}
```

### Test: `useFeatureHook.acceptance.test.ts`

```typescript
import { renderHook, act } from '@testing-library/react';
import { createFeatureHookHarness } from './useFeatureHook.harness';
import { useFeatureHook } from './useFeatureHook';
import { aDataItem } from '~/utils/builders/feature.data';

describe('useFeatureHook', () => {
    it('should fetch data on mount', async () => {
        const mockData = [aDataItem(), aDataItem()];
        const { wrapper } = createFeatureHookHarness({ mockData });

        const { result } = renderHook(
            () => useFeatureHook(),
            { wrapper }
        );

        await waitFor(() => {
            expect(result.current.data).toHaveLength(2);
        });
    });

    it('should create new item', async () => {
        const { adapter, wrapper } = createFeatureHookHarness();

        const { result } = renderHook(
            () => useFeatureHook(),
            { wrapper }
        );

        await act(async () => {
            await result.current.createItem({
                name: 'New Item',
                type: 'default'
            });
        });

        expect(adapter.wasRequestMadeTo('/api/items')).toBe(true);
        expect(result.current.data).toHaveLength(1);
    });

    it('should handle errors', async () => {
        const { adapter, wrapper } = createFeatureHookHarness();
        adapter.setError('/api/items', { message: 'Server Error' });

        const { result } = renderHook(
            () => useFeatureHook(),
            { wrapper }
        );

        await waitFor(() => {
            expect(result.current.error).toBeDefined();
        });
        expect(result.current.error.message).toBe('Server Error');
    });
});
```

## Example 6: Data Builders

Creating realistic test data.

### Builder File: `feature.data.ts`

```typescript
import { faker } from '@faker-js/faker';
import { builderFor } from 'ts-byob';

// Simple function pattern
export function aTeamMember(overrides?: Partial<ITeamMember>) {
    const fullName = `${faker.person.firstName()} ${faker.person.lastName()}`;
    return {
        _id: faker.string.uuid(),
        full_name: fullName,
        profile_image: imageData(),
        email: faker.internet.email(),
        system_user_type: 'vendor',
        ...overrides
    } satisfies ITeamMember;
}

// ts-byob builder pattern
export const anImage = builderFor<IImage>(() => {
    const id = faker.string.uuid();
    return {
        _id: id,
        url: faker.internet.url(),
        width: faker.number.int({ min: 100, max: 1920 }),
        height: faker.number.int({ min: 100, max: 1080 })
    };
});

// Factory for multiple items
export function createDataItems(
    count: number,
    options?: { status?: string }
) {
    return Array.from({ length: count }, () =>
        aDataItem({ status: options?.status ?? 'active' })
    );
}

// Related data builder
export function createWorkspaceWithMembers({
    companyId,
    memberCount = 2
}: {
    companyId: string;
    memberCount?: number;
}) {
    const workspace = aWorkspace({ company_id: companyId });
    const members = Array.from({ length: memberCount }, () =>
        aWorkspaceMember({ workspace_id: workspace._id })
    );

    return { workspace, members };
}
```

### Usage in Test

```typescript
import { aTeamMember, anImage, createDataItems } from '~/utils/builders/feature.data';

it('renders with generated data', async () => {
    const teamMember = aTeamMember({ role: 'admin' });
    const image = anImage({ width: 800, height: 600 });
    const items = createDataItems(5, { status: 'pending' });

    const { driver } = createFeatureHarness({
        teamMember,
        image,
        items
    });

    expect(driver.getItemCount()).toBe(5);
});
```