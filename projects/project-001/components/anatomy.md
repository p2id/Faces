# Shared Anatomy and Interaction Rules

## Page Shell
Anatomy: header, navigation, main landmark, feedback region, footer.
Variants: standard, compact, constrained.
States: default, loading, error, offline.
Usage: establish hierarchy and predictable navigation.
Anti-patterns: competing page titles, skipped headings, content behind fixed UI.
Accessibility: landmarks, one primary heading, skip link, logical focus order.

## Filter Bar
Anatomy: search, filter controls, result count, reset action.
Variants: inline, wrapped, stacked.
States: default, active-filter, loading, disabled.
Usage: keep filtering controls near results.
Anti-patterns: unclear scope, unannounced reset effect, automatic destructive reset.
Accessibility: visible labels, grouped controls, announced result changes, keyboard menus.

## Results
Anatomy: count, sort control, collection, pagination or continuation.
Variants: list, grid, compact list.
States: loading, populated, empty, filtered-empty, error.
Usage: preserve stable order and clear scan paths.
Anti-patterns: layout shift, continuation without position feedback, inaccessible custom list controls.
Accessibility: list semantics, announced count, descriptive empty/error messages, keyboard access.

## Detail Panel
Anatomy: title, status, metadata, description, actions, related content.
Variants: inline, side panel, full page.
States: placeholder, loading, populated, editing, saving, saved, validation-error, error.
Usage: show context before actions and keep the primary action prominent.
Anti-patterns: action without context, hidden unsaved changes, silent content replacement.
Accessibility: heading hierarchy, readable line length, labeled sections, announced updates.

## Feedback Region
Anatomy: message, severity, optional recovery action.
Variants: inline, banner, toast, empty state.
States: informational, success, warning, error, dismissed.
Usage: state what happened and what can be done next.
Anti-patterns: generic error, transient critical information, duplicate announcements.
Accessibility: appropriate status or alert role, text plus non-color cue, accessible dismissal, reduced motion.

## Global Rules
- Prefer native semantics over custom interactions.
- Keep anatomy stable across variants.
- Use tokens for visual values.
- Provide visible focus, readable labels, and predictable keyboard behavior.
- Validate at 320px width, 200% zoom, keyboard-only input, and reduced-motion settings.