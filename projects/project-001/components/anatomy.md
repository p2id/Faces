# Component anatomy and usage

## Page shell
Anatomy: header, navigation, main region, optional footer, feedback region.
Variants: full navigation, collapsed navigation, focused detail.
States: loading, ready, empty, error, reduced-motion.
Usage: preserve page context and landmark consistency.
Anti-patterns: changing navigation position, hidden page context, trapped focus.
Accessibility: one main landmark, logical headings, skip link, labelled navigation.

## Summary card
Anatomy: title, value, supporting text, optional trend, optional action.
Variants: metric, status, linked, compact.
States: default, hover, selected, loading, unavailable.
Usage: show one clear measure or status.
Anti-patterns: dense paragraphs, unexplained abbreviations, decorative values presented as content.
Accessibility: meaningful heading, readable value, text equivalent for trends, keyboard access when actionable.

## Data list/table
Anatomy: toolbar, labels, rows, row actions, pagination, empty state.
Variants: table, stacked list, compact list.
States: loading, populated, sorted, filtered, selected, empty, no-results, error.
Usage: expose priority fields and retain filter context.
Anti-patterns: unlabeled icons, unprioritized overflow, destructive actions without confirmation.
Accessibility: table or list semantics, sort announcement, named row actions, keyboard access.

## Form section
Anatomy: heading, fields, hints, validation messages, action group.
Variants: single-column, two-column, progressive.
States: pristine, edited, submitting, invalid, saved, error.
Usage: group related fields, preserve values, summarize errors.
Anti-patterns: unexplained required fields, validation only after submission, unconfirmed reset.
Accessibility: fieldset and legend where appropriate, visible labels, error summary, focus on first invalid field.

## Empty/error state
Anatomy: heading, explanation, optional icon, recovery action.
Variants: no-content, no-results, filtered-empty, recoverable-error.
States: visible, retrying, restored.
Usage: explain the condition and provide the next useful action.
Anti-patterns: blame-oriented language, dead ends, competing decoration.
Accessibility: clear heading, readable message, actionable recovery, status announcement.