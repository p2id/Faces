# Responsive Rules
- Breakpoints: compact < 640px; medium 640–1023px; wide >= 1024px; max content width 1200px.
- Compact: single-column layout; collapse navigation; stack page actions; full-width controls; cards become list rows; table becomes labeled rows or horizontal scroll with preserved headers; modal becomes near-full-screen; pagination shows previous, next, and current range.
- Medium: two-column detail layout where space permits; filter controls wrap; table retains columns with reduced gaps; secondary actions may move to overflow.
- Wide: persistent navigation; multi-column summaries; inline filters; table displays all supported columns; detail uses main content plus side panel.
- Responsive rules: never hide essential status or primary action; maintain 44px minimum touch target; allow text wrapping; avoid horizontal page scrolling; preserve logical reading order; maintain 16px minimum body text; use container queries where component width differs from viewport.
- Density: compact spacing may reduce padding but must not reduce target size, contrast, or readable line height.
- Motion: honor reduced-motion preference and avoid layout-shifting transitions.