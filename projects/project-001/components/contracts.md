Button
- Anatomy: label, optional icon, focus ring, loading indicator.
- Variants: primary, secondary, quiet, destructive, icon-only.
- States: default, hover, focus-visible, pressed, disabled, loading.
- Usage: use one primary action per region; use explicit verbs.
- Anti-patterns: vague labels, unnamed icon-only controls, unexplained disabled actions, competing primaries.
- Accessibility: native button semantics, 44px target, visible focus, announced loading and completion.

Input and filter control
- Anatomy: label, control, hint, error, clear action.
- Variants: search, select, date range, text, compact.
- States: empty, filled, focus, open, invalid, disabled, loading.
- Usage: label each control; expose active filter count and clear-all.
- Anti-patterns: placeholder-only labels, hidden reset, color-only validation, uncontrolled truncation.
- Accessibility: programmatic label, hint/error association, keyboard operation, grouped related controls.

Tabs
- Anatomy: tab list, tab, selected indicator, associated panel.
- Variants: standard, compact, scrollable.
- States: default, hover, focus, selected, disabled, overflow.
- Usage: switch between peer views while preserving context.
- Anti-patterns: tabs used as unrelated navigation, unlabeled icons, unclear automatic switching.
- Accessibility: correct tab semantics, arrow-key navigation, exposed selected state.

Summary card
- Anatomy: label, value, supporting text, optional trend, optional action.
- Variants: metric, status, interactive.
- States: default, hover, focus, selected, loading, unavailable.
- Usage: present one concise metric and a path to detail.
- Anti-patterns: dense paragraphs, unexplained abbreviations, color-only trends.
- Accessibility: meaningful reading order, textual trend, link/button semantics when interactive.

Results table/card
- Anatomy: selection control, primary label, metadata, status, actions.
- Variants: table, stacked card, compact.
- States: loading, populated, empty, filtered-empty, error, partial, selected.
- Usage: stable column order; provide a clear detail action.
- Anti-patterns: clipped essential text, ambiguous row actions, inaccessible sortable headers.
- Accessibility: header and sort relationships, keyboard actions, equivalent card content.

Alert, toast, and modal
- Anatomy: status icon, title/message, optional action, dismissal control.
- Variants: info, success, warning, error; confirmation, form, detail.
- States: entering, visible, submitting, validation-error, success, closing.
- Usage: alerts explain status; toasts confirm non-critical outcomes; dialogs interrupt only for decisions.
- Anti-patterns: toast-only critical errors, auto-dismissed validation, nested dialogs, unclear destructive consequences.
- Accessibility: suitable live region, dialog labels, focus management, Escape behavior, restored focus.