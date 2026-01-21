# Analytics Implementation Checklist

Use this checklist when adding analytics to a feature to ensure complete and correct implementation.

## Pre-Implementation

- [ ] **Identify events to track**: List all user interactions that need tracking
  - Page/component loads
  - Button clicks and CTAs
  - Form submissions
  - Filter/sort changes
  - Error states
  - Success states

- [ ] **Define event names**: Follow naming conventions
  - Lowercase with spaces
  - Pattern: `[action] [subject] [context]`
  - Descriptive but concise

- [ ] **Plan properties**: Determine required properties for each event
  - `source` - Always required
  - `secondary_source` - If applicable
  - `action` - For distinguishing event types
  - Feature-specific properties

## Implementation

### Analytics Hook

- [ ] **Create feature analytics hook** at `src/apps/main/[Feature]/hooks/use[Feature]Analytics.ts`
- [ ] **Import useAnalytics** from `~/common/useAnalytics`
- [ ] **Memoize common properties** with `useMemo`
- [ ] **Create semantic tracking functions** with `useCallback`
- [ ] **Include source in all events**
- [ ] **Export all tracking functions**

### Component Integration

- [ ] **Import feature analytics hook** (not useAnalytics directly)
- [ ] **Destructure tracking functions** from hook
- [ ] **Call tracking functions** at appropriate interaction points
- [ ] **Pass required parameters** to tracking functions

### Code Quality

- [ ] **Use TypeScript types** for event names and properties
- [ ] **Use constant maps** for enum-to-event mappings
- [ ] **Avoid hardcoding** event names in components
- [ ] **Use consistent naming** for tracking functions

## Event Properties

### Required Properties

- [ ] `source` - Feature identifier (e.g., `'calendar'`, `'workspace'`)

### Conditional Properties

- [ ] `secondary_source` - Sub-context when needed
- [ ] `action` - Event type (click, success, error, loaded)
- [ ] `error_code` or `error_type` - For error events
- [ ] Relevant IDs (file_id, workspace_id, item_id)

### Property Conventions

- [ ] Use snake_case for property names
- [ ] Use lowercase for string values
- [ ] Use numbers for counts and indices
- [ ] Use comma-separated strings for arrays (e.g., `file_types.join(',')`)

## Event Types Coverage

For each feature, ensure coverage of:

- [ ] **Load events**: Component/page loaded (`trackLoaded`)
- [ ] **Click events**: User interactions (`trackClick`)
- [ ] **Success events**: Successful operations (`action: 'success'`)
- [ ] **Error events**: Failed operations (`action: 'error'`)
- [ ] **Cancel events**: User cancellations (`action: 'cancel'`)

## Testing

- [ ] **Verify events fire** in browser dev tools (Network tab, filter by Segment)
- [ ] **Check event properties** are correct and complete
- [ ] **Test all interaction paths** that should trigger events
- [ ] **Verify error tracking** by triggering error states

## Documentation

- [ ] **Comment complex tracking logic** if not self-explanatory
- [ ] **Update feature documentation** if significant analytics added
- [ ] **Document event names** in constants file if multiple events

## Common Mistakes to Avoid

- [ ] **Not memoizing** common properties (causes unnecessary re-renders)
- [ ] **Importing useAnalytics directly** in components (use feature hook)
- [ ] **Forgetting source property** (makes events hard to filter)
- [ ] **Not tracking errors** (only tracking happy path)
- [ ] **Inconsistent event names** (mixing formats)
- [ ] **Missing action property** (hard to distinguish event types)

## Final Review

Before merging:

- [ ] All planned events are implemented
- [ ] Event names follow conventions
- [ ] All events have `source` property
- [ ] Error states are tracked
- [ ] Success states are tracked
- [ ] Analytics hook is properly memoized
- [ ] No direct useAnalytics imports in components
- [ ] Events fire correctly when tested

## Quick Reference: File Locations

| File Type | Location |
|-----------|----------|
| Feature analytics hook | `src/apps/main/[Feature]/hooks/use[Feature]Analytics.ts` |
| Event constants | `src/apps/main/[Feature]/constants/analytics.consts.ts` |
| Core analytics service | `src/services/analytics/analytics.service.ts` |
| useAnalytics hook | `src/common/useAnalytics.tsx` |
| Analytics types | `src/services/analytics/analytics.types.ts` |