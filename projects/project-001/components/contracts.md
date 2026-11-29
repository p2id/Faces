Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, pressed, focus-visible, disabled, loading.
- Usage: use one primary action per region and specific verb labels.
- Anti-patterns: vague labels, competing primary actions, unnamed icon-only controls.
- Accessibility: native button semantics, 44px target, visible focus, loading announcement.

Input and search
- Anatomy: visible label, control, hint, error, optional clear action.
- Variants: text, search, compact, read-only.
- States: empty, filled, hover, focus-visible, invalid, disabled, read-only.
- Usage: preserve values and place recovery guidance near errors.
- Anti-patterns: placeholder-only labels, silent validation, disappearing errors.
- Accessibility: associated label, error relationship, keyboard access, suitable autocomplete.

Select and filter
- Anatomy: label, trigger, selected value, option list, clear action.
- Variants: single-select, multi-select, filter menu.
- States: closed, open, selected, focus-visible, invalid, disabled.
- Usage: expose active filter count and provide “Clear filters”.
- Anti-patterns: hidden selections, hover-only menus, irreversible filtering.
- Accessibility: keyboard navigation, expanded state, option semantics, Escape-to-close.

Card and row
- Anatomy: title, metadata, status, supporting text, action.
- Variants: card, list row, selected, dense.
- States: default, hover, selected, focus-visible, disabled, loading.
- Usage: maintain consistent structure and scannable metadata.
- Anti-patterns: clipped status, nested interactive controls, unlabeled click regions.
- Accessibility: semantic list structure, meaningful names, visible focus, status text.

Dialog
- Anatomy: title, description, content, close control, action group.
- Variants: confirmation, form, detail.
- States: closed, opening, open, validation-error, submitting, success, closing.
- Usage: reserve for focused decisions and short tasks.
- Anti-patterns: routine reading in dialogs, unexplained destructive actions, background interaction.
- Accessibility: labelled modal, focus trap, Escape behavior, focus restoration.

Notice and toast
- Anatomy: status indicator, message, optional action, dismiss control.
- Variants: info, success, warning, error; inline or transient.
- States: visible, dismissing, dismissed.
- Usage: place errors near causes; use transient feedback for non-critical results.
- Anti-patterns: timeout-only critical messages, redundant stacking, alarmist wording.
- Accessibility: suitable live-region politeness, named dismissal, persistent critical text.

Tabs and navigation
- Anatomy: list, items, current indicator, optional count.
- Variants: horizontal, compact, collapsible.
- States: default, current, hover, focus-visible, disabled.
- Usage: use for peer views sharing context.
- Anti-patterns: action-like tabs, excessive items, color-only current state.
- Accessibility: tablist semantics, selected state, arrow-key movement, logical order.