Global anatomy:
- Shell: navigation region, main region, optional complementary region, footer.
- Header: context, page title, supporting text, action group.
- Content section: heading, description, content container, status or empty treatment.
- Collection: controls, result summary, items, pagination.
- Feedback: status indicator, message, recovery action, dismissal control.
- Dialog: backdrop, modal surface, heading, body, action row.

Variants:
- Density: comfortable, compact.
- Layout: single-column, split-column, grid, stacked-mobile.
- Content: populated, empty, loading, error, offline.
- Emphasis: neutral, highlighted, critical.

States:
- Resting: stable content and available actions.
- Focused: visible keyboard focus with preserved context.
- Processing: progress indication without geometry change.
- Completed: confirmation or updated content.
- Blocked: clear reason and next action.
- Unavailable: disabled control with explanation where useful.

Usage:
- Compose semantic regions before decorative containers.
- Keep hierarchy as title, context, content, actions.
- Use one clear reading order and primary action.
- Preserve anatomy while changing density or layout.

Anti-patterns:
- Containers without grouping purpose.
- Hidden actions at narrow widths.
- Truncated essential labels.
- Nested dialogs or competing alerts.
- Mixed interaction patterns for equivalent controls.
- Layout shifts from late status, media, or validation content.

Accessibility:
- Use landmarks and ordered headings.
- Maintain logical DOM and focus order across responsive variants.
- Expose state changes programmatically.
- Provide text alternatives for meaningful visuals.
- Maintain contrast, target size, keyboard support, zoom, and reduced-motion behavior.
- Give every actionable region a unique accessible name.