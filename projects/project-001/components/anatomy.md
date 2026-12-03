# Shared Anatomy and Interaction Model

## Global Shell
- Anatomy: navigation, content container, page header, contextual actions, secondary region.
- Variants: compact, split-view, full-width.
- States: loading, ready, empty, error, unavailable.
- Usage: preserve stable navigation and content order.
- Anti-patterns: moving navigation, excessive chrome, hidden primary action.
- Accessibility: landmarks, skip link, one page heading, logical tab order.

## Control Bar
- Anatomy: search, filters, sort, view toggle, clear action.
- Variants: minimal, expanded, compact.
- States: idle, focused, filtering, no-results, disabled.
- Usage: group related controls and expose active criteria.
- Anti-patterns: unlabeled icons, uncleared filters, scattered controls.
- Accessibility: grouped labels, keyboard access, announced result updates.

## Content Region
- Anatomy: heading, summary, collection, pagination or load control.
- Variants: grid, list, table, detail.
- States: loading, populated, empty, partial, error.
- Usage: select the structure that supports comparison or scanning.
- Anti-patterns: dense compact-screen tables, inconsistent row actions, layout shift.
- Accessibility: semantic headings, table headers, descriptive empty and error states.

## Overlay Layer
- Anatomy: scrim, surface, title, content, actions, close control.
- Variants: popover, menu, dialog, tooltip.
- States: closed, opening, open, focused, submitting, error.
- Usage: anchor contextual content to its trigger and preserve context.
- Anti-patterns: hiding essential content, off-screen placement, hover-only menus.
- Accessibility: correct role, focus management, Escape dismissal, contrast, reduced motion.

## Feedback Layer
- Anatomy: marker, concise message, optional detail, recovery or dismiss action.
- Variants: inline, banner, toast, empty, error.
- States: pending, success, caution, error, resolved.
- Usage: match urgency and persistence to consequence.
- Anti-patterns: unexplained codes, duplicate alerts, irreversible action without confirmation.
- Accessibility: text-first communication, disciplined live regions, focus movement only when necessary.