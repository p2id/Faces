Shared anatomy:
- Page: shell, landmark navigation, title block, action region, content region, feedback region.
- Form: field group, label, control, hint, validation message, action group.
- Collection: title, description, search/filter toolbar, result summary, data region, pagination, empty/error state.
- Detail: title, metadata, grouped fields, related content, action region.

Variants:
- Density: comfortable, compact.
- Layout: single-column, split-column, stacked-mobile.
- Emphasis: neutral, accent, status-specific.
- Content: short, long, empty, error, loading.

States:
- Ready: complete content and available actions.
- Loading: stable placeholders with announced progress.
- Empty: explain absence and provide the next useful action.
- Error: identify scope, preserve context, provide retry or recovery.
- Disabled: explain unavailable action when relevant.
- Success: confirm completion without unnecessary interruption.

Usage:
- Establish hierarchy before controls.
- Place instructions beside the task.
- Group related information and keep actions near affected content.
- Use progressive disclosure for optional detail.
- Preserve context during filtering, pagination, dialogs, and validation.

Anti-patterns:
- Ambiguous labels such as “Submit” when a specific action is available.
- Multiple competing primary actions.
- Dense layouts without grouping or whitespace.
- Placeholder text as the only instruction.
- Infinite scrolling without position or recovery.
- Status communicated only by color.
- Motion that blocks reading or cannot be paused.
- Hidden errors, disappearing feedback, or irreversible actions without confirmation.

Accessibility:
- Use semantic landmarks and one clear page heading.
- Maintain heading order and readable line length.
- Associate labels, hints, errors, table headers, and status messages programmatically.
- Support keyboard, pointer, touch, zoom, forced colors, and reduced motion.
- Keep focus visible and preserve focus context after updates.
- Give every actionable icon an accessible name and every meaningful image a text alternative.