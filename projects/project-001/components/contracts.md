Button
- Anatomy: label, optional icon, focus ring, loading indicator.
- Variants: primary, secondary, quiet, danger, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading, success, destructive.
- Usage: one primary action per region; use outcome-based labels such as “Create item”.
- Anti-patterns: vague labels, unnamed icon-only controls, unexplained disabled controls, competing primary actions.
- Accessibility: native button semantics, keyboard activation, 44px target, announced loading and completion.

Input and select
- Anatomy: label, control, hint, required marker, validation message.
- Variants: text, search, select, multiline, compact.
- States: empty, filled, hover, focus, open, read-only, disabled, invalid, valid, loading.
- Usage: keep labels visible; use hint text for examples.
- Anti-patterns: placeholder-only labels, silent validation, clearing values on error, ambiguous units.
- Accessibility: programmatic label, hint, and error relations; preserve focus; support autocomplete where appropriate.

Card and table
- Anatomy: heading, supporting text, content region, action, status.
- Variants: static, interactive, selected, compact, bordered.
- States: default, hover, focus, selected, loading, empty, error, disabled.
- Usage: cards group related content; tables compare records with stable columns.
- Anti-patterns: nested interactive controls, decorative overload, color-only status.
- Accessibility: headings, focus indication, table headers, announced selection and status.

Modal and toast
- Anatomy: title, description, content, actions, close control; toast adds status and dismiss control.
- Variants: confirmation, form, informational; informative, success, caution, error.
- States: opening, open, submitting, validation-error, success, closing, dismissing.
- Usage: use modals for focused decisions and toasts for brief nonblocking feedback.
- Anti-patterns: modal for simple information, automatic destructive action, toast-only errors, disappearing critical content.
- Accessibility: labelled dialog, focus management, Escape handling, live-region status, adequate duration.