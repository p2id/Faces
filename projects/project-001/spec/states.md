# Component Inventory and States

| Component | States |
|---|---|
| Navigation | default, active, hover, focus-visible, expanded, collapsed, disabled |
| Page header | default, loading, error, compact |
| Button | default, hover, active, focus-visible, disabled, loading, destructive |
| Icon button | default, hover, active, focus-visible, disabled, loading |
| Text input | empty, filled, hover, focus, focus-visible, invalid, valid, disabled, readonly |
| Search field | empty, filled, focused, filtering, no-results, invalid, disabled |
| Select | closed, open, selected, hover, focus-visible, invalid, disabled |
| Checkbox | unchecked, checked, indeterminate, focus-visible, disabled |
| Radio group | unselected, selected, focus-visible, invalid, disabled |
| Tabs | inactive, active, hover, focus-visible, disabled |
| Filter chip | available, selected, removable, hover, focus-visible, disabled |
| Card | default, hover, selected, focus-visible, disabled, loading |
| Table/list row | default, hover, selected, focus-visible, loading, empty |
| Badge/status | neutral, positive, caution, negative, informational |
| Tooltip | hidden, visible, delayed, dismissed |
| Menu/popover | closed, opening, open, item-hover, item-focused, empty, error |
| Dialog | closed, opening, open, submitting, success, error |
| Toast/banner | hidden, info, success, caution, error, dismissing |
| Pagination | default, previous-disabled, next-disabled, loading |
| Skeleton | visible, resolved, failed |
| Empty state | visible, action-available, compact |
| Error state | visible, retrying, resolved |
| Progress | not-started, active, complete, failed, paused |

- Loading preserves layout and exposes progress semantics.
- Errors explain the issue and offer recovery when possible.
- Disabled controls remain perceivable and non-operable.
- Focus-visible is distinct from hover and never removed.
- Status is not conveyed by color alone.