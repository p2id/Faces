Component inventory:
- Page shell: default, loading, empty, error, compact.
- Header: default, sticky, scrolled, compact, action-disabled.
- Navigation: expanded, collapsed, current, focus-visible, disabled.
- Button: default, hover, pressed, focus-visible, disabled, loading, destructive.
- Icon button: default, hover, pressed, focus-visible, selected, disabled.
- Input: empty, filled, hover, focus-visible, invalid, disabled, read-only.
- Search field: empty, typing, populated, no-results, focus-visible, invalid, disabled.
- Select/filter: closed, open, selected, focus-visible, invalid, disabled.
- Tabs: default, current, hover, focus-visible, disabled.
- Badge/status: neutral, ready, review, archived, invalid.
- Card/row: default, hover, selected, focus-visible, disabled, loading.
- Table: loading, populated, empty, error, overflow.
- Pagination: default, current, boundary, disabled.
- Dialog: closed, opening, open, validation-error, submitting, success, closing.
- Notice/toast: info, success, warning, error, visible, dismissed.
- Skeleton: loading, complete, hidden.
- Tooltip: hidden, visible, focus-visible, unavailable.

State rules:
- Loading preserves dimensions and communicates progress.
- Disabled controls remain legible and non-interactive.
- Invalid states identify the affected control, issue, and recovery.
- Empty states explain the condition and provide one relevant action.
- Error states provide impact and retry or recovery.
- Focus-visible styling is always retained.
- Destructive actions require explicit confirmation when consequences persist.
- Motion has an equivalent reduced-motion presentation.