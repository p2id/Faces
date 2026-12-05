Button
- Anatomy: label, optional icon, optional loading indicator.
- Variants: primary, secondary, quiet, destructive, icon-only.
- States: default, hover, pressed, focus-visible, disabled, loading, confirmation-required.
- Usage: use one primary action per region and concise verbs.
- Anti-patterns: vague labels, unnamed icon-only controls, low-contrast disabled text.
- Accessibility: native button semantics, keyboard activation, visible focus, 44px target.

Field
- Anatomy: label, control, hint, validation message.
- Variants: text, search, select, checkbox, radio, textarea.
- States: empty, filled, focused, valid, invalid, disabled, read-only.
- Usage: associate labels and messages programmatically.
- Anti-patterns: placeholder-only labels, color-only errors, clearing valid input unexpectedly.
- Accessibility: explicit label, described hint/error, required state, announced validation.

Card
- Anatomy: container, heading, summary, metadata, action area.
- Variants: standard, selectable, featured, compact.
- States: default, hover, selected, focus-visible, loading, unavailable, error.
- Usage: keep one purpose and predictable actions.
- Anti-patterns: nested interactive controls, unfocusable clickable containers, excessive text.
- Accessibility: semantic heading, keyboard-operable action, logical reading order, textual status.

Dialog
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, submitting, error, closing.
- Usage: interrupt only for important decisions.
- Anti-patterns: routine content in dialogs, stacked dialogs, unclear destructive consequences.
- Accessibility: dialog role, labelled title, focus containment, Escape handling, focus restoration.

Notice
- Anatomy: intent marker, message, optional action, dismiss control.
- Variants: info, success, caution, error.
- States: hidden, visible, dismissing.
- Usage: place feedback near its cause and retain critical messages.
- Anti-patterns: auto-dismissed critical errors, color-only meaning, ambiguous recovery.
- Accessibility: suitable live-region politeness, textual intent, named dismiss control.