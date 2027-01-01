Page shell:
- Anatomy: skip link, navigation, header, main landmark, optional aside, footer.
- Variants: persistent navigation, collapsed navigation, narrow content, wide content.
- States: loading, ready, offline, error.
- Usage: maintain consistent landmarks and heading hierarchy.
- Anti-patterns: multiple main landmarks, skipped heading levels, content hidden behind fixed navigation.
- Accessibility: skip link, logical DOM order, landmark labels, responsive reflow.

Action group:
- Anatomy: primary action, secondary actions, overflow menu, status feedback.
- Variants: inline, stacked, toolbar, destructive.
- States: default, focus-visible, disabled, loading, success, error.
- Usage: order actions by importance and group related actions.
- Anti-patterns: destructive action without warning, hiding the only action in overflow.
- Accessibility: meaningful names, logical keyboard order, announced status.

Data card:
- Anatomy: heading, supporting metadata, value or content, optional badge, action area.
- Variants: metric, summary, selectable, linked, loading.
- States: default, hover, focus-visible, selected, disabled, loading, error.
- Usage: keep content scannable; make the whole card interactive only when appropriate.
- Anti-patterns: nested links and buttons, excessive decoration, color-only status.
- Accessibility: heading association, clear reading order, non-color status indicator, visible focus.

Feedback region:
- Anatomy: status indicator, title or message, optional details, recovery action, dismiss action.
- Variants: inline, banner, toast, empty, error.
- States: entering, visible, dismissed, retrying, resolved.
- Usage: place feedback near its cause and retain critical messages.
- Anti-patterns: unexplained error codes, auto-dismissed critical errors, duplicate announcements.
- Accessibility: suitable live-region priority, sufficient contrast, text alternatives, keyboard-accessible recovery.