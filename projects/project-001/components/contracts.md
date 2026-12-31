Button
- Anatomy: label, optional icon, optional loading indicator.
- Variants: primary, secondary, quiet, destructive, compact.
- States: default, hover, focus-visible, pressed, disabled, loading, success, error.
- Usage: use one primary action per region; use verb-led labels.
- Anti-patterns: unnamed icon-only control; vague labels; unexplained disabled submit; width change during loading.
- Accessibility: native button semantics, keyboard activation, 44px target, announced loading and result.

Field
- Anatomy: label, control, hint, validation message, required indicator.
- Variants: input, textarea, select, checkbox, radio, switch.
- States: empty, filled, focused, disabled, read-only, invalid, valid, loading.
- Usage: associate instructions with the control and preserve values after failure.
- Anti-patterns: placeholder as label; color-only validation; clearing content after error.
- Accessibility: explicit label, description and error association, grouped choices, programmatic required and invalid states.

Navigation
- Anatomy: landmark, group label, items, current indicator, collapse control.
- Variants: persistent, collapsible, compact.
- States: expanded, collapsed, current, hover, focus-visible, disabled, loading.
- Usage: keep ordering stable and expose current location.
- Anti-patterns: nested interactive elements; hidden current state; hover-only access.
- Accessibility: navigation landmark, logical tab order, current state, keyboard-operable collapse.

Dialog
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: information, form, confirmation, destructive confirmation.
- States: closed, opening, open, submitting, validation-error, success, closing.
- Usage: reserve for focused tasks requiring attention; make outcomes explicit.
- Anti-patterns: dialog for routine navigation; stacked dialogs; destructive default action.
- Accessibility: accessible name and description, focus trap, Escape handling, restored focus, announced errors.

Feedback
- Anatomy: marker, title or message, optional action, dismiss control.
- Variants: inline, banner, toast, empty, error, progress.
- States: info, success, warning, error, loading, complete, dismissing.
- Usage: place feedback beside its source and provide recovery.
- Anti-patterns: disappearing critical errors; ambiguous status; excessive toast stacking.
- Accessibility: suitable status or alert semantics, text beyond color or icon, named dismiss control.