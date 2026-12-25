# Component contracts

## Button
Anatomy: label, optional icon, optional progress indicator.
Variants: primary, secondary, danger, quiet, icon-only.
States: default, hover, pressed, focus-visible, loading, disabled, success.
Usage: use one primary action per region; use verb-led labels.
Anti-patterns: vague labels, competing primaries, unexplained disabled controls, unnamed icons.
Accessibility: native button semantics, accessible name, keyboard activation, visible focus, loading announcement.

## Input
Anatomy: label, control, hint, validation message.
Variants: text, search, numeric, multiline.
States: empty, filled, focus, invalid, valid, disabled, read-only.
Usage: keep labels persistent and explain format before entry.
Anti-patterns: placeholder-only labels, clearing values on error, color-only validation.
Accessibility: associated label, description relationship, programmatic invalid state, suitable autocomplete.

## Select
Anatomy: label, trigger, option list, selected value, hint/error.
Variants: single, multi-select, searchable.
States: closed, open, highlighted, selected, invalid, disabled, loading, no-results.
Usage: use for bounded choices and expose the selected value.
Anti-patterns: excessive options, hidden selection, hover-only menus.
Accessibility: keyboard navigation, expanded state, active option, selection announcement.

## Dialog
Anatomy: title, description, content, actions, close control.
Variants: modal, confirmation, drawer.
States: closed, opening, open, submitting, error, success, closing.
Usage: reserve for focused tasks and consequential confirmation.
Anti-patterns: nested dialogs, lost changes on dismissal, unclear destructive actions.
Accessibility: labelled modal semantics, focus containment, Escape handling, focus restoration.

## Alert/toast
Anatomy: status text, optional icon, optional action, dismiss control.
Variants: info, success, warning, error.
States: visible, persistent, dismissing.
Usage: keep critical errors in context; use toast for non-blocking feedback.
Anti-patterns: auto-dismissing critical errors, ambiguous messages, excessive stacking.
Accessibility: suitable live-region priority, text-based status, named dismiss action.