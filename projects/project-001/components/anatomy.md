Shared anatomy:
- Shell: header, navigation, main region, optional complementary region, footer.
- Content block: eyebrow, heading, supporting text, controls, content, feedback.
- Control: accessible name, value, affordance, state indicator, focus treatment.
- Collection item: title, summary, metadata, status, primary action, optional overflow action.
- Overlay: backdrop, panel, heading, content, action group, close control.

Variants:
- Density: compact, comfortable.
- Emphasis: primary, secondary, quiet.
- Content: short, standard, extended.
- Layout: stacked, inline, grid, split.
- Status: neutral, informative, positive, caution, negative.

States:
- Every interactive element supports default, hover where applicable, pressed, focus-visible, disabled, loading, selected where applicable, invalid where applicable, and error recovery where applicable.
- Containers support default, loading, empty, unavailable, and error where applicable.

Usage:
- Use one visual hierarchy and one primary action per region.
- Keep labels specific, predictable, and action-oriented.
- Group related information with consistent spacing.
- Place feedback adjacent to affected content.
- Prefer progressive disclosure for dense content.

Anti-patterns:
- Do not use decorative elements as functional controls.
- Do not hide essential information behind hover or color.
- Do not combine unrelated actions in one control.
- Do not rely on motion without a static alternative.
- Do not truncate critical labels, errors, or statuses.

Accessibility:
- Use semantic markup and a logical heading hierarchy.
- Preserve keyboard order and visible focus.
- Provide accessible names and state announcements.
- Maintain AA contrast and 44px targets.
- Support zoom, reflow, reduced motion, screen readers, and keyboard-only operation.