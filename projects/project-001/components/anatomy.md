Page shell
- Anatomy: header, navigation, main landmark, optional detail region, footer.
- Variants: full, compact, split-view.
- States: default, loading, empty, error.
- Usage: establish hierarchy and one primary task.
- Anti-patterns: competing headings, orphaned controls, loading layout shifts.
- Accessibility: landmarks, one main heading, skip link, responsive reading order.

Header
- Anatomy: product label, page title, utility actions.
- Variants: full, compact, sticky.
- States: default, scrolled, action-disabled.
- Usage: keep title and global actions stable.
- Anti-patterns: excessive icons, hidden title, sticky overlap.
- Accessibility: heading hierarchy, named navigation, keyboard-reachable actions.

Control bar
- Anatomy: search, filters, sort, view selector, result count.
- Variants: inline, stacked, condensed.
- States: default, active, invalid, disabled, loading.
- Usage: keep controls adjacent to affected content.
- Anti-patterns: unlabeled icons, hidden filter state, detached controls.
- Accessibility: labels, grouped controls, logical tab order, announced result updates.

Content collection
- Anatomy: heading, item list, item structure, pagination or load boundary.
- Variants: cards, rows, table, compact list.
- States: loading, populated, empty, error, overflow.
- Usage: use stable dimensions and consistent item anatomy.
- Anti-patterns: unexplained mixed patterns, indefinite loading, inaccessible wide data.
- Accessibility: list/table semantics, item names, status text, keyboard access.

Detail region
- Anatomy: title, status, metadata, supporting content, action group.
- Variants: inline panel, drawer, dialog.
- States: closed, open, loading, error, read-only.
- Usage: expose context without losing collection position.
- Anti-patterns: hidden close action, redundant content, unconfirmed destructive action.
- Accessibility: labelled region, close control, focus management, readable order.

Feedback layer
- Anatomy: progress indicator, explanation, error or success message, recovery action.
- Variants: inline, page-level, transient.
- States: loading, empty, error, success.
- Usage: explain condition and next available action.
- Anti-patterns: generic errors, indefinite spinner, success without visible result.
- Accessibility: text alternatives, status announcements, preserved focus, reduced-motion support.