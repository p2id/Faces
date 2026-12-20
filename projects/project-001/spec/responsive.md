Breakpoints:
- xs: 0–479px
- sm: 480–767px
- md: 768–1023px
- lg: 1024–1279px
- xl: 1280px+

Rules:
- xs/sm: one column, 16px page padding, collapsed navigation, stacked fields, full-width primary actions.
- md: optional two-column layout, 24px page padding, compact navigation.
- lg/xl: centered container capped at 1200px, 32px page padding, persistent navigation where space permits.
- Keep primary action visible; move secondary actions to overflow below md.
- Convert tables to labeled stacked rows below md; preserve reading order.
- Stack filters below md; use disclosure or drawer when constrained.
- Use full-width dialogs with 16px inset on xs/sm; bounded dialogs from md.
- Use one card column at xs, two when minimum readable width permits, more only when content remains legible.
- Reduce display type one step below md; preserve hierarchy.
- Maintain minimum 44×44px targets at every breakpoint.
- Do not hide essential information at smaller widths.