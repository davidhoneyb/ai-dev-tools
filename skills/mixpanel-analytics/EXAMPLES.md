# Analytics Examples

Real examples from the HoneyBook codebase demonstrating analytics implementation.

## Example 1: Calendar Analytics Hook

**File:** `src/apps/main/Calendar/hooks/useCalendarAnalytics.ts`

```typescript
import { useCallback, useMemo } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

const CHANGE_VIEW_TYPE_FILTER_MAP = {
    day: 'day',
    week: 'week',
    month: 'month'
} as const;

const POPOVER_ACTION_TYPE_TO_TRACK_EVENT_MAP = {
    create_meeting: 'create meeting calendar popover',
    edit_event: 'edit event details',
    create_project: 'create project from calendar'
} as const;

export const useCalendarAnalytics = () => {
    const { track, trackClick } = useAnalytics();

    const trackToolbarChangeView = useCallback((value: keyof typeof CHANGE_VIEW_TYPE_FILTER_MAP) => {
        track('calendar toolbar change view', {
            filter: CHANGE_VIEW_TYPE_FILTER_MAP[value]
        });
    }, [track]);

    const trackToolbarToday = useCallback(() => {
        track('calendar toolbar today');
    }, [track]);

    const trackPopoverActionClick = useCallback((action: keyof typeof POPOVER_ACTION_TYPE_TO_TRACK_EVENT_MAP) => {
        trackClick(POPOVER_ACTION_TYPE_TO_TRACK_EVENT_MAP[action], {
            source: 'calendar_popover',
            secondary_source: 'calendar'
        });
    }, [trackClick]);

    const trackCalendarEventLink = useCallback((linkType: 'google' | 'outlook' | 'ical') => {
        track('calendar event link', {
            source: 'calendar',
            link_type: linkType
        });
    }, [track]);

    return {
        trackToolbarChangeView,
        trackToolbarToday,
        trackPopoverActionClick,
        trackCalendarEventLink
    };
};
```

## Example 2: Files Hub Analytics

**File:** `src/apps/main/FilesHub/useAnalyticsFilesHub.ts`

```typescript
import { useCallback, useMemo } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

interface UseAnalyticsFilesHubProps {
    tableItemType: string;
    tableType: string;
}

export const useAnalyticsFilesHub = ({ tableItemType, tableType }: UseAnalyticsFilesHubProps) => {
    const { track } = useAnalytics();

    const commonProperties = useMemo(() => ({
        tableItemType,
        tableType,
        source: 'files_hub'
    }), [tableItemType, tableType]);

    const trackFilesHub = useCallback((analyticEvent: string, eventProperties = {}) => {
        track(analyticEvent, {
            ...commonProperties,
            ...eventProperties
        });
    }, [commonProperties, track]);

    const trackFileSelected = useCallback((fileId: string, fileType: string) => {
        trackFilesHub('files hub file selected', {
            file_id: fileId,
            file_type: fileType
        });
    }, [trackFilesHub]);

    const trackDownload = useCallback((fileCount: number) => {
        trackFilesHub('files hub download', {
            action: 'success',
            file_count: fileCount
        });
    }, [trackFilesHub]);

    return { trackFilesHub, trackFileSelected, trackDownload };
};
```

## Example 3: Upload Analytics

**File:** `src/apps/main/Workspace/SubHeader/UploadInWorkspace/useUploadInWorkspaceAnalytics.ts`

```typescript
import { useCallback } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

export const useUploadInWorkspaceAnalytics = (workspaceId: string) => {
    const { track } = useAnalytics();

    const trackFilesUploaded = useCallback((filesUploaded: number, fileTypes: string[]) => {
        track('workspace attachments uploaded', {
            source: 'workspace',
            workspace_id: workspaceId,
            filesUploaded,
            file_types: fileTypes.join(','),
            action: 'success'
        });
    }, [track, workspaceId]);

    const trackUploadStarted = useCallback((fileCount: number) => {
        track('workspace upload started', {
            source: 'workspace',
            workspace_id: workspaceId,
            file_count: fileCount
        });
    }, [track, workspaceId]);

    const trackUploadError = useCallback((errorType: string) => {
        track('workspace upload failed', {
            source: 'workspace',
            workspace_id: workspaceId,
            error_type: errorType,
            action: 'error'
        });
    }, [track, workspaceId]);

    return { trackFilesUploaded, trackUploadStarted, trackUploadError };
};
```

## Example 4: OneHome Card Analytics

**File:** `src/apps/main/OneHome/hooks/useOneHomeAnalytics.ts`

