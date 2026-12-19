# Component contracts

## Button and icon button
- Anatomy: label, optional icon, loading indicator, focus ring.
- Variants: primary, secondary, quiet, destructive, icon-only.
- States: default, hover, pressed, focus-visible, disabled, loading.
- Usage: one primary action per region; loading preserves label width.
- Anti-patterns: vague labels, competing primary actions, unknown icon-only actions, unexplained disabled actions.
- Accessibility: native button semantics, accessible name, 44px target, visible focus, announced loading state.

## Field controls
- Anatomy: label, control, hint, validation message, optional affordance.
- Variants: text, search, select, checkbox, compact.
- States: empty, filled, focused, invalid, valid, disabled, read-only, loading.
- Usage: persistent labels; validation adjacent to the affected field.
- Anti-patterns: placeholder-only labels, color-only errors, silent clearing, inaccessible custom controls.
- Accessibility: programmatic label and description, error association, keyboard operation.

## Data table and card
- Anatomy: caption or title, headings, rows, status, actions, pagination.
- Variants: table, stacked card, dense, selectable.
- States: loading, populated, sorted, filtered, empty, error, focused.
- Usage: preserve priority columns and transform to cards on narrow screens.
- Anti-patterns: excessive columns, ambiguous icons, loading layout shifts, unexplained empty states.
- Accessibility: semantic headers, announced sort state, named row actions, equivalent mobile reading order.

## Modal and side panel
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: modal, side panel, confirmation, form.
- States: opening, open, validation-error, saving, success, closing.
- Usage: focused tasks and decisions; retain values after validation errors.
- Anti-patterns: nested overlays, default destructive actions, silent loss of unsaved content.
- Accessibility: labelled dialog, focus containment, Escape support, inert background, focus restoration.

## Feedback
- Anatomy: status icon, message, detail, action, dismiss control.
- Variants: inline alert, toast, empty state, skeleton, error state.
- States: entering, visible, retrying, exiting.
- Usage: explain result and next action.
- Anti-patterns: unexplained spinners, timeout-only errors, alarmist language, duplicate notices.
- Accessibility: suitable live-region priority, text equivalents, dismissible nonessential content.