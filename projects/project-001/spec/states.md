State taxonomy: default, hover, focus-visible, pressed, selected, expanded, checked, unchecked, indeterminate, disabled, loading, success, error, empty, read-only.

Component inventory:
- Button: default, hover, focus-visible, pressed, disabled, loading, success, error.
- Icon button: default, hover, focus-visible, pressed, disabled, loading, selected.
- Text input: default, hover, focus-visible, filled, read-only, disabled, loading, error, success.
- Text area: default, hover, focus-visible, filled, read-only, disabled, loading, error, success.
- Select: default, hover, focus-visible, expanded, selected, disabled, loading, error.
- Checkbox: unchecked, hover, focus-visible, pressed, checked, indeterminate, disabled, error.
- Radio: unchecked, hover, focus-visible, pressed, checked, disabled, error.
- Switch: off, hover, focus-visible, pressed, on, disabled, loading.
- Tabs: default, hover, focus-visible, selected, disabled.
- Accordion: collapsed, hover, focus-visible, expanded, disabled.
- Dialog: closed, opening, open, closing, error.
- Drawer: closed, opening, open, closing.
- Menu: closed, opening, open, highlighted, disabled.
- Toast: entering, visible, success, warning, error, dismissing, dismissed.
- Card: default, hover, focus-visible, selected, disabled, loading, empty, error.
- Data table: loading, populated, sorted, filtered, selected, empty, error, disabled-row.
- Pagination: default, hover, focus-visible, current, disabled, loading.
- Tooltip: hidden, delayed, visible, dismissing.
- Skeleton: loading, resolved, error.
- Banner: info, success, warning, error, dismissible, dismissed.

State rules:
- Focus-visible uses a high-contrast two-pixel ring.
- Disabled controls remain readable and non-interactive.
- Loading preserves layout and exposes progress semantics.
- Errors identify the affected region and provide recovery.
- Empty states explain the condition and provide one relevant action.
- Success confirms completion without blocking continuation.