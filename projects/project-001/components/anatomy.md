Shared anatomy:
- Region: semantic container with an accessible name when needed.
- Heading: concise and ordered within the document hierarchy.
- Content: label, value, hint, or status.
- Action: explicit verb, visible label, stable target.
- Status: text plus icon or shape; never color alone.
- Spacing: token-based grouping with predictable hierarchy.
- Focus: visible ring that is not clipped.
- Motion: transform or opacity only; remove nonessential motion when requested.

Component anatomy, variants, states:
- Button: label, optional icon, optional progress; primary, secondary, quiet, danger; default, hover, focus-visible, pressed, disabled, loading, success, error.
- Input: label, control, hint/error, optional affordance; text, search, numeric; empty, filled, focus-visible, read-only, disabled, loading, error, success.
- Select: label, trigger, option list, hint/error; single, multi; closed, expanded, selected, disabled, loading, error.
- Checkbox/radio: control, label, hint/error; standard, grouped; unchecked, checked, indeterminate where applicable, focus-visible, disabled, error.
- Tabs: tab list, triggers, panels; line, pill; default, hover, selected, focus-visible, disabled.
- Dialog: backdrop, title, body, actions, close; alert, form, confirmation; closed, opening, open, closing, error.
- Toast/banner: status icon, message, action, dismissal; info, success, warning, error; entering, visible, dismissing, dismissed.
- Card/table: heading or caption, structured content, action/status; static, interactive, selectable, compact, bordered; default, hover, selected, loading, empty, error.

Usage:
- Choose the smallest component that communicates the task.
- Keep labels stable across state changes.
- Place recovery actions beside the affected status.
- Use confirmation for irreversible or high-impact actions.
- Preserve context when switching views.

Anti-patterns:
- Do not combine unrelated actions in one control.
- Do not hide essential information behind hover.
- Do not use disabled controls where explanation is required.
- Do not truncate essential labels or errors.
- Do not replace semantic controls with clickable containers.
- Do not use color, motion, or iconography as the only status signal.

Accessibility:
- Preserve logical document order and visible focus.
- Expose names, roles, values, descriptions, and state changes programmatically.
- Announce validation, loading completion, and important status changes.
- Maintain contrast, target size, zoom, reflow, keyboard access, and reduced-motion behavior.