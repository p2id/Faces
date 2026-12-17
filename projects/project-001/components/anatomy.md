# Shared Anatomy

## Page shell
- Anatomy: navigation, main landmark, header, content region, footer.
- Variants: persistent navigation, compact navigation, narrow layout.
- States: default, loading, empty, error.
- Usage: provide predictable structure and navigation.
- Anti-patterns: competing page titles, skipped heading levels, hover-only content.
- Accessibility: landmarks, one primary heading, logical reading order, skip link.

## Overview surface
- Anatomy: header, summary metrics, filter row, activity list, feedback region.
- Variants: populated, empty, filtered, narrow.
- States: loading, populated, empty, refreshing, error.
- Usage: present summary before detailed content.
- Anti-patterns: ungrouped dense metrics, layout shifts during loading, filters without reset.
- Accessibility: region headings, labeled filters, announced updates, non-color status cues.

## Activity list
- Anatomy: heading, controls, rows, pagination or continuation control.
- Variants: standard, compact, selectable.
- States: loading, populated, empty, refreshing, error, selected.
- Usage: keep row structure consistent and expose local actions.
- Anti-patterns: ambiguous row actions, clipped narrow content, unbounded loading.
- Accessibility: semantic list or table, named rows, keyboard actions, exposed selection.

## Feedback region
- Anatomy: status indicator or text, message, optional action, optional dismiss control.
- Variants: inline, alert, toast.
- States: info, success, warning, error, dismissible.
- Usage: place feedback near affected content and retain it long enough to read.
- Anti-patterns: transient errors only, vague messages, color-only status.
- Accessibility: suitable live-region priority, clear text, recovery action, sufficient contrast.