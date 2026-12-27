# Breakpoints and Rules

- Small: 0–599px. Single column, 16px gutters, full-width controls, compact header, collapsible navigation, stacked cards, scrollable tables, near-full-width dialogs.
- Medium: 600–1023px. 24px gutters, two-column grids where suitable, wrapped filters, collapsible or persistent navigation.
- Large: 1024–1439px. 32px gutters, persistent navigation, three-column cards, main-plus-aside detail layout, 1200px content maximum.
- Wide: 1440px+. Preserve a 1440px maximum; increase outer space rather than text measure.

Rules:
- Minimum interactive target is 44×44px.
- Preserve content order when stacking.
- Keep text measure between 45 and 80 characters.
- Move nonessential actions into accessible overflow; do not hide essential actions.
- Contain table scrolling within the table region.
- Prevent page-level horizontal overflow.
- Support 200% zoom and 400% reflow where applicable.
- Use intrinsic media dimensions and lazy-load below-the-fold media.
- Respect reduced-motion preferences.