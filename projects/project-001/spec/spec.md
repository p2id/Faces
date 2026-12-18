Project: project-001
Date: 2026-12-18
Purpose: Generic, neutral product interface for reviewing structured information and taking clear, low-risk actions.

Surfaces:
- Workspace: navigation, page header, metrics, filters, results.
- Detail view: title, properties, history, contextual actions.
- Overlay: dialog, toast, tooltip, inline alert.
- Narrow view: collapsed navigation, stacked content, bottom action group.

Sections:
1. Global shell
2. Page header
3. Summary metrics
4. Filter controls
5. Results collection
6. Feedback states
7. Detail view
8. Footer links

Real content examples:
- Title: “Overview”
- Description: “Review current activity and recent changes.”
- Actions: “Create item”, “Export”, “Reset filters”, “Close”
- Metrics: “Active items — 128”; “Pending review — 16”; “Completed — 842”; “Change rate — 7.4%”
- Search placeholder: “Search items”
- Filter: “Status”; options: “All statuses”, “Active”, “Pending”, “Complete”
- Columns: “Item”, “Status”, “Updated”, “Value”, “Actions”
- Rows: “Item 1042 — Active — Dec 18, 2026 — 84”; “Item 1041 — Pending — Dec 17, 2026 — 62”
- Empty message: “No items match the selected filters.”
- Error message: “Results could not be loaded. Try again.”
- Success message: “Item created successfully.”
- Confirmation: “Delete this item? This action cannot be undone.”
- Detail labels: “Status”, “Created”, “Last updated”, “Notes”
- Pagination: “Showing 1–20 of 128”

Content rules:
- Use sentence case, direct labels, explicit units, and unambiguous dates.
- Pair icons with accessible names and do not use color as the only state signal.
- Avoid ambiguous, promotional, deceptive, or emotional wording.