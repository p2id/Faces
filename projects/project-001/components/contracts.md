Button
- Anatomy: label, optional icon, optional loading indicator.
- Variants: primary, secondary, quiet, destructive.
- States: default, hover, focus-visible, pressed, disabled, loading.
- Usage: one primary action per region; use concise verbs.
- Anti-patterns: unnamed icon-only control; unexplained disabled action; competing primary actions.
- Accessibility: native button, visible focus, minimum 44px target, stable accessible name while loading.

Input
- Anatomy: label, control, hint, error, optional affordance.
- Variants: text, search, numeric, multiline.
- States: empty, filled, hover, focus, invalid, valid, disabled, read-only.
- Usage: label every field; place constraints before entry.
- Anti-patterns: placeholder-only label; color-only validation; destructive clearing without recovery.
- Accessibility: programmatic label and description, linked error, logical keyboard order.

Select
- Anatomy: label, trigger, value, menu, option, helper/error.
- Variants: single-select, grouped, searchable.
- States: closed, open, selected, hover, focus, invalid, disabled.
- Usage: finite option sets; provide clear default or empty value.
- Anti-patterns: clipped menu; hidden options; select for long free-form content.
- Accessibility: prefer native select; expose expanded, selected, disabled, and keyboard states.

Dialog
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: informational, form, confirmation.
- States: closed, opening, open, submitting, validation-error, close-confirmation.
- Usage: focused interruption; preserve input after validation failure.
- Anti-patterns: nested dialogs; missing title; irreversible default action.
- Accessibility: labelled dialog, focus containment, Escape handling, inert background, focus restoration.

List/table
- Anatomy: heading, controls, result summary, rows/items, status, continuation.
- Variants: table, compact list, card list.
- States: loading, populated, empty, filtered-empty, error, selected, focused-row.
- Usage: consistent scan order; expose active filters and sorting.
- Anti-patterns: unreadable density; essential horizontal scrolling; ambiguous overflow.
- Accessibility: correct headers/list semantics, named actions, announced result counts, responsive equivalent.

Alert/toast
- Anatomy: status cue, message, optional action, dismiss control.
- Variants: info, success, warning, error.
- States: entering, visible, exiting, action-available.
- Usage: state outcome and next step; keep critical errors near source.
- Anti-patterns: toast-only critical error; action-required auto-dismiss; alarmist wording.
- Accessibility: suitable live-region politeness, sufficient duration, dismiss or pause control, non-color cues.