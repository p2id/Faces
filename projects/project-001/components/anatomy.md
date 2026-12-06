# Shared Anatomy and Interaction Rules

## Shell
- Anatomy: skip link, navigation, main region, status region, footer.
- Variants: expanded, collapsed, compact.
- States: default, loading, offline, restricted.
- Usage: provide stable structure and predictable navigation.
- Anti-patterns: changing navigation order, hidden current location, unnecessary nested scrolling.
- Accessibility: landmarks, skip link, current-location state, logical tab order.

## Controls
- Anatomy: label, input surface, affordance, helper or validation text.
- Variants: filled, outlined, compact, full-width.
- States: default, hover, focus-visible, active, disabled, invalid, loading.
- Usage: expose clear choices and preserve context after updates.
- Anti-patterns: low-contrast placeholders, unnamed icons, small targets, unexpected repositioning.
- Accessibility: 44px minimum target, visible focus, programmatic labels, non-color state cues.

## Feedback
- Anatomy: status icon, message, detail, optional action, dismissal.
- Variants: inline, banner, toast, dialog, progress.
- States: informative, positive, caution, negative, loading, complete.
- Usage: place feedback near its cause and provide recovery guidance.
- Anti-patterns: generic failure text, disappearing critical errors, obscuring notification stacks, motion-only feedback.
- Accessibility: suitable live-region priority, text equivalents, persistent critical feedback, reduced-motion support.

## Content Collection
- Anatomy: heading, controls, result count, collection, empty/error state, pagination.
- Variants: list, grid, table, compact list.
- States: populated, filtered, no-results, empty, loading, error, partial.
- Usage: keep controls near results and retain active filter context.
- Anti-patterns: silent filter clearing, unlabeled pagination, empty screens without a next action.
- Accessibility: headings, result announcements, labelled controls, ordered reading flow, keyboard access.

## Global Rules
- Prefer semantic HTML before ARIA.
- Give every interactive element a visible or programmatic name.
- Preserve context and provide recovery for every applicable state.
- Do not rely on color, motion, sound, or position alone.
- Keep visual hierarchy, keyboard order, and screen-reader order aligned.