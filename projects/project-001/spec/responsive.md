Breakpoints:
- xs: 0–479px
- sm: 480–767px
- md: 768–1023px
- lg: 1024–1439px
- xl: 1440px+

Rules:
- xs: one column, 16px page padding, full-width primary action, collapsed navigation, bottom action area.
- sm: one column, 20px page padding, wrapping controls, stacked cards.
- md: 12-column grid, 24px padding, optional two-column workspace, compact navigation.
- lg: 12-column grid, 32px padding, persistent navigation, 1200px maximum content width.
- xl: preserve maximum content width and increase whitespace without enlarging controls excessively.
- Tables scroll horizontally below lg; preserve headers and row context.
- Dialogs use 16px viewport insets below md and constrained width from md upward.
- Drawers are full-width below sm and 360–480px wide from sm upward.
- Reduce display typography below md; preserve body size and readable line height.
- Use token spacing only; avoid arbitrary breakpoint values.
- Touch targets remain at least 44×44px.
- Support portrait and landscape without clipping or overlap.