Breakpoints:
- xs: 0–359px
- sm: 360–767px
- md: 768–1023px
- lg: 1024–1439px
- xl: 1440px+

Rules:
- Use fluid containers with 16px minimum inline padding and 1200px maximum content width.
- xs/sm: single column, stacked controls, full-width primary action, collapsible navigation.
- md: optional two-column content, shared control rows, persistent context.
- lg/xl: optional sidebar up to 280px, reading column 640–840px, supplementary panel up to 320px.
- Use at least 44×44px touch targets on coarse pointers.
- Allow wrapping; never truncate essential labels or errors.
- Convert dense tables to cards, prioritized columns, or horizontal scroll below md.
- Use near-full-width dialogs below md and capped dialogs above md.
- Keep at least 4px spacing between adjacent targets.
- Support 200% zoom and reflow without loss of content or function.
- Respect reduced-motion preferences at every breakpoint.