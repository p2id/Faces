Global component contract:
- Anatomy: semantic container, label or title, content region, action region, optional status region.
- Variants: neutral, informative, positive, warning, negative; compact and comfortable.
- States: default, hover, focus-visible, pressed, selected, disabled, loading, invalid, empty, error.
- Usage: choose the least complex component that supports the task.
- Anti-patterns: unlabeled icons, nested controls, hidden errors, hover-only actions, ambiguous destructive actions.
- Accessibility: native semantics, accessible name, visible focus, keyboard operation, appropriate status announcements.

Button contract:
- Anatomy: label, optional icon, optional progress indicator.
- Variants: primary, secondary, tertiary, destructive, icon-only.
- States: default, hover, pressed, focus-visible, disabled, loading.
- Usage: use one primary action per region; reserve destructive styling for irreversible actions.
- Anti-patterns: vague labels, changing width during loading, competing primary actions.
- Accessibility: 44px target; icon-only controls have labels; loading remains named.

Form field contract:
- Anatomy: label, control, hint, validation message.
- Variants: text, search, select, checkbox, radio, switch.
- States: empty, filled, focused, invalid, valid, disabled, read-only, loading.
- Usage: place instructions before the control and errors adjacent to it.
- Anti-patterns: placeholder-only labels, color-only validation, clearing values after errors.
- Accessibility: programmatic label and description; required and invalid states exposed.

Collection contract:
- Anatomy: heading, controls, summary, collection, pagination, empty/error region.
- Variants: list, grid, table; dense and comfortable.
- States: loading, populated, filtered, sorted, empty, error, retrying.
- Usage: show result count and preserve filter context.
- Anti-patterns: incorrect table semantics, silent filter changes, unlabeled pagination.
- Accessibility: correct semantics, item names, keyboard access, announced updates.

Overlay contract:
- Anatomy: backdrop when needed, title, description, content, close action, action footer.
- Variants: modal, drawer, popover, tooltip.
- States: closed, opening, open, submitting, validation-error, closing.
- Usage: modal for focused decisions, drawer for contextual work, tooltip for supplemental information.
- Anti-patterns: nested dialogs, context-free destructive confirmation, essential tooltip-only content.
- Accessibility: focus management, escape handling where appropriate, labeled region, focus restoration.