Page shell
- Anatomy: skip link, header, navigation, main landmark, title, sections, footer.
- Variants: standard, detail, empty, dense.
- States: loading, populated, empty, filtered-empty, error, success.
- Usage: present one clear task with consistent section order.
- Anti-patterns: multiple page titles, unexplained abbreviations, hidden primary action.
- Accessibility: landmarks, heading hierarchy, skip link, readable focus order.

Form surface
- Anatomy: title, instructions, field groups, help, validation summary, actions.
- Variants: single-column, two-column, compact, read-only.
- States: pristine, dirty, submitting, invalid, success, error, disabled.
- Usage: group related fields; validate near fields and summarize when needed.
- Anti-patterns: unexplained required fields, premature errors, destructive reset as primary action.
- Accessibility: visible labels, fieldset and legend for groups, error associations, complete keyboard operation.

Feedback surface
- Anatomy: status indicator, message, optional detail, recovery action.
- Variants: inline, banner, toast, empty state, skeleton.
- States: informative, loading, success, caution, error, dismissed.
- Usage: explain what happened, meaning, and next safe action.
- Anti-patterns: blame-oriented copy, vague errors, flashing alerts, color-only status.
- Accessibility: appropriate status or alert semantics, text alternatives, reduced motion, persistent critical errors.