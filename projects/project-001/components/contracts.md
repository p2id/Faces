# Component Contracts

## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, danger, icon-only.
- States: default, hover, pressed, focus-visible, disabled, loading, success, destructive.
- Usage: trigger a clear action; use one primary action per region.
- Anti-patterns: vague labels, competing primary actions, unexplained disabled state, unnamed icon.
- Accessibility: native button semantics, accessible name, keyboard activation, visible focus, announced loading.

## Form Field
- Anatomy: label, control, hint, validation message, optional required marker.
- Variants: text, search, select, checkbox, radio, switch.
- States: empty, filled, focused, invalid, valid, disabled, read-only, loading.
- Usage: group related values; validate near the control; preserve entered content.
- Anti-patterns: placeholder-only labels, color-only errors, ambiguous names, excessive interruption.
- Accessibility: explicit label, associated hint/error, correct input type, announced validation, adequate target.

## Card
- Anatomy: container, heading, content, metadata, action area.
- Variants: standard, interactive, selectable, highlighted, compact.
- States: default, hover, focused, selected, disabled, loading, error.
- Usage: group related content; make the destination clear.
- Anti-patterns: nested interactive ambiguity, hidden actions, decorative excess.
- Accessibility: semantic heading, accessible name, logical order, keyboard operation when interactive.

## Data Table
- Anatomy: caption, header row, columns, rows, cells, status, pagination.
- Variants: compact, standard, sortable, selectable, responsive.
- States: default, sorted, filtered, selected, loading, empty, error, overflow.
- Usage: compare structured values with stable labels.
- Anti-patterns: layout tables, unlabeled icon columns, inaccessible sorting, excessive narrow-screen columns.
- Accessibility: table semantics, caption, header associations, announced sort state, keyboard controls.

## Dialog
- Anatomy: title, description, content, actions, close control.
- Variants: confirmation, form, alert, detail.
- States: closed, opening, open, submitting, success, error.
- Usage: interrupt only for consequential decisions or focused tasks.
- Anti-patterns: routine content in dialogs, destructive default action, context loss on dismissal.
- Accessibility: modal semantics, labelled title, purpose description, focus containment, initial focus, Escape dismissal, focus restoration.