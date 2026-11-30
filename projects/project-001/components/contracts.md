Button
- Anatomy: label, optional icon, focus indicator, loading indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, pressed, focus-visible, loading, success, disabled.
- Usage: use one primary action per region and verb-led labels.
- Anti-patterns: vague labels, competing primary actions, unnamed icon-only controls, unexplained disabled actions.
- Accessibility: native button semantics, 44×44px minimum target, visible focus, exposed busy and disabled states.

Input
- Anatomy: label, control, hint, error, optional icon.
- Variants: single-line, search, numeric, text area, read-only.
- States: empty, focused, filled, invalid, valid, disabled, read-only.
- Usage: provide a visible label and concise guidance.
- Anti-patterns: placeholder-only labels, silent validation, clearing valid input after error.
- Accessibility: programmatic label and description, keyboard operation, linked error, applicable autocomplete.

Select/filter
- Anatomy: label, trigger, value, option list, clear action.
- Variants: single-select, multi-select, filter, sort.
- States: closed, open, selected, multi-selected, invalid, disabled.
- Usage: prefer native select when practical; group extensive options.
- Anti-patterns: inaccessible custom menus, hidden selection, excessive ungrouped options.
- Accessibility: expose expanded and selected states; support keyboard navigation; announce result changes.

Card/list row
- Anatomy: heading, supporting text, metadata, status, action area.
- Variants: compact, standard, featured, selectable, loading.
- States: default, hover, focused, selected, disabled, loading, unavailable.
- Usage: preserve information order and clear interaction ownership.
- Anti-patterns: ambiguous nested controls, decorative overload, truncated essential content.
- Accessibility: semantic headings and lists, clear accessible name, no hover-only information.

Dialog/popover
- Anatomy: title, description, content, actions, close control.
- Variants: confirmation, form, informational, contextual.
- States: closed, opening, open, validation-error, submitting, success, closing.
- Usage: reserve dialogs for focused tasks and explain consequences.
- Anti-patterns: unexpected interruption, hidden close control, unexplained destructive action.
- Accessibility: named role, focus management, Escape where safe, focus return on close.

Banner/alert
- Anatomy: status icon, message, optional action, dismiss control.
- Variants: info, success, warning, error.
- States: visible, dismissible, dismissed.
- Usage: place near affected content with recovery guidance.
- Anti-patterns: color-only status, vague errors, auto-dismissed critical messages.
- Accessibility: suitable live-region behavior, textual severity, readable duration.