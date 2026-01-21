# Analytics Patterns

Common patterns for implementing analytics in HoneyBook React features.

## Pattern 1: Feature Analytics Hook

The standard pattern for any feature requiring analytics.

```typescript
// src/apps/main/[Feature]/hooks/use[Feature]Analytics.ts

import { useCallback, useMemo } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

export const useMyFeatureAnalytics = () => {
    const { track, trackClick, trackLoaded } = useAnalytics();

    // Memoize properties that don't change
    const commonProperties = useMemo(() => ({
        source: 'my_feature'
    }), []);

    // Create semantic tracking functions
    const trackItemSelected = useCallback((itemId: string, itemType: string) => {
        trackClick('my feature item selected', {
            ...commonProperties,
            item_id: itemId,
            item_type: itemType
        });
    }, [trackClick, commonProperties]);

    const trackPageLoaded = useCallback((pageSection: string) => {
        trackLoaded('my feature page loaded', {
            ...commonProperties,
            page_section: pageSection
        });
    }, [trackLoaded, commonProperties]);

    const trackError = useCallback((errorType: string, errorMessage: string) => {
        track('my feature error', {
            ...commonProperties,
            action: 'error',
            error_type: errorType,
            error_message: errorMessage
        });
    }, [track, commonProperties]);

    return {
        trackItemSelected,
        trackPageLoaded,
        trackError
    };
};
```

## Pattern 2: Dynamic Common Properties

When common properties depend on component state or props.

```typescript
export const useFilesHubAnalytics = (tableType: string, tableItemType: string) => {
    const { track } = useAnalytics();

    // Properties derived from hook arguments
    const commonProperties = useMemo(() => ({
        source: 'files_hub',
        table_type: tableType,
        table_item_type: tableItemType
    }), [tableType, tableItemType]);

    const trackFileAction = useCallback((action: string, fileId: string) => {
        track(`files hub ${action}`, {
            ...commonProperties,
            file_id: fileId
        });
    }, [track, commonProperties]);

    return { trackFileAction };
};
```

## Pattern 3: Action Map Pattern

Map enum values to event names for consistency.

```typescript
const ACTION_TO_EVENT_MAP = {
    create: 'item created',
    edit: 'item edited',
    delete: 'item deleted',
    duplicate: 'item duplicated'
} as const;

const POPOVER_ACTION_TO_EVENT_MAP = {
    create_meeting: 'create meeting calendar popover',
    edit_event: 'edit event details',
    delete_event: 'delete calendar event'
} as const;

export const useCalendarAnalytics = () => {
    const { track, trackClick } = useAnalytics();

    const trackPopoverAction = useCallback((action: keyof typeof POPOVER_ACTION_TO_EVENT_MAP) => {
        trackClick(POPOVER_ACTION_TO_EVENT_MAP[action], {
            source: 'calendar',
            secondary_source: 'calendar_popover'
        });
    }, [trackClick]);

    return { trackPopoverAction };
};
```

## Pattern 4: Filter/View Change Tracking

Track user filter and view changes.

```typescript
const VIEW_TYPE_TO_FILTER_MAP = {
    day: 'day',
    week: 'week',
    month: 'month',
    year: 'year'
} as const;

export const useToolbarAnalytics = () => {
    const { track } = useAnalytics();

    const trackViewChange = useCallback((viewType: keyof typeof VIEW_TYPE_TO_FILTER_MAP) => {
        track('toolbar change view', {
            source: 'calendar',
            filter: VIEW_TYPE_TO_FILTER_MAP[viewType]
        });
    }, [track]);

    const trackFilterToggle = useCallback((filterName: string, enabled: boolean) => {
        track('toggle filter', {
            source: 'calendar',
            filter_name: filterName,
            enabled
        });
    }, [track]);

    return { trackViewChange, trackFilterToggle };
};
```

## Pattern 5: Success/Error Pair

Always track both success and error states for async operations.

```typescript
export const useUploadAnalytics = () => {
    const { track } = useAnalytics();

    const trackUploadSuccess = useCallback((fileCount: number, fileTypes: string[]) => {
        track('files uploaded', {
            source: 'workspace',
            action: 'success',
            files_uploaded: fileCount,
            file_types: fileTypes.join(',')
        });
    }, [track]);

    const trackUploadError = useCallback((errorCode: string, fileName: string) => {
        track('file upload failed', {
            source: 'workspace',
            action: 'error',
            error_code: errorCode,
            file_name: fileName
        });
    }, [track]);

    return { trackUploadSuccess, trackUploadError };
};
```

## Pattern 6: Card/Widget Analytics

Track interactions within dashboard cards or widgets.

