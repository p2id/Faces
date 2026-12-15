# Product experience specification
Date: 2026-12-15
Project: project-001

## Surfaces
- Workspace: overview, controls, results, detail.
- Dialog: create, edit, archive confirmation.
- Feedback: inline messages, banners, toasts, empty and error states.
- Narrow layout: stacked content with persistent primary action.

## Sections
1. Header: product label, page title, utility actions.
2. Summary: heading, description, metrics.
3. Controls: search, filters, sort, view switcher.
4. Results: cards or table with status and actions.
5. Detail: selected item summary and attributes.
6. Actions: primary, secondary, destructive.
7. Feedback: loading, empty, success, warning, error.

## Real content examples
- Title: “Overview”
- Description: “Review current items and update their details.”
- Search: “Search items”
- Filter: “Status”; values “All”, “Active”, “Paused”, “Archived”
- Metrics: “Total items”, “Active items”, “Updated today”
- Items: “Quarterly planning”, “Release checklist”, “Content review”
- Actions: “Create item”, “Export view”, “Archive item”
- Empty: “No items match these filters.”
- Error: “We couldn’t load this view. Try again.”
- Confirmation: “Archive this item? Archived items remain available in the archive.”

## Content rules
- Use concise sentence case and explicit labels.
- Preserve entered values after validation errors.
- Explain destructive consequences before confirmation.
- Use neutral, factual feedback without urgency or blame.