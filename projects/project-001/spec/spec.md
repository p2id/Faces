Project: project-001
Date: 2026-12-09
Purpose: Generic product experience for reviewing information, applying filters, viewing details, and completing a primary action.

Surfaces:
- App shell: navigation, title, utility actions, main region.
- Overview: summary metrics, recent activity, primary action.
- Collection: search, filters, results, sorting, pagination.
- Detail: summary, properties, related content, contextual actions.
- Form: grouped fields, validation, save and cancel actions.
- Feedback: notices, errors, confirmation dialog, completion status.

Sections:
- Header: title, supporting text, primary and secondary actions.
- Summary: 2–4 metric cards with label, value, and status.
- Filters: search, status selector, date range, clear action.
- Results: table or card list with loading, empty, error, and pagination states.
- Detail content: grouped properties, description, timeline, related records.
- Action area: save, cancel, edit, archive, retry.
- Footer: pagination, metadata, optional policy links.

Real content examples:
- Title: “Overview”
- Supporting text: “Review current activity and available actions.”
- Metric labels: “Open items”, “Completed”, “Needs review”
- Search placeholder: “Search records”
- Filter label: “Status”
- Filter values: “All”, “Active”, “Paused”, “Completed”
- Empty message: “No records match the selected filters.”
- Error message: “The information could not be loaded. Try again.”
- Primary action: “Create record”
- Confirmation title: “Archive this record?”
- Confirmation action: “Archive”
- Cancel action: “Cancel”

Content rules:
- Use concise, literal, sentence-case labels.
- State outcomes before implementation details.
- Confirm consequential or destructive actions.
- Preserve entered values after validation or loading failure.
- Do not expose internal identifiers or implementation details in visible copy.