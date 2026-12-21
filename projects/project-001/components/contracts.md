Button
- Anatomy: label, optional icon, focus ring, loading indicator.
- Variants: primary, secondary, quiet, destructive.
- States: default, hover, focus-visible, pressed, disabled, loading, success, error.
- Usage: provide one clear primary action per region; use specific verbs.
- Anti-patterns: unnamed icon-only control; ambiguous labels; disabled low-contrast text.
- Accessibility: native button semantics, keyboard activation, 44px target, announced loading and result.

Text input
- Anatomy: visible label, control, hint, error, optional leading icon.
- Variants: text, search, multiline.
- States: empty, filled, focused, invalid, valid, disabled, read-only, loading.
- Usage: retain labels and place validation near the control.
- Anti-patterns: placeholder-only labeling; clearing entered content without confirmation.
- Accessibility: programmatic label and description, error association, suitable autocomplete.

Dialog
- Anatomy: title, description, content, action group, close control.
- Variants: informational, confirmation, form.
- States: closed, opening, open, submitting, success, error, closing.
- Usage: interrupt only for focused decisions; provide cancellation and recovery.
- Anti-patterns: nested dialogs; destructive default action; focus trap without Escape.
- Accessibility: dialog labeling, focus containment, Escape support, focus restoration.

List/table
- Anatomy: heading or caption, controls, headers, rows, empty/error region.
- Variants: list, data table, selectable list.
- States: loading, populated, sorted, filtered, selected, empty, error.
- Usage: expose sort/filter status and preserve context.
- Anti-patterns: unlabeled row actions; unexplained overflow; unstable ordering.
- Accessibility: header associations, row names, keyboard actions, update announcements.