Page anatomy:
- App shell: header, navigation, main region, optional detail region, notification layer.
- Header: product label, navigation toggle, utility actions.
- Main: breadcrumb, heading, controls, summary, results, pagination.
- Detail region: title, metadata, status, primary action, related information.
- Notification layer: alerts near affected content; toasts outside reading flow.
- Overlay layer: backdrop, dialog surface, title, body, actions.

Variants:
- Overview: summary plus results.
- Filtered: active filter summary plus matching results.
- Empty: explanation plus next action.
- Error: recovery message plus retry.
- Detail: focused content with return path.
- Compact: reduced navigation and stacked content.

States:
- Loading: preserve layout with skeletons and progress.
- Ready: show complete content and available actions.
- Empty: explain absence and provide a useful next step.
- No-match: preserve criteria and provide "Clear all".
- Error: identify scope, recovery guidance, and retry.
- Disabled: retain label and explain unavailable action when needed.
- Offline or delayed: show non-blocking status without implying completion.
- Success: confirm completion with concise status text.

Usage:
- Use one page heading and clear section headings.
- Keep primary actions near related content.
- Use progressive disclosure for secondary details.
- Preserve entered values during validation and loading.
- Keep labels stable across responsive layouts.

Anti-patterns:
- Competing headings or duplicated navigation.
- Essential actions available only on hover.
- Layout shifts from late content, validation, or icons.
- Dense controls without grouping or spacing.
- State conveyed only by hue, animation, or position.
- Destructive actions adjacent to primary actions without separation.
- Empty screens without explanation or recovery.

Accessibility:
- Use semantic landmarks and logical heading order.
- Maintain keyboard access and visible focus on every surface.
- Provide equivalent table, card, visual, and text representations.
- Meet WCAG 2.2 AA contrast and target-size requirements.
- Respect zoom, reduced motion, forced colors, and assistive-technology announcements.
- Ensure overlays restore focus and never strand keyboard navigation.