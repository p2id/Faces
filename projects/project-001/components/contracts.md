# Component Contracts

## Button
Anatomy: label, optional icon, focus ring.
Variants: primary, secondary, quiet, destructive.
States: default, hover, pressed, focus-visible, disabled, loading.
Usage: use one clear verb and preserve label width while loading.
Anti-patterns: unnamed icon-only control, multiple primary actions, vague labels.
Accessibility: native button, keyboard operation, 44px target, announced loading status.

## Field
Anatomy: label, control, hint, error, required indicator.
Variants: input, select, text area, checkbox, radio.
States: empty, filled, focused, invalid, disabled, read-only.
Usage: label every control and place guidance nearby.
Anti-patterns: placeholder as label, color-only error, clearing input after validation.
Accessibility: programmatic label and description, associated error, visible focus.

## Result Card
Anatomy: title, status badge, metadata, description, action.
Variants: standard, compact, selected.
States: default, hover, pressed, selected, disabled, loading.
Usage: provide a scannable summary with a specific action.
Anti-patterns: nested interactive controls, truncated essential data, click-only affordance.
Accessibility: heading, logical reading order, keyboard action, status text beyond color.

## Alert
Anatomy: status cue, message, optional action, dismiss control.
Variants: info, success, warning, error.
States: visible, dismissible, dismissed.
Usage: explain outcome and next step.
Anti-patterns: auto-dismissed critical error, excessive alerts, ambiguous status.
Accessibility: appropriate live-region behavior, text status, keyboard dismissal.

## Dialog
Anatomy: title, content, actions, close control.
Variants: modal, confirmation, form.
States: closed, opening, open, submitting, validation-error, closing.
Usage: interrupt only for focused tasks or consequential confirmation.
Anti-patterns: routine content in dialogs, missing Escape, unclear destructive scope.
Accessibility: labeled dialog, focus containment, Escape, focus restoration, no background interaction.

## Badge
Anatomy: short text label.
Variants: neutral, positive, warning, negative, informative.
States: default, disabled.
Usage: summarize nearby status.
Anti-patterns: long text, badge as sole explanation, low contrast.
Accessibility: meaningful text, sufficient contrast, status beyond color.