# Component Contracts
- Button
  - Anatomy: label, optional icon, optional loading indicator.
  - Variants: primary, secondary, quiet, destructive, icon-only.
  - States: default, hover, focus-visible, pressed, disabled, loading.
  - Usage: one primary action per region; label states the result.
  - Anti-patterns: vague labels, unnamed icon-only controls, low-contrast disabled text.
  - Accessibility: native button, visible focus, busy state, 44px target.

- Field
  - Anatomy: label, control, hint, validation message.
  - Variants: text, search, select, checkbox, radio, switch.
  - States: empty, filled, focused, invalid, valid, disabled, read-only.
  - Usage: persistent label; link hint and error to the control.
  - Anti-patterns: placeholder-only labels, color-only validation, unexpected changes.
  - Accessibility: programmatic name, descriptions, keyboard operation, clear errors.

- Card
  - Anatomy: container, heading, supporting content, optional action.
  - Variants: plain, interactive, selected, outlined.
  - States: default, hover, focus, selected, disabled, loading.
  - Usage: group related information; make the whole card interactive only when useful.
  - Anti-patterns: competing nested links, decorative overload, hidden critical content.
  - Accessibility: meaningful heading, logical order, visible focus.

- Table/List
  - Anatomy: caption, controls, headers, rows/items, status, pagination.
  - Variants: table, compact table, list, stacked mobile list.
  - States: loading, empty, populated, selected, error, no-results.
  - Usage: tables for comparison; lists for independent records.
  - Anti-patterns: layout tables, truncated essential values, inaccessible row actions.
  - Accessibility: headers and relationships, keyboard actions, announced result count.

- Dialog
  - Anatomy: backdrop, title, content, actions, close control.
  - Variants: confirmation, form, informational.
  - States: closed, opening, open, submitting, validation-error, closing.
  - Usage: interrupt only for focused decisions or tasks.
  - Anti-patterns: nested dialogs, destructive default action, lost entered data.
  - Accessibility: labelled dialog, focus trap, escape support, focus restoration.

- Feedback
  - Anatomy: status indicator or text, message, optional action, dismiss control.
  - Variants: inline, alert, toast, empty, error, loading.
  - States: entering, visible, retrying, dismissed, resolved.
  - Usage: explain status and next step; preserve context.
  - Anti-patterns: unexplained spinners, auto-dismissed errors, color-only meaning.
  - Accessibility: suitable live-region priority and text equivalents.