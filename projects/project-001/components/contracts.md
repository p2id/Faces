# Component Contracts

## Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, focus-visible, pressed, loading, disabled.
- Usage: one primary action per region; use specific verbs.
- Anti-patterns: vague labels, unnamed icons, unexplained disabled controls, loading layout shifts.
- Accessibility: native button semantics, keyboard activation, 44px target, visible focus, exposed loading status.

## Field
- Anatomy: label, control, description, validation message.
- Variants: text, search, select, checkbox, radio, switch, textarea.
- States: empty, filled, focused, invalid, valid, disabled, readonly.
- Usage: keep labels visible; validate near the affected control.
- Anti-patterns: placeholder-only labels, color-only errors, unexpected clearing, inaccessible custom controls.
- Accessibility: programmatic label and description, error association, keyboard support, suitable autocomplete.

## Card
- Anatomy: container, label, title, content, optional action, status.
- Variants: informational, interactive, metric, bordered, elevated.
- States: default, hover, focus, selected, disabled, loading, error.
- Usage: group related information; make interaction purpose clear.
- Anti-patterns: nested interactive controls, excessive decoration, truncating essential content.
- Accessibility: meaningful heading, preserved reading order, accessible interactive name, no elevation-only meaning.

## List
- Anatomy: toolbar, status/count, rows, pagination, feedback region.
- Variants: compact, standard, dense, selectable.
- States: loading, populated, empty, filtered-empty, error, disabled.
- Usage: keep row structure stable; expose filter and sort state.
- Anti-patterns: ambiguous actions, unstable heights, hidden selection, indefinite loading.
- Accessibility: semantic list/table structure, keyboard controls, announced result count, persistent focus.

## Alert and Toast
- Anatomy: status icon, message, detail, optional action, dismiss control.
- Variants: info, success, warning, error.
- States: entering, visible, dismissing, expired.
- Usage: place important feedback near affected content; use toasts for brief non-blocking status.
- Anti-patterns: critical content only in a toast, required content auto-dismissal, overlapping alerts.
- Accessibility: suitable live-region politeness, contrast, named dismissal, no interruption of active input.

## Dialog
- Anatomy: title, description, content, action group, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, submitting, error, closing.
- Usage: reserve for focused decisions; make the primary action explicit.
- Anti-patterns: nested dialogs, destructive default, accidental backdrop closure, lost input.
- Accessibility: dialog name, focus management, Escape support, focus restoration, inert background, reduced motion.