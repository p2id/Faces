Global anatomy:
- App shell: header, navigation, main landmark, feedback region, footer.
- Workspace: context bar, heading group, controls, content region, action region.
- Content item: title, metadata, status, primary affordance, optional overflow control.
- Feedback: semantic status, explanation, recovery action.
- Overlay: scrim, container, heading, content, actions, close control.

Variants:
- Density: comfortable, compact.
- Layout: single-column, split-pane, data-grid.
- Emphasis: neutral, informative, positive, caution, negative.
- Action hierarchy: primary, secondary, tertiary, destructive.
- Content mode: populated, loading, empty, error.

States:
- default, hover, pressed, focus-visible, selected, expanded, collapsed, disabled, readonly, loading, success, invalid, error, unavailable.
- State transitions preserve layout, context, labels, and action discoverability.

Usage:
- Begin with the goal and one clear primary action.
- Group related information visually and semantically.
- Keep labels stable across states.
- Use progressive disclosure for secondary detail.
- Provide explicit loading, empty, error, and completion content.

Anti-patterns:
- Ambiguous hierarchy or duplicate primary actions.
- Dense ungrouped content without responsive behavior.
- Placeholder-only labels or unexplained icons.
- Color-only status communication.
- Automatic motion, surprise navigation, or irreversible action without confirmation.
- Clipped, overlapping, or unnecessarily horizontally scrolling content.

Accessibility:
- Use semantic landmarks, headings, lists, tables, and native controls.
- Maintain WCAG 2.2 AA contrast and visible focus.
- Support keyboard, touch, zoom, reflow, reduced motion, and assistive technology.
- Associate labels, hints, errors, and status updates programmatically.
- Keep focus order logical and restore focus after overlays close.
- Provide text alternatives and avoid anthropomorphic or human-like imagery.