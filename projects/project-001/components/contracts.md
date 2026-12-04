# Component contracts
## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, danger, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading, selected.
- Usage: use explicit verbs; limit primary actions per region.
- Anti-patterns: vague labels, competing primary actions, unlabeled icon-only controls.
- Accessibility: native button, 44px target, visible focus, preserved accessible name while loading.

## Input
- Anatomy: label, control, hint, error, optional affordance.
- Variants: text, search, number, textarea.
- States: empty, filled, focus, invalid, valid, disabled, read-only, loading.
- Usage: keep labels persistent; provide concise examples and requirements.
- Anti-patterns: placeholder-only labels, silent validation, unexplained format rules.
- Accessibility: associated label, keyboard operation, linked instructions and errors.

## Select
- Anatomy: label, trigger, value, menu, options, hint or error.
- Variants: single, grouped, compact.
- States: closed, open, selected, focus-visible, invalid, disabled, loading.
- Usage: use for mutually exclusive choices; keep options concise.
- Anti-patterns: long prose menus, hidden selection, pointer-only operation.
- Accessibility: prefer native select; expose expanded, selected, and invalid semantics.

## Table
- Anatomy: caption, toolbar, header row, body rows, status, pagination.
- Variants: compact, standard, responsive.
- States: loading, empty, filtered-empty, sorted, selected, error.
- Usage: keep comparable columns; name row actions by purpose.
- Anti-patterns: unreadable density, color-only status, inaccessible overflow.
- Accessibility: caption or name, header associations, sort direction, keyboard-accessible actions.

## Dialog
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, busy, validation-error, closing.
- Usage: reserve for focused decisions and short tasks.
- Anti-patterns: nested dialogs, destructive default action, lost context on dismissal.
- Accessibility: labelled dialog, focus containment, Escape support, inert background, focus restoration.

## Alert and toast
- Anatomy: status icon, message, optional action, dismiss control.
- Variants: info, success, warning, error.
- States: visible, dismissible, persistent, entering, exiting.
- Usage: place inline alerts near affected content; use toasts for brief global feedback.
- Anti-patterns: auto-dismiss critical errors, excessive stacking, color-only meaning.
- Accessibility: suitable live-region priority, readable timeout, named dismiss control.