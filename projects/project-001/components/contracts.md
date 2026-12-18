Button
- Anatomy: label, optional icon, focus ring, progress indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading.
- Usage: one primary action per region; use clear verbs; preserve label while loading.
- Anti-patterns: vague labels, unnamed icons, competing primary actions, unexplained disabled actions.
- Accessibility: native button semantics, keyboard activation, 44px target, announced loading.

Input
- Anatomy: label, control, hint, error, optional clear action.
- Variants: text, search, numeric, multiline, read-only.
- States: empty, filled, focus-visible, disabled, read-only, invalid, valid.
- Usage: persistent label, concise hint, validation after meaningful interaction.
- Anti-patterns: placeholder-only labels, color-only errors, silent format rules.
- Accessibility: associated label, appropriate input purpose, linked error, visible focus.

Select
- Anatomy: label, trigger, value, option list, status message.
- Variants: single-select, multi-select, searchable.
- States: closed, open, selected, focus-visible, disabled, invalid.
- Usage: bounded choices; provide an explicit default when required.
- Anti-patterns: excessive options, hidden selection, unfamiliar custom behavior, silent auto-submit.
- Accessibility: correct semantics, keyboard navigation, selected option announcement, escape to close.

Dialog
- Anatomy: backdrop, title, description, content, action group, close control.
- Variants: confirmation, form, information, destructive.
- States: opening, open, submitting, success, error, closing.
- Usage: reserve for focused decisions; provide cancel and clear outcome.
- Anti-patterns: nested dialogs, irreversible default action, unexplained dismissal.
- Accessibility: modal semantics, focus entry and restoration, containment, escape support, exposed title and description.

Table/list
- Anatomy: caption, header, rows, cells, status, row action, pagination.
- Variants: table, responsive list, selectable, sortable.
- States: loading, populated, empty, filtered-empty, error, selected.
- Usage: align comparable values; preserve labels; expose sorting feedback.
- Anti-patterns: unreadable density, unnamed row actions, inaccessible narrow overflow.
- Accessibility: scoped headers, accessible name, announced selection, exposed sort direction.

Alert/toast
- Anatomy: status indicator, message, optional detail, action, dismiss control.
- Variants: info, success, warning, error; inline or transient.
- States: entering, visible, exiting, dismissed.
- Usage: inline errors near their cause; toast for non-blocking feedback.
- Anti-patterns: auto-dismiss critical errors, duplicate messages, alarmist wording, actionless failure.
- Accessibility: appropriate status or alert role, named dismiss control, sufficient duration, contrast.