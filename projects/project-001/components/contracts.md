Button
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, quiet, destructive, icon-only.
- States: default, hover, focus-visible, pressed, loading, success, disabled.
- Usage: use one primary action per context; describe the result.
- Anti-patterns: vague labels, unnamed icon-only controls, competing primary actions.
- Accessibility: native button semantics, keyboard activation, 44px target, visible focus, busy state.

Text field
- Anatomy: label, input, hint, error, optional affordance.
- Variants: single-line, multiline, search, compact.
- States: empty, focused, filled, valid, invalid, disabled, readonly.
- Usage: label every field and place guidance before errors.
- Anti-patterns: placeholder-only labels, color-only validation, silent constraints.
- Accessibility: programmatic label and description, error association, logical tab order.

Select
- Anatomy: label, trigger, value, menu, option, status.
- Variants: single, multi, searchable, compact.
- States: closed, open, placeholder, selected, invalid, loading, disabled.
- Usage: use for finite options and provide an explicit placeholder.
- Anti-patterns: excessive menus, hidden selection, unsupported custom controls.
- Accessibility: expanded and selected semantics, keyboard navigation, escape to close, focus restoration.

Card
- Anatomy: container, eyebrow, title, supporting text, metadata, actions.
- Variants: informational, actionable, selected, compact.
- States: default, hover, focus-within, selected, loading, disabled.
- Usage: group related information; make the whole card interactive only when its destination is clear.
- Anti-patterns: nested interactive controls, ambiguous click area, decorative excess.
- Accessibility: meaningful heading, accessible name, visible focus, sufficient contrast.

Dialog
- Anatomy: backdrop, title, description, content, actions, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, submitting, success, error.
- Usage: reserve for focused decisions or tasks; provide cancel and explicit confirmation.
- Anti-patterns: unexpected opening, stacked dialogs, unclear destructive action.
- Accessibility: labeling, focus containment, escape behavior, focus return, inert background, announced errors.

Status badge
- Anatomy: label, optional icon.
- Variants: neutral, info, positive, warning, critical.
- States: default, disabled.
- Usage: summarize state with text.
- Anti-patterns: color-only meaning, long labels, badges used as actions.
- Accessibility: text conveys meaning; decorative icons remain hidden from assistive technology.