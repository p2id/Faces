# Component contracts

## Button
Anatomy: label, optional icon, focus ring, optional progress indicator.
Variants: primary, secondary, tertiary, destructive, icon-with-label.
States: default, hover, pressed, focus-visible, disabled, loading, success, destructive.
Usage: use one primary action per region; use clear verbs.
Anti-patterns: unnamed icon-only controls, vague labels, competing primary actions.
Accessibility: native button semantics, 44px target, visible focus, announced loading status.

## Form field
Anatomy: label, control, hint, error, required indicator.
Variants: text, search, number, textarea, select.
States: empty, focused, filled, invalid, valid, disabled, read-only.
Usage: place labels above controls; keep errors near their fields.
Anti-patterns: placeholder-only labels, color-only errors, unexpected value clearing.
Accessibility: programmatic label and description, error association, keyboard operation.

## Card
Anatomy: heading, metadata, content, status, action area.
Variants: standard, selectable, compact, loading.
States: default, hover, selected, focus-visible, disabled, loading.
Usage: make selectable cards one coherent target.
Anti-patterns: conflicting nested targets, decoration-heavy layouts, hidden essential content.
Accessibility: semantic heading, accessible name, keyboard selection, non-color selection cue.

## Table
Anatomy: caption or heading, column headers, rows, cells, status, pagination.
Variants: compact, standard, responsive-card.
States: loading, populated, empty, error, row-hover, row-selected, sortable.
Usage: use for comparable structured values.
Anti-patterns: layout tables, unlabeled icon columns, hidden critical narrow-screen values.
Accessibility: table semantics, sort state, selection announcement, labeled responsive alternative.

## Dialog
Anatomy: title, description, content, actions, close control.
Variants: confirmation, form, informational.
States: closed, opening, open, submitting, success, error.
Usage: use for focused decisions or short tasks.
Anti-patterns: dialogs for simple navigation, stacked dialogs, unexplained destructive actions.
Accessibility: named dialog, focus containment and restoration, Escape support, clear actions.

## Toast
Anatomy: status icon, message, optional action, dismiss control.
Variants: success, info, warning, error.
States: entering, visible, dismissing, action-available.
Usage: provide concise supplemental feedback; duplicate durable status in-page.
Anti-patterns: auto-dismissed critical errors, toast-only validation, excessive stacking.
Accessibility: suitable status or alert semantics, readable duration, dismissible content.

## Tabs
Anatomy: tab list, tab, selected indicator, tab panel.
Variants: standard, compact.
States: default, selected, hover, focus-visible, disabled.
Usage: use for peer views with stable labels.
Anti-patterns: using tabs as a stepper, unexplained icons, contextless panels.
Accessibility: tablist, tab, tabpanel semantics; selected state; arrow-key navigation.