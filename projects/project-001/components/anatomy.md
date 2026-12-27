# Surface Anatomy

## Page shell
- Anatomy: skip link, header, navigation, main landmark, optional aside, footer.
- Variants: full navigation, compact navigation, detail layout.
- States: default, loading, empty, error, offline.
- Usage: establish predictable landmarks and preserve primary actions.
- Anti-patterns: repeated page headings, hover-only navigation, inaccessible collapsed menus.
- Accessibility: skip link, labelled landmarks, logical focus order, persistent page title.

## Overview
- Anatomy: title block, action group, summary cards, filters, activity list.
- Variants: default, filtered, empty, loading.
- States: ready, loading, partial, empty, error.
- Usage: present status and next actions.
- Anti-patterns: ungrouped metrics, unexplained abbreviations, focus-moving auto-refresh.
- Accessibility: region headings, list/table semantics, non-disruptive announcements.

## Detail
- Anatomy: breadcrumb, title, status, metadata, primary action, content sections, related content.
- Variants: read-only, editable, compact.
- States: loading, ready, invalid, saving, saved, error.
- Usage: provide context before actions and separate destructive actions.
- Anti-patterns: color-only status, hidden metadata, ambiguous destructive actions.
- Accessibility: descriptive title, text status, grouped fields, announced save result.

## Search and filters
- Anatomy: search field, filter controls, active chips, result summary, result list, pagination.
- Variants: simple search, advanced filter, no-filter state.
- States: idle, typing, loading, results, no-results, error.
- Usage: retain query and filters while navigating results.
- Anti-patterns: icon-only search, filters without reset, silent result replacement.
- Accessibility: labelled search landmark, announced result count, keyboard-accessible filters, managed focus.

## Feedback
- Anatomy: status marker, message, optional action, dismiss control.
- Variants: inline, banner, toast, dialog.
- States: info, success, warning, error, dismissing.
- Usage: place feedback near affected content; reserve toasts for nonblocking confirmation.
- Anti-patterns: transient critical errors, jargon, competing toasts, color-only meaning.
- Accessibility: suitable live-region priority, adequate duration, dismissal control, persistent critical errors.