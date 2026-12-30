Product: generic reusable interface
Date: 2026-12-30
Project: project-001

Surfaces:
- Application shell: header, navigation, content, footer.
- Collection: title, search, filters, results, pagination.
- Detail: title, metadata, grouped fields, actions.
- Feedback: loading, empty, validation, success, and error messaging.

Sections:
1. Header: product label, page title, primary action.
2. Navigation: current location and available destinations.
3. Content: task controls, results, details, and related actions.
4. Footer: supporting links and status information.

Real content examples:
- Title: “Items”
- Description: “Review and manage available items.”
- Search label: “Search items”
- Filter label: “Status”
- Options: “All”, “Active”, “Archived”
- Primary action: “Add item”
- Columns: “Name”, “Status”, “Updated”, “Actions”
- Empty message: “No items match these filters.”
- Error message: “Items could not be loaded. Try again.”
- Success message: “Item archived.”

Content rules:
- Use sentence case, specific labels, concise helper text, and actionable errors.
- Preserve entered values after recoverable errors.
- Never use color as the only status signal.