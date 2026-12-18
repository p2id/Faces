Component inventory and states:
- App shell: loading, ready, reduced-navigation, offline, error.
- Header: default, with-primary-action, compact, action-disabled, loading.
- Navigation: expanded, collapsed, active-item, focus-visible, unavailable-item.
- Button: default, hover, focus-visible, pressed, disabled, loading, destructive.
- Icon button: default, hover, focus-visible, pressed, disabled, loading.
- Text input: empty, filled, hover, focus-visible, disabled, read-only, invalid, valid, loading.
- Select: closed, open, selected, hover-option, focus-visible, disabled, invalid.
- Date control: empty, selected, open, invalid, disabled.
- Tabs: default, active, hover, focus-visible, disabled.
- Card: default, hoverable, focused, selected, disabled, loading.
- Table/list: loading, populated, empty, filtered-empty, error, partial-content, selected-row.
- Table header: sortable, sorted-ascending, sorted-descending, disabled.
- Pagination: default, first-page, last-page, loading, disabled.
- Alert: info, success, warning, error, dismissible, persistent.
- Dialog: opening, open, submitting, success, error, closing.
- Toast: entering, visible, exiting, action-available, timeout-paused.
- Tooltip: hidden, visible, delayed, dismissed.
- Skeleton: active, reduced-motion, complete.
- Empty state: default, actionable, filtered, error-recovery.
- Badge/status: neutral, info, success, warning, error, disabled.

State rules:
- Focus-visible uses a 2px high-contrast outline.
- Disabled controls remain readable and suppress interaction.
- Loading preserves dimensions, exposes progress text, and prevents duplicate actions.
- Invalid fields show adjacent guidance linked programmatically to the field.
- Errors provide recovery; empty states explain the condition and next action.
- Destructive actions require clear confirmation unless reversible.
- Dynamic changes use suitable live regions without interrupting focused input.