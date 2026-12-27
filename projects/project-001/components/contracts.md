# Component Contracts

## Button
- Anatomy: label, optional icon, optional loading indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading, success.
- Usage: trigger a clear action; use one primary action per region.
- Anti-patterns: vague labels, unnamed icon-only controls, nested buttons, unexplained disabled actions.
- Accessibility: native button semantics, keyboard activation, 44px target, announced loading.

## Text field
- Anatomy: label, control, hint, error, optional affordance.
- Variants: standard, compact, search, multiline.
- States: empty, filled, hover, focus, invalid, valid, disabled, read-only, loading.
- Usage: collect one clearly labeled value.
- Anti-patterns: placeholder-only labels, color-only errors, unexpected clearing.
- Accessibility: explicit label, associated hint/error, autocomplete when valid, announced validation.

## Select
- Anatomy: label, trigger, popup, options, hint, error.
- Variants: single, multi, searchable.
- States: closed, open, focused, selected, no-results, invalid, disabled, loading.
- Usage: choose from a finite set.
- Anti-patterns: excessive options, hidden selection, custom popup without keyboard support.
- Accessibility: correct listbox semantics, arrow navigation, Escape to close, selected option announced.

## Card
- Anatomy: heading, content, metadata, optional media, action area.
- Variants: informative, actionable, selectable, compact.
- States: default, hover, focus-visible, selected, disabled, loading.
- Usage: group related information with one primary destination.
- Anti-patterns: nested interactive controls, low-contrast metadata, excessive density.
- Accessibility: meaningful heading, logical order, clear link or button name.

## Dialog
- Anatomy: title, description, content, actions, close control.
- Variants: confirmation, form, informational, destructive.
- States: closed, opening, open, submitting, validation-error, success, closing.
- Usage: interrupt only for focused decisions or required input.
- Anti-patterns: stacked dialogs, routine information in dialogs, unclear destructive actions.
- Accessibility: labelled dialog, focus trap, Escape behavior, focus restoration, announced result.