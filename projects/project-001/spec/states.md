Component inventory and states:
- Application shell: default, loading, offline, error, reduced-navigation.
- Header: default, compact, scrolled, disabled-action.
- Navigation: default, active, hover, focus-visible, pressed, expanded, collapsed, disabled.
- Button: default, hover, focus-visible, pressed, loading, disabled, destructive, success.
- Icon button: default, hover, focus-visible, pressed, loading, disabled, selected.
- Text input: empty, filled, hover, focus, focus-visible, disabled, read-only, invalid, valid, loading.
- Select: closed, open, hover, focus-visible, disabled, invalid, loading, no-options.
- Checkbox: unchecked, checked, indeterminate, hover, focus-visible, disabled, invalid.
- Radio group: unselected, selected, hover, focus-visible, disabled, invalid.
- Tabs: inactive, active, hover, focus-visible, disabled, loading.
- Filter chip: inactive, selected, hover, focus-visible, removable, disabled.
- Card: default, hover, focus-visible, selected, disabled, loading.
- Table: default, loading, populated, empty, error, row-hover, row-selected, responsive.
- Pagination: default, current, hover, focus-visible, disabled, compact.
- Dialog: closed, opening, open, submitting, validation-error, success, closing.
- Toast: info, success, warning, error, dismissing.
- Tooltip: hidden, visible, delayed, suppressed-on-touch.
- Inline message: info, success, warning, error.
- Skeleton: loading, loaded, error.
- Empty state: default, filtered, restricted, error.
- Progress indicator: determinate, indeterminate, paused, complete, error.

Universal rules:
- Focus-visible uses a 2px high-contrast outline.
- Disabled controls are non-interactive and remain readable.
- Loading preserves layout and announces status.
- Errors identify scope and provide recovery guidance.