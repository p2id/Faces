Page shell
- Anatomy: header, navigation, context, main content, feedback region, footer.
- Variants: full navigation, compact navigation, sidebar, focused task.
- States: loading, ready, empty, error, unavailable.
- Usage: establish one page title and predictable reading order.
- Anti-patterns: competing titles, hidden navigation, unexplained layout changes.
- Accessibility: landmarks, skip link, logical headings, responsive reflow, visible focus.

Control row
- Anatomy: search, filters, sort, view switcher, result summary.
- Variants: minimal, expanded, mobile-stacked, read-only.
- States: default, focused, active-filter, loading, no-results.
- Usage: group related controls and summarize applied filters.
- Anti-patterns: unlabeled controls, hidden reset, silent filter changes.
- Accessibility: keyboard operation, explicit labels, announced result changes, target spacing.

Content region
- Anatomy: section heading, description, collection, pagination or continuation action.
- Variants: card grid, list, detail panel, empty state.
- States: loading, populated, filtered, empty, error, partial.
- Usage: preserve stable structure while content changes.
- Anti-patterns: layout shift, unbounded continuation, hover-only essential information.
- Accessibility: semantic collections, meaningful order, non-color status, announced updates.

Action region
- Anatomy: primary action, secondary action, optional destructive action, progress or status.
- Variants: inline, sticky, bottom-aligned, dialog footer.
- States: ready, submitting, success, error, disabled.
- Usage: place the primary action at the task completion point.
- Anti-patterns: unqualified destructive emphasis, disappearing loading action, ambiguous completion.
- Accessibility: keyboard operation, clear names, exposed busy and disabled states, focus management.