```typescript
import { useCallback, useMemo } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

interface CardTrackingOptions {
    cardType: string;
    cardState: 'full' | 'empty' | 'loading';
}

export const useOneHomeAnalytics = () => {
    const { track, trackClick, trackLoaded } = useAnalytics();

    const trackCardLoaded = useCallback((options: CardTrackingOptions) => {
        trackLoaded('one home card loaded', {
            source: 'one-home',
            card_type: options.cardType,
            card_state: options.cardState
        });
    }, [trackLoaded]);

    const trackCardAction = useCallback((cardType: string, actionType: string) => {
        trackClick('one home card action', {
            source: 'one-home',
            card_type: cardType,
            action_type: actionType
        });
    }, [trackClick]);

    const trackCardCTAClick = useCallback((cardType: string) => {
        trackClick('one home card cta clicked', {
            source: 'one-home',
            card_type: cardType
        });
    }, [trackClick]);

    const trackPageLoaded = useCallback((cardCount: number) => {
        trackLoaded('one home page loaded', {
            source: 'one-home',
            card_count: cardCount
        });
    }, [trackLoaded]);

    return {
        trackCardLoaded,
        trackCardAction,
        trackCardCTAClick,
        trackPageLoaded
    };
};
```

## Example 5: Lead Source Widget Analytics

**File:** `src/apps/main/Workspace/SidebarTools/LeadSource/useLeadSourcesWidgetAnalytics.ts`

```typescript
import { useCallback } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

export const useLeadSourcesWidgetAnalytics = () => {
    const { track, trackClick } = useAnalytics();

    const trackLeadSourceChanged = useCallback((
        previousSource: string | null,
        newSource: string,
        workspaceId: string
    ) => {
        track('lead source changed', {
            source: 'workspace_sidebar',
            workspace_id: workspaceId,
            previous_lead_source: previousSource,
            new_lead_source: newSource,
            action: 'success'
        });
    }, [track]);

    const trackDropdownOpened = useCallback(() => {
        trackClick('lead source dropdown opened', {
            source: 'workspace_sidebar'
        });
    }, [trackClick]);

    return { trackLeadSourceChanged, trackDropdownOpened };
};
```

## Example 6: PicTime Gallery Analytics

**File:** `src/apps/main/Workspace/SidebarTools/PicTime/hooks/usePicTimeTracking.ts`

```typescript
import { useCallback } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

interface UsePicTimeTrackingProps {
    workspaceId: string;
    galleryId?: string;
}

export const usePicTimeTracking = ({ workspaceId, galleryId }: UsePicTimeTrackingProps) => {
    const { track, trackClick } = useAnalytics();

    const commonProperties = {
        source: 'pictime',
        workspace_id: workspaceId,
        gallery_id: galleryId
    };

    const trackGalleryViewed = useCallback(() => {
        track('pictime gallery viewed', {
            ...commonProperties,
            action: 'loaded'
        });
    }, [track, commonProperties]);

    const trackPhotoSelected = useCallback((photoId: string, photoIndex: number) => {
        trackClick('pictime photo selected', {
            ...commonProperties,
            photo_id: photoId,
            photo_index: photoIndex
        });
    }, [trackClick, commonProperties]);

    const trackGalleryShared = useCallback((shareMethod: 'link' | 'email') => {
        track('pictime gallery shared', {
            ...commonProperties,
            share_method: shareMethod,
            action: 'success'
        });
    }, [track, commonProperties]);

    const trackConnectionError = useCallback((errorCode: string) => {
        track('pictime connection error', {
            ...commonProperties,
            error_code: errorCode,
            action: 'error'
        });
    }, [track, commonProperties]);

    return {
        trackGalleryViewed,
        trackPhotoSelected,
        trackGalleryShared,
        trackConnectionError
    };
};
```

## Example 7: Process Mapping Analytics

**File:** `src/apps/main/ProcessMapping/hooks/useProcessMappingAnalytics.ts`

