# Responsive behavior
Breakpoints:
- xs: 0–479px
- sm: 480–767px
- md: 768–1023px
- lg: 1024–1279px
- xl: 1280px+

Rules:
- Use a fluid container, max-width 1440px; gutters 16px xs/sm, 24px md, 32px lg/xl.
- xs/sm: one column, stacked controls, full-width cards, table rows as labeled cards.
- md: permit two-column detail layout; keep the primary action visible.
- lg/xl: use a 12-column grid with navigation and detail panes where useful.
- Keep touch controls at least 44px high and page edges at least 16px.
- Collapse secondary actions into overflow below md.
- Keep dialogs ≤560px wide; use bottom-sheet presentation below sm when suitable.
- Preserve reading order when columns collapse; allow wrapping without horizontal scrolling.
- Support 200% zoom, 400% reflow, and device safe-area insets.