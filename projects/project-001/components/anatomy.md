# Anatomy and Composition
- Shell: header, navigation, main landmark; navigation collapses at xs/sm.
- Header: product label, page context, utility actions; keep the primary task visible.
- Navigation: grouped links, selected indicator, collapse control; preserve context.
- Toolbar: search, filters, sort, primary action; wrap before clipping.
- Field: label, control, hint, validation message.
- Button: label first; icon supports meaning; loading does not replace the label.
- Card: heading, summary, metadata, action; consistent padding and hierarchy.
- Table: caption, headers, rows, status, pagination; stack records below md.
- Badge: short status label; add text when meaning is not obvious.
- Alert/Toast: status, message, optional action, dismiss control.
- Dialog: title, concise explanation, focused controls, explicit actions.
- Empty/Error: condition, explanation, safe next action; avoid ambiguity.

## Variants
- Density: comfortable, compact.
- Content: short, standard, expanded.
- Surface: flat, outlined, raised.
- Interaction: static, interactive, selected, disabled.
- Feedback: inline, persistent, transient.

## States
- Rest, hover, focus-visible, pressed, selected, loading, valid, invalid, disabled, empty, error, resolved.

## Usage
- Use spacing, typography, and contrast to establish hierarchy.
- Keep one dominant action per region.
- Progressively disclose advanced filters and low-frequency details.
- Preserve content order across responsive layouts.
- Prefer text labels over symbol-only controls.

## Anti-patterns
- Do not rely on color, position, animation, or shape alone.
- Do not combine unrelated actions into one control.
- Do not truncate essential labels, statuses, errors, or values.
- Do not use placeholder text as the only instruction.
- Do not use decorative motion, auto-advancing content, or inaccessible overlays.

## Accessibility
- Give each landmark, heading, control, status, and dialog a meaningful name or relationship.
- Keep keyboard focus visible and predictable.
- Expose state changes programmatically and announce material updates.
- Support 320px width, 200% zoom, and reduced-motion settings.
- Maintain 44×44px touch targets with adequate separation.