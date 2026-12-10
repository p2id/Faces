# Shared Anatomy and Composition

## Page shell
- Anatomy: header, navigation, page header, control row, content, secondary region, footer.
- Variants: full-width, centered, split-pane, compact.
- States: default, loading, empty, error, offline.
- Usage: establish hierarchy and predictable navigation.
- Anti-patterns: multiple page titles, hidden primary action, unbounded content.
- Accessibility: landmarks, one primary heading, logical order, skip link.

## Form section
- Anatomy: heading, description, field groups, validation summary, action row.
- Variants: single-column, two-column, progressive disclosure.
- States: pristine, edited, validating, invalid, saved, blocked.
- Usage: group related inputs and expose completion status.
- Anti-patterns: unlabeled groups, unclear required indicators, submission-only errors.
- Accessibility: fieldset and legend where appropriate, exposed required state, linked summary.

## Collection view
- Anatomy: title, count, search, filters, sort, view switcher, results, pagination.
- Variants: card grid, list, table, compact mobile list.
- States: loading, populated, filtered-empty, globally-empty, error.
- Usage: scan, narrow, and open content.
- Anti-patterns: uncleared filters, unannounced reorder, positionless pagination.
- Accessibility: announce result changes, preserve focus, expose filters and sort.

## Detail view
- Anatomy: breadcrumb, title, status, metadata, summary, sections, related items, actions.
- Variants: read-only, editable, side-panel, full-page.
- States: loading, ready, editing, saving, saved, invalid, error.
- Usage: present one complete, scannable record.
- Anti-patterns: actions detached from context, hover-only metadata, irreversible action without confirmation.
- Accessibility: heading hierarchy, descriptive landmarks, contextual action names, explicit confirmation.