```typescript
interface CardAnalyticsOptions {
    cardType: string;
    cardState: 'full' | 'empty' | 'loading';
}

export const useCardAnalytics = ({ cardType, cardState }: CardAnalyticsOptions) => {
    const { trackClick } = useAnalytics();

    const commonProperties = useMemo(() => ({
        source: 'one-home',
        card_type: cardType,
        card_state: cardState
    }), [cardType, cardState]);

    const trackCardAction = useCallback((actionType: string) => {
        trackClick(`${cardType} card action`, {
            ...commonProperties,
            action_type: actionType
        });
    }, [trackClick, commonProperties, cardType]);

    const trackCardCTAClick = useCallback(() => {
        trackClick(`${cardType} card cta clicked`, commonProperties);
    }, [trackClick, commonProperties, cardType]);

    return { trackCardAction, trackCardCTAClick };
};
```

## Pattern 7: Form Analytics

Track form interactions and submissions.

```typescript
export const useFormAnalytics = (formName: string) => {
    const { track, trackClick } = useAnalytics();

    const commonProperties = useMemo(() => ({
        source: 'form',
        form_name: formName
    }), [formName]);

    const trackFieldInteraction = useCallback((fieldName: string, action: 'focus' | 'blur') => {
        track(`form field ${action}`, {
            ...commonProperties,
            field_name: fieldName,
            action
        });
    }, [track, commonProperties]);

    const trackFormSubmit = useCallback((success: boolean, errorFields?: string[]) => {
        track('form submitted', {
            ...commonProperties,
            action: success ? 'success' : 'error',
            error_fields: errorFields?.join(',')
        });
    }, [track, commonProperties]);

    const trackFormCancel = useCallback(() => {
        trackClick('form cancelled', {
            ...commonProperties,
            action: 'cancel'
        });
    }, [trackClick, commonProperties]);

    return { trackFieldInteraction, trackFormSubmit, trackFormCancel };
};
```

## Pattern 8: Modal Analytics

Track modal lifecycle events.

```typescript
export const useModalAnalytics = (modalName: string) => {
    const { track, trackClick } = useAnalytics();

    const trackModalOpened = useCallback((trigger: string) => {
        track(`${modalName} modal opened`, {
            source: modalName,
            action: 'loaded',
            trigger
        });
    }, [track, modalName]);

    const trackModalClosed = useCallback((closeMethod: 'button' | 'backdrop' | 'escape') => {
        track(`${modalName} modal closed`, {
            source: modalName,
            action: 'cancel',
            close_method: closeMethod
        });
    }, [track, modalName]);

    const trackModalAction = useCallback((actionName: string) => {
        trackClick(`${modalName} modal ${actionName}`, {
            source: modalName,
            action: 'click'
        });
    }, [trackClick, modalName]);

    return { trackModalOpened, trackModalClosed, trackModalAction };
};
```

## Pattern 9: List/Table Analytics

Track interactions with lists and tables.

```typescript
interface ListAnalyticsOptions {
    listType: string;
    source: string;
}

export const useListAnalytics = ({ listType, source }: ListAnalyticsOptions) => {
    const { track, trackClick } = useAnalytics();

    const commonProperties = useMemo(() => ({
        source,
        list_type: listType
    }), [source, listType]);

    const trackItemClick = useCallback((itemId: string, itemIndex: number) => {
        trackClick('list item clicked', {
            ...commonProperties,
            item_id: itemId,
            item_index: itemIndex
        });
    }, [trackClick, commonProperties]);

    const trackSort = useCallback((sortField: string, sortDirection: 'asc' | 'desc') => {
        track('list sorted', {
            ...commonProperties,
            sort_field: sortField,
            sort_direction: sortDirection
        });
    }, [track, commonProperties]);

    const trackPagination = useCallback((page: number, pageSize: number) => {
        track('list page changed', {
            ...commonProperties,
            page,
            page_size: pageSize
        });
    }, [track, commonProperties]);

    return { trackItemClick, trackSort, trackPagination };
};
```

## Pattern 10: A/B Test Tracking

Track events with experiment variants.

```typescript
export const useExperimentAnalytics = (experimentName: string, variant: string) => {
    const { track } = useAnalytics();

    const commonProperties = useMemo(() => ({
        experiment_name: experimentName,
        experiment_variant: variant
    }), [experimentName, variant]);

    const trackExperimentEvent = useCallback((eventName: string, additionalProps?: Record<string, unknown>) => {
        track(eventName, {
            ...commonProperties,
            ...additionalProps
        });
    }, [track, commonProperties]);

    return { trackExperimentEvent };
};
```