```typescript
import { useCallback, useMemo } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

interface UseProcessMappingAnalyticsProps {
    processMapId: string;
    variant: 'v1' | 'v2';
}

export const useProcessMappingAnalytics = ({ processMapId, variant }: UseProcessMappingAnalyticsProps) => {
    const { track, trackClick, trackLoaded } = useAnalytics();

    const commonProperties = useMemo(() => ({
        source: 'process_mapping',
        process_map_id: processMapId,
        process_mapping_variant: variant
    }), [processMapId, variant]);

    const trackHubLoaded = useCallback(() => {
        trackLoaded('process mapping hub loaded', commonProperties);
    }, [trackLoaded, commonProperties]);

    const trackStepAdded = useCallback((stepType: string, stepPosition: number) => {
        track('process mapping step added', {
            ...commonProperties,
            step_type: stepType,
            step_position: stepPosition,
            action: 'success'
        });
    }, [track, commonProperties]);

    const trackStepMoved = useCallback((fromPosition: number, toPosition: number) => {
        track('process mapping step moved', {
            ...commonProperties,
            from_position: fromPosition,
            to_position: toPosition
        });
    }, [track, commonProperties]);

    const trackStepDeleted = useCallback((stepType: string) => {
        track('process mapping step deleted', {
            ...commonProperties,
            step_type: stepType,
            action: 'delete'
        });
    }, [track, commonProperties]);

    return {
        trackHubLoaded,
        trackStepAdded,
        trackStepMoved,
        trackStepDeleted
    };
};
```

## Example 8: Referrals Analytics

**File:** `src/components/Referral/components/ReferralsPage/useReferralsAnalytics.ts`

```typescript
import { useCallback } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

// Event name constants
const REFERRAL_EVENTS = {
    PAGE_VIEW: 'referrals',
    LINK_SHARED: 'referral link shared',
    REMINDER_SENT: 'send referral reminder',
    INVITE_USERS: 'invite users',
    SUGGESTIONS_VIEWED: 'referral suggestions'
} as const;

export const useReferralsAnalytics = () => {
    const { track, trackClick, trackLoaded } = useAnalytics();

    const trackPageView = useCallback(() => {
        trackLoaded(REFERRAL_EVENTS.PAGE_VIEW, {
            source: 'referrals'
        });
    }, [trackLoaded]);

    const trackLinkShared = useCallback((shareMethod: 'copy' | 'email' | 'social') => {
        trackClick(REFERRAL_EVENTS.LINK_SHARED, {
            source: 'referrals',
            share_method: shareMethod
        });
    }, [trackClick]);

    const trackReminderSent = useCallback((referralId: string) => {
        track(REFERRAL_EVENTS.REMINDER_SENT, {
            source: 'referrals',
            referral_id: referralId,
            action: 'success'
        });
    }, [track]);

    const trackInviteUsers = useCallback((userCount: number, inviteMethod: string) => {
        track(REFERRAL_EVENTS.INVITE_USERS, {
            source: 'referrals',
            user_count: userCount,
            invite_method: inviteMethod,
            action: 'success'
        });
    }, [track]);

    return {
        trackPageView,
        trackLinkShared,
        trackReminderSent,
        trackInviteUsers
    };
};
```

## Example 9: Using Analytics in a Component

**File:** `src/apps/main/Calendar/components/CalendarToolbar.tsx`

```typescript
import React from 'react';
import { observer } from 'mobx-react';
import { useCalendarAnalytics } from '../hooks/useCalendarAnalytics';

export const CalendarToolbar = observer(() => {
    const { trackToolbarChangeView, trackToolbarToday } = useCalendarAnalytics();

    const handleViewChange = (newView: 'day' | 'week' | 'month') => {
        trackToolbarChangeView(newView);
        // ... rest of view change logic
    };

    const handleTodayClick = () => {
        trackToolbarToday();
        // ... rest of today click logic
    };

    return (
        <div>
            <button onClick={handleTodayClick}>Today</button>
            <button onClick={() => handleViewChange('day')}>Day</button>
            <button onClick={() => handleViewChange('week')}>Week</button>
            <button onClick={() => handleViewChange('month')}>Month</button>
        </div>
    );
});
```

## Example 10: Analytics Constants File

**File:** `src/apps/main/ImportPDF/constants/analytics.consts.ts`

```typescript
// Define event names as constants for consistency
export const PDF_IMPORT_EVENTS = {
    BROWSE_FILE: 'pdf import upload file',
    SELECT_FILE: 'pdf import select file',
    OPEN_MODAL: 'import pdf',
    HELP_CENTER: 'file import hc article',
    IMPORT_SUCCESS: 'pdf import success',
    IMPORT_ERROR: 'pdf import error'
} as const;

export type PDFImportEvent = typeof PDF_IMPORT_EVENTS[keyof typeof PDF_IMPORT_EVENTS];
```

Then use in the analytics hook:

```typescript
import { PDF_IMPORT_EVENTS } from '../constants/analytics.consts';

export const usePDFImportAnalytics = () => {
    const { track, trackClick } = useAnalytics();

    const trackBrowseFile = useCallback(() => {
        trackClick(PDF_IMPORT_EVENTS.BROWSE_FILE, { source: 'pdf_import' });
    }, [trackClick]);

    // ...
};
```