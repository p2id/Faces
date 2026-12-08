# Interface Anatomy

## Global Shell
- Anatomy: skip link, header, navigation, main, optional complementary region, footer.
- Variants: expanded, collapsed, mobile.
- States: default, navigation-open, navigation-closed, focus-visible.
- Usage: keep navigation order stable; begin main with the page heading.
- Anti-patterns: competing navigation systems, hidden focus targets, fixed regions obscuring content.
- Accessibility: landmarks, skip link, logical tab order, keyboard operation, announced expanded state.

## Page Header
- Anatomy: context, title, supporting text, action group.
- Variants: standard, compact, detail.
- States: default, loading, action-disabled.
- Usage: state purpose first; place actions beside the title on wide layouts.
- Anti-patterns: purposeless decoration, excessive primary actions, clipped labels.
- Accessibility: one clear heading, descriptive actions, preserved responsive order.

## Summary Region
- Anatomy: metric label, value, detail, trend or status.
- Variants: one-column, two-column, grid.
- States: loading, populated, unavailable, error.
- Usage: show decision-relevant metrics and define units in text.
- Anti-patterns: unexplained abbreviations, color-only trends, false precision, unnecessary animation.
- Accessibility: readable labels and values, textual status, stable loading layout.

## Content Region
- Anatomy: toolbar, filters, list or grid, pagination, feedback region.
- Variants: list, grid, detail, split view.
- States: loading, populated, empty, filtered-empty, error.
- Usage: maintain a clear relationship between controls and affected content.
- Anti-patterns: filters without reset, hidden sort order, unexplained empty space, inaccessible overflow.
- Accessibility: grouped controls, announced result changes, visible focus, logical order, usable zoom and reflow.

## Feedback Region
- Anatomy: status icon, concise message, detail, recovery action.
- Variants: inline, banner, toast, dialog.
- States: informative, success, warning, error, dismissed.
- Usage: explain condition, affected area, and available next action.
- Anti-patterns: blame-oriented language, implementation details, color-only status, irreversible action without confirmation.
- Accessibility: suitable live-region behavior, sufficient contrast, persistent important information, keyboard-operable recovery.