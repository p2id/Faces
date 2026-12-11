Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, pressed, focus-visible, disabled, loading, success.
- Usage: one primary action per region; label states the result.
- Anti-patterns: vague labels, competing primaries, unnamed icon-only controls, unexplained disabled state.
- Accessibility: native button semantics, 44px target, announced loading/completion, preserved focus.

Text input
- Anatomy: label, control, hint, validation message, optional affordance.
- Variants: single-line, multiline, search, readonly.
- States: empty, filled, hover, focus, focus-visible, invalid, valid, disabled, readonly.
- Usage: keep a persistent label and concise instructions.
- Anti-patterns: placeholder-only labels, late-only validation, irreversible clearing.
- Accessibility: accessible name, description and error association, visible focus, suitable autocomplete.

Select
- Anatomy: label, trigger, value, option list, validation message.
- Variants: single-select, multi-select, searchable.
- States: closed, open, selected, focus-visible, invalid, disabled.
- Usage: use for bounded choices and show the current value.
- Anti-patterns: excessive options, hidden selection, nonstandard keyboard behavior.
- Accessibility: expanded and selected semantics, keyboard navigation, escape-to-close, focus restoration.

Dialog
- Anatomy: title, description, content, close control, action group.
- Variants: informational, confirmation, form, destructive.
- States: closed, opening, open, submitting, validation-error, success, closing.
- Usage: interrupt only for focused tasks; provide cancel or recovery.
- Anti-patterns: nested dialogs, dismiss-only destructive actions, lost values after errors.
- Accessibility: labelled dialog, contained focus, escape handling, restored focus, visible essential status.

Alert and toast
- Anatomy: status icon, message, optional action, dismiss control.
- Variants: informative, positive, caution, negative.
- States: entering, visible, exiting, dismissed, queued.
- Usage: inline alerts belong near affected content; toasts are brief and nonblocking.
- Anti-patterns: critical errors only in toasts, premature auto-dismissal, color-only status.
- Accessibility: suitable live-region priority, readable message, keyboard action, sufficient duration.