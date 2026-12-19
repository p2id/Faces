# Shared anatomy and interaction rules

## Page shell
- Anatomy: header, navigation, main content, optional secondary surface, footer.
- Variants: full navigation, compact navigation, focused task view.
- States: loading, ready, partial-error, full-error, narrow.
- Usage: consistent landmarks and title placement.
- Anti-patterns: changing navigation position, hidden page title, unnecessary nested scrolling.
- Accessibility: labelled landmarks, logical headings, skip link, preserved focus on navigation changes.

## Content region
- Anatomy: section heading, description, controls, content, feedback.
- Variants: summary, list, table, form, empty.
- States: default, loading, populated, empty, error, filtered.
- Usage: place controls before affected content; keep feedback adjacent.
- Anti-patterns: detached controls, inconsistent spacing, color-only meaning.
- Accessibility: headings identify regions, status updates are announced, visual and reading order match.

## Action group
- Anatomy: primary action, secondary action, optional quiet action.
- Variants: inline, stacked, sticky footer, compact.
- States: default, disabled, loading, validation-blocked.
- Usage: order actions by importance; use explicit wording for destructive actions.
- Anti-patterns: unclear cancellation, irreversible action without confirmation, unexplained disabled action.
- Accessibility: keyboard order matches intent, outcome-based labels, 44px targets.

## Overlay surface
- Anatomy: backdrop, container, title, content, close control, action area.
- Variants: modal, drawer, popover, tooltip.
- States: hidden, opening, open, error, saving, closing.
- Usage: choose the least disruptive surface that supports the task.
- Anti-patterns: tooltips for essential information, popovers for long forms, stacked overlays, focus loss on close.
- Accessibility: correct role, labelled title, focus management, Escape behavior, reduced motion, sufficient contrast.