# Component Contracts

## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, destructive.
- States: default, hover, focus-visible, pressed, loading, disabled.
- Usage: trigger a clear action; use one primary action per region.
- Anti-patterns: vague labels, unnamed icon-only controls, unexplained disabled actions.
- Accessibility: native button semantics, keyboard activation, 44px target, visible focus, loading announcement.

## Field
- Anatomy: label, control, hint, error.
- Variants: text, search, select, textarea, checkbox, radio.
- States: empty, filled, focused, invalid, disabled, read-only.
- Usage: show persistent labels and concise instructions.
- Anti-patterns: placeholder-only labels, detached errors, destructive reset on blur.
- Accessibility: programmatic label and description association; expose invalid state; support suitable autocomplete.

## Data Display
- Anatomy: heading, value, supporting label, optional status.
- Variants: metric card, table, card list, detail panel.
- States: loading, populated, empty, filtered-empty, error, selected.
- Usage: preserve hierarchy and provide recovery for empty or error states.
- Anti-patterns: ungrouped dense values, color-only status, clipped essential text.
- Accessibility: correct headings and table headers; expose status text; support responsive reflow.

## Dialog and Side Panel
- Anatomy: title, description, content, actions, close control.
- Variants: modal, detail panel, form panel.
- States: closed, opening, open, submitting, error, closing.
- Usage: focused tasks or contextual details.
- Anti-patterns: nested modal layers, irreversible default actions, silent loss of unsaved input.
- Accessibility: labelled container, focus management, escape behavior, focus restoration, inert background when modal.

## Notice and Toast
- Anatomy: status indicator, message, optional action, dismiss control.
- Variants: informative, positive, warning, negative.
- States: entering, visible, action-focused, exiting, dismissed.
- Usage: concise status and recovery information.
- Anti-patterns: transient critical errors, excessive stacking, inaccessible auto-dismiss.
- Accessibility: suitable live-region politeness, sufficient duration, keyboard-reachable actions.