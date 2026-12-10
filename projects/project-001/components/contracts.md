# Component Contracts

## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, danger, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading.
- Usage: trigger one clear action; use one primary action per region.
- Anti-patterns: vague labels, competing primary actions, unexplained disabled state, unnamed icon.
- Accessibility: native button semantics, accessible name, visible focus, announced loading.

## Input
- Anatomy: label, control, hint, error, optional clear action.
- Variants: text, search, numeric, multiline.
- States: empty, filled, focus-visible, disabled, read-only, invalid, valid, loading.
- Usage: collect one clearly defined value.
- Anti-patterns: placeholder as label, detached errors, destructive clearing without confirmation.
- Accessibility: associated label and description, suitable autocomplete, linked error.

## Select/filter
- Anatomy: label, trigger, option list, selected value, clear action.
- Variants: single, multi, searchable, compact.
- States: closed, open, selected, multi-selected, focus-visible, disabled, invalid, loading.
- Usage: select from a bounded set and expose active filters.
- Anti-patterns: hidden selections, hover-only menus, long lists without search.
- Accessibility: correct combobox/listbox semantics, keyboard navigation, expanded and selected states.

## Card/list row
- Anatomy: heading, supporting text, metadata, status, action area.
- Variants: compact, standard, emphasized, selectable.
- States: default, hover, focus-visible, selected, pressed, disabled, loading.
- Usage: summarize related content with one clear destination.
- Anti-patterns: unfocusable clickable cards, ambiguous nested controls, color-only status.
- Accessibility: logical heading, complete name, exposed selection state.

## Table
- Anatomy: caption, header row, data rows, status, pagination.
- Variants: compact, standard, responsive stacked.
- States: loading, populated, empty, error, sorted, selected.
- Usage: compare structured values.
- Anti-patterns: layout-table misuse, unnamed icon actions, excessive narrow-screen columns.
- Accessibility: semantic structure, sortable headers with direction, clear row and cell relationships.

## Modal/drawer
- Anatomy: title, description, content, actions, close control.
- Variants: modal, confirmation, destructive confirmation, side drawer.
- States: closed, opening, open, busy, validation error, closing.
- Usage: focused tasks requiring contextual attention.
- Anti-patterns: unexpected opening, nested dialogs, lost input, dismissal while busy.
- Accessibility: named dialog, controlled focus, inert background, defined escape behavior.

## Alert/toast
- Anatomy: status icon, message, optional action, dismiss control.
- Variants: info, success, warning, error; inline or transient.
- States: visible, dismissed, persistent, loading.
- Usage: communicate status and next step.
- Anti-patterns: toast-only critical errors, premature dismissal, color-only meaning.
- Accessibility: suitable live-region priority and sufficient reading time.