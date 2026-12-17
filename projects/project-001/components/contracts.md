# Component Contracts

## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, quiet, destructive.
- States: default, hover, pressed, focus-visible, disabled, loading.
- Usage: trigger one clear action; reserve primary emphasis for the main action.
- Anti-patterns: unlabeled icon-only control, paragraph-length label, unexplained disabled state.
- Accessibility: native button semantics, visible focus, disabled and busy state exposure, announced loading.

## Text field
- Anatomy: label, input, hint, error, optional affordance.
- Variants: single-line, multiline, compact.
- States: empty, filled, hover, focus-visible, disabled, read-only, invalid, valid.
- Usage: keep labels persistent; place guidance and errors near the field.
- Anti-patterns: placeholder-only label, color-only validation, clearing input after an error.
- Accessibility: explicit label association, input purpose, related hint and error, suitable autocomplete.

## Select
- Anatomy: label, trigger, option list, supporting message.
- Variants: standard, searchable, multi-select.
- States: closed, open, hover, focus-visible, disabled, invalid.
- Usage: use for bounded choices and show the selected value.
- Anti-patterns: non-keyboard custom list, excessive option length, hidden selection.
- Accessibility: keyboard navigation, expanded state, active option, visible focus, announced value.

## Card
- Anatomy: container, heading, content, optional action, optional status.
- Variants: metric, content, interactive.
- States: default, hover, focus-visible, selected, disabled.
- Usage: group related information with a consistent hierarchy.
- Anti-patterns: nested competing interactions, unrelated decorative grouping.
- Accessibility: meaningful heading, appropriate interactive semantics, sufficient contrast.

## Dialog
- Anatomy: title, description, content, action group, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, closing, blocked.
- Usage: interrupt only for focused decisions or required input.
- Anti-patterns: nested dialogs, destructive default action, accidental outside dismissal.
- Accessibility: dialog labeling, focus containment and return, escape behavior, background inertness.