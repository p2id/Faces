# Interface Anatomy

## App Shell
- Anatomy: navigation, header, main landmark, status region.
- Variants: expanded, compact, mobile drawer.
- States: default, drawer open, drawer closed, status visible.
- Usage: preserve navigation and page context.
- Anti-patterns: duplicate navigation, hidden page title, obscured content.
- Accessibility: landmarks, skip link, heading hierarchy, managed drawer focus.

## Page Header
- Anatomy: breadcrumb, title, description, primary action, overflow action.
- Variants: title-only, descriptive, back-action.
- States: default, loading, action disabled, overflow open.
- Usage: establish location and next action.
- Anti-patterns: competing primary actions, truncated critical titles, unexplained icons.
- Accessibility: one clear heading, named actions, visible focus, logical reading order.

## Summary Card
- Anatomy: label, value, supporting detail, optional action.
- Variants: metric, status, linked.
- States: default, hover, focus, loading, unavailable.
- Usage: show high-level information before detail.
- Anti-patterns: decorative overload, unexplained abbreviations, color-only status.
- Accessibility: meaningful reading order, text equivalents, sufficient contrast.

## Filter Bar
- Anatomy: search, filters, selected chips, clear action.
- Variants: inline, stacked, collapsible.
- States: empty, active, expanded, invalid, loading.
- Usage: expose frequent filters and active criteria.
- Anti-patterns: hidden active filters, unclear clearing, irreversible changes.
- Accessibility: labelled controls, announced result changes, keyboard-operable popovers.

## Records Table
- Anatomy: caption, toolbar, headers, rows, status cells, actions, pagination.
- Variants: standard, sortable, selectable, empty.
- States: loading, populated, sorted, selected, empty, error.
- Usage: enable scanning, comparison, and row actions.
- Anti-patterns: unlabeled actions, ambiguous statuses, hidden columns.
- Accessibility: semantic table, header associations, explicit sort and selection announcements.

## Form Section
- Anatomy: heading, description, fields, validation, action group.
- Variants: single-column, two-column, read-only.
- States: pristine, edited, invalid, submitting, saved, save error.
- Usage: group related settings and preserve completion order.
- Anti-patterns: unrelated fields, late validation, unconfirmed reset.
- Accessibility: fieldset and legend where suitable, adjacent announced errors, exposed save status.

## Overlay
- Anatomy: surface, title, content, close or action control, optional backdrop.
- Variants: tooltip, popover, modal, toast.
- States: hidden, opening, visible, submitting, dismissing.
- Usage: add context without obscuring essential content.
- Anti-patterns: clipped content, hover-only essential information, focus theft.
- Accessibility: correct role, keyboard dismissal, sufficient contrast, usable at zoom and reflow.