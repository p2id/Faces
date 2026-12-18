Global shell
- Anatomy: navigation region, content region, utility region, footer.
- Variants: expanded, compact, narrow.
- States: loading, ready, reduced-navigation, offline, error.
- Usage: keep landmarks and navigation stable.
- Anti-patterns: hidden current location, layout shifts, hover-only essential actions.
- Accessibility: skip link, landmarks, logical headings, keyboard navigation.

Page header
- Anatomy: eyebrow, title, description, action group.
- Variants: standard, compact, detail.
- States: default, loading, action-disabled, error.
- Usage: state purpose first; keep actions near the title.
- Anti-patterns: multiple page headings, unexplained abbreviations, ambiguous action labels.
- Accessibility: one h1, associated supporting text, named actions.

Metric card
- Anatomy: label, value, change indicator, period, optional link.
- Variants: neutral, positive, caution, negative, loading.
- States: default, hoverable, focus-visible, loading, unavailable.
- Usage: one measurable concept per card; include period and unit.
- Anti-patterns: unexplained percentages, color-only trends, unsupported decorative values.
- Accessibility: read value and context as one label; provide text equivalent for trends.

Filter bar
- Anatomy: search, select controls, date control, reset action, active-filter summary.
- Variants: inline, wrapped, drawer.
- States: default, active, loading, invalid, disabled.
- Usage: show applied filters; make reset discoverable; preserve selections during refresh.
- Anti-patterns: silent changes, unrelated reset behavior, unlabeled controls.
- Accessibility: grouped controls, announced active-filter count, visual and keyboard order alignment.

Empty/error state
- Anatomy: status symbol, title, explanation, recovery action.
- Variants: first-use empty, filtered empty, unavailable, recoverable error.
- States: default, retrying, resolved.
- Usage: explain the condition and available next action.
- Anti-patterns: blame-oriented copy, dead ends, meaning conveyed by decoration alone.
- Accessibility: clear heading, concise explanation, focusable recovery action, dynamic announcement.

Overlay/feedback
- Anatomy: backdrop or placement region, message container, close/action controls.
- Variants: dialog, toast, tooltip, inline alert.
- States: hidden, opening, visible, closing, dismissed.
- Usage: match interruption to consequence; keep transient feedback non-blocking.
- Anti-patterns: overlapping overlays, disappearing essential instructions, tooltip-only requirements.
- Accessibility: correct role, focus behavior, escape support, reduced motion, adequate contrast and timing.