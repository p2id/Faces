System anatomy:
- Frame: canvas, responsive container, navigation, main region, optional aside, feedback layer.
- Header: context title, navigation toggle, primary action, secondary actions.
- Content: page title, supporting description, controls, primary content, secondary content.
- Collection: heading, search/filter row, result summary, rows/cards, empty/error state.
- Detail: title, status, metadata, description, related content, actions.
- Form: field groups, labels, help text, validation, action footer.
- Feedback: inline message, banner, toast, confirmation dialog.

Variants:
- Density: comfortable, compact.
- Layout: single-column, split-view, grid.
- Navigation: expanded, collapsed.
- Content: populated, empty, loading, filtered-empty, error.
- Action emphasis: primary, secondary, destructive.

States:
- Global: loading, ready, empty, filtered-empty, offline, degraded, error.
- Interaction: hover, focus-visible, pressed, selected, disabled, read-only.
- Submission: pristine, dirty, validating, submitting, submitted, submission-error.
- Visibility: visible, hidden, expanded, collapsed, entering, exiting.

Usage:
- Use one clear heading and primary action per surface.
- Preserve alignment, spacing, labels, and action placement.
- Use progressive disclosure for secondary detail.
- Keep essential content available at every breakpoint.
- Use semantic tokens rather than local color values.

Anti-patterns:
- Unlabelled controls or unnamed icons.
- Multiple competing primary actions.
- Placeholder-only instructions.
- Meaning conveyed by color, motion, or position alone.
- Layout shifts from late content or validation.
- Irreversible actions without confirmation or recovery.
- Dense content that fails zoom, reflow, or keyboard use.

Accessibility:
- Use semantic landmarks and logical heading order.
- Expose names, roles, values, descriptions, and states programmatically.
- Meet WCAG 2.2 AA contrast and keyboard targets.
- Maintain visible focus and 44px minimum targets.
- Support screen readers, 200% zoom, 320px reflow, reduced motion, and live updates.
- Preserve focus during dialogs, menus, validation, and asynchronous state changes.