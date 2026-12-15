# Interface anatomy and usage

## Shell
Anatomy: page frame, header, navigation, main, optional complementary panel, feedback layer.
Variants: full navigation, compact navigation, narrow layout.
States: default, loading, offline, error.
Usage: establish hierarchy and preserve the primary task.
Anti-patterns: competing titles, hidden primary actions, loading layout shifts.
Accessibility: landmarks, skip link, logical order, persistent focus.

## Workspace
Anatomy: heading, description, metrics, controls, results, detail.
Variants: list, grid, split, single-column.
States: populated, filtered, empty, loading, error.
Usage: group related information and expose the next useful action.
Anti-patterns: unexplained abbreviations, silent updates, excessive density.
Accessibility: heading hierarchy, labeled regions, status announcements, keyboard-complete operation.

## Controls
Anatomy: search, filters, sort, view switcher, reset.
Variants: inline, stacked, compact.
States: empty, active, open, disabled, loading, invalid.
Usage: place controls near the results they affect.
Anti-patterns: hidden active filters, silent content changes, ambiguous reset scope.
Accessibility: visible labels, expanded and selected states, clear keyboard order, non-color activity cues.

## Results
Anatomy: result count, cards or table, selection cue, pagination or load control.
Variants: card collection, table, responsive list.
States: loading, populated, empty, filtered-empty, error, selected.
Usage: preserve stable ordering and concise metadata.
Anti-patterns: unrecoverable infinite loading, duplicated actions, ambiguous selection.
Accessibility: semantic collection/table structure, result announcements, descriptive names, preserved focus.

## Feedback
Anatomy: message, severity, recovery action, optional dismiss control.
Variants: inline, page-level, toast, dialog.
States: informational, warning, error, success, retrying, resolved.
Usage: state what happened, affected scope, and next action.
Anti-patterns: blame-oriented language, unexplained codes, disappearing recovery actions.
Accessibility: suitable live-region priority, sufficient contrast, text alternatives, persistent critical information.