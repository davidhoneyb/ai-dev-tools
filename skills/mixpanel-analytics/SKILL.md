---
name: mixpanel-analytics
description: Implement Mixpanel analytics tracking for React features. Use when adding analytics, tracking events, creating analytics hooks, or when the user asks about tracking user interactions, clicks, page views, or conversions in React components.
---

# Mixpanel Analytics for HoneyBook React

Implement analytics event tracking following HoneyBook's established patterns and conventions.

## When This Skill Applies

- Adding analytics to a new React feature
- Creating feature-specific analytics hooks
- Tracking user interactions (clicks, page views, form submissions)
- Understanding existing analytics implementation
- Debugging analytics events
- Setting up session recording

## Core Principles

1. **Feature-Specific Hooks** - Always create a dedicated `use<Feature>Analytics` hook for each feature
2. **Memoize Common Properties** - Use `useMemo` for source and context properties to avoid recalculations
3. **Semantic Function Names** - Name tracking functions after the action (e.g., `trackButtonClick`, not `track`)
4. **Include Source Context** - Every event needs `source` and optionally `secondary_source` properties
5. **Use Action Types** - Distinguish between click, load, success, error, and other action types

## Quick Reference

### Basic Event Tracking

```typescript
import { useAnalytics } from '~/common/useAnalytics';

const MyComponent = observer(() => {
    const { track, trackClick, trackLoaded } = useAnalytics();

    // Generic event
    track('event name', { property: 'value' });

    // Click with auto-action
    trackClick('button clicked', { button_type: 'submit' });

    // Load event
    trackLoaded('page loaded', { page: 'dashboard' });
});
```

### Feature-Specific Hook Pattern

```typescript
// src/apps/main/MyFeature/hooks/useMyFeatureAnalytics.ts

import { useCallback, useMemo } from 'react';
import { useAnalytics } from '~/common/useAnalytics';

export const useMyFeatureAnalytics = () => {
    const { track, trackClick } = useAnalytics();

    const commonProperties = useMemo(() => ({
        source: 'my_feature',
        secondary_source: 'main_section'
    }), []);

    const trackButtonClick = useCallback((buttonType: string) => {
        trackClick('my feature button clicked', {
            ...commonProperties,
            button_type: buttonType
        });
    }, [trackClick, commonProperties]);

    const trackPageLoaded = useCallback(() => {
        track('my feature page loaded', {
            ...commonProperties,
            action: 'loaded'
        });
    }, [track, commonProperties]);

    return { trackButtonClick, trackPageLoaded };
};
```

## Reference Documentation

- [Patterns](PATTERNS.md) - Common analytics patterns and hook structures
- [Examples](EXAMPLES.md) - Real examples from the HoneyBook codebase
- [Checklist](CHECKLIST.md) - Verification steps for analytics implementation

## Event Naming Conventions

### Format

- **Lowercase with spaces**: `'calendar toolbar today'`
- **Descriptive but concise**: `'toggle pipeline stage filter'`
- **Action-based**: `'connect calendar'`, `'edit event details'`

### Pattern: [action] [subject] [context]

```
'toggle pipeline stage filter'
'calendar toolbar change view'
'workspace attachments uploaded'
```

## Standard Properties

### Auto-Added by AnalyticsService

| Property | Description |
|----------|-------------|
| `app_path` | Navigation context from AnalyticsBoundary |
| `hb_version` | App version |
| `platform` | Always 'react' |
| `user_id` | Current user ID |
| `company_id` | Current company ID |

### Required Custom Properties

| Property | When to Use |
|----------|-------------|
| `source` | Always - identifies feature origin |
| `action` | For distinguishing event types |
| `secondary_source` | For sub-context within a feature |

## Action Types

Use these action types for the `action` property:

```typescript
type TAnalyticsEventAction =
    | 'action'    // Generic action
    | 'click'     // User clicked something
    | 'blur'      // Input lost focus
    | 'success'   // Operation succeeded
    | 'load'      // Component/page loading
    | 'loaded'    // Component/page finished loading
    | 'error'     // Error occurred
    | 'confirm'   // User confirmed action
    | 'cancel'    // User cancelled action
    | 'scroll'    // Scroll event
    | 'preview'   // Preview shown
    | 'delete'    // Deletion event
    | 'duplicate' // Duplication event
```

## File Structure

When adding analytics to a feature:

```
src/apps/main/MyFeature/
├── hooks/
│   └── useMyFeatureAnalytics.ts  # Feature analytics hook
├── constants/
│   └── analytics.consts.ts       # Event name constants (optional)
└── components/
    └── MyComponent.tsx           # Uses the analytics hook
```

## Guidelines

### Do

- Create feature-specific analytics hooks
- Use `useMemo` for common properties
- Include `source` in every event
- Use semantic function names (`trackItemSelected` not `track`)
- Use constant maps for enums
- Track both success and error states

### Don't

- Import `useAnalytics` directly in components (use feature hooks)
- Hardcode event properties repeatedly
- Create generic tracking functions
- Forget to track error states
- Use `track()` without any properties

## AnalyticsBoundary Context

Wrap feature roots with AnalyticsBoundaryProvider for automatic app_path:

```tsx
import { AnalyticsBoundaryProvider } from '~/components/Analytics/AnalyticsBoundary.provider';

<AnalyticsBoundaryProvider value={{ name: 'my-feature', properties: {} }}>
    <MyFeatureComponent />
</AnalyticsBoundaryProvider>
```

Events inside will automatically have `app_path: 'my-feature'`.