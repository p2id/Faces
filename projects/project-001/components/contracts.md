# Component Contracts
## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading.
- Usage: use one primary action per region; use verb-led labels such as “Save changes”.
- Anti-patterns: vague labels, competing primary actions, unexplained disabled state, unnamed icon-only control.
- Accessibility: native button semantics, accessible name, exposed disabled/loading status.

## Text Input
- Anatomy: label, field, hint, error, optional leading or trailing control.
- Variants: single-line, multiline, search, compact.
- States: empty, filled, hover, focus, disabled, read-only, invalid, valid.
- Usage: keep labels visible; provide constraints before entry.
- Anti-patterns: placeholder-only labels, silent validation, clipped errors.
- Accessibility: linked label and description, programmatic invalid state, associated error text.

## Select
- Anatomy: label, trigger, value, menu, option, helper or error text.
- Variants: single-select, grouped, compact.
- States: closed, open, selected, hover, focus, disabled, invalid.
- Usage: use for bounded choices; include “All” when no filter is intended.
- Anti-patterns: excessive options, hidden selected value, unexpected keyboard behavior.
- Accessibility: correct combobox/listbox semantics, expanded state, active option, keyboard operation.

## Dialog
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, submitting, validation-error, success, closing.
- Usage: interrupt only for important decisions; make the safest action clear.
- Anti-patterns: nested dialogs, destructive default, missing close path.
- Accessibility: labelled modal, focus placement and containment, safe Escape behavior, focus restoration.

## List/Table
- Anatomy: caption or heading, toolbar, headers, rows, cells, status, pagination.
- Variants: table, stacked list, selectable, sortable.
- States: loading, populated, empty, error, partial-error, selected, sorted.
- Usage: preserve labels across responsive layouts; show result count.
- Anti-patterns: layout-only tables, color-only status, unannounced sorting, inaccessible row actions.
- Accessibility: semantic table when tabular, scoped headers, announced sorting, keyboard-accessible actions.