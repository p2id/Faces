# Component Contracts

## Button
- Anatomy: label, optional icon, focus ring.
- Variants: primary, secondary, quiet, destructive, icon-only.
- States: default, hover, active, focus-visible, disabled, loading.
- Usage: trigger a clear action such as “Save changes”.
- Anti-patterns: vague labels, competing primary actions, icon-only actions without names.
- Accessibility: native button, accessible name, 44px target, announced loading state.

## Field
- Anatomy: label, control, hint, required marker, error.
- Variants: text, search, select, date, checkbox, switch.
- States: empty, populated, focused, valid, invalid, disabled, read-only.
- Usage: explain format and constraints before submission.
- Anti-patterns: placeholder-only labels, silent validation, color-only errors.
- Accessibility: associated label and description, invalid state, error association, logical tab order.

## Table
- Anatomy: caption, toolbar, headers, rows, cells, status, pagination.
- Variants: standard, compact, sortable, selectable.
- States: loading, populated, ascending, descending, selected, empty, error.
- Usage: support scanning and comparison with stable columns.
- Anti-patterns: unreadable density, unlabeled row actions, inaccessible overflow.
- Accessibility: table semantics, scoped headers, announced sort and selection state.

## Notice and Toast
- Anatomy: status indicator, message, optional action, dismiss control.
- Variants: info, success, warning, error.
- States: entering, visible, dismissing, dismissed.
- Usage: place feedback near its source or in a live region.
- Anti-patterns: auto-dismiss critical errors, excessive stacking, color-only meaning.
- Accessibility: appropriate role, urgency, accessible dismiss control.

## Modal
- Anatomy: title, description, content, actions, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, validation error, submitting, success, closing.
- Usage: interrupt only for focused decisions or required information.
- Anti-patterns: nested dialogs, missing close path, destructive default action.
- Accessibility: dialog semantics, labelled title, focus containment, Escape support, focus restoration.