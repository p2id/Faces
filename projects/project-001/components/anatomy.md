# Shared anatomy and behavior
## Shell
- Anatomy: header, navigation, main, optional aside, footer.
- Variants: full navigation, collapsed navigation, focused task layout.
- States: default, loading, offline, error.
- Usage: keep landmarks, title, and page padding consistent.
- Anti-patterns: changing navigation placement, hidden page title, layout shift.
- Accessibility: use banner, navigation, main, complementary, and contentinfo landmarks as applicable.

## Content region
- Anatomy: title, description, action group, sections, feedback region.
- Variants: single column, split column, dense collection.
- States: default, loading, empty, filtered-empty, error.
- Usage: place the primary action near the title; group related content.
- Anti-patterns: unexplained space, excessive nesting, duplicate headings.
- Accessibility: logical heading order, skip link, status announcements, readable line length.

## Form region
- Anatomy: fieldset, legend, labels, controls, helper text, errors, action row.
- Variants: inline, stacked, multi-section.
- States: pristine, changed, validating, invalid, submitting, saved.
- Usage: preserve entered values; show requiredness and correction guidance.
- Anti-patterns: unexplained disabled submit, destructive reset, top-only errors.
- Accessibility: fieldsets for related controls, explicit labels, linked instructions, keyboard-complete flow.

## Collection region
- Anatomy: search, filters, result summary, table or cards, pagination, empty state.
- Variants: table, card grid, compact list.
- States: initial, loading, results, no-results, error, selected.
- Usage: preserve filters; provide a clear reset; announce result changes.
- Anti-patterns: unexpected context reset, unpositioned pagination, ambiguous row actions.
- Accessibility: named filters, exposed values, keyboard sorting and pagination, result announcements.

## Overlay region
- Anatomy: trigger, backdrop, panel, title, content, actions, close control.
- Variants: modal, drawer, menu, tooltip.
- States: hidden, opening, open, busy, closing.
- Usage: keep overlays focused, dismissible, and within the viewport.
- Anti-patterns: essential information only in tooltips, background interaction during modal use, off-screen panels.
- Accessibility: correct role, focus management, Escape behavior, sufficient contrast, reduced-motion support.