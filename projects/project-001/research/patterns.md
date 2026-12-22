Date: 2026-12-22
Project: project-001

Dominant patterns:
- Clear hierarchy, one primary action, modular cards, persistent orientation.
- Neutral surfaces, restrained accent, strong contrast, compact spacing.
- Progressive disclosure, inline validation, reversible actions.
- Responsive collapse that preserves content and action priority.

Emerging patterns:
- Contextual command bars and inline editing.
- User-selectable compact and comfortable density.
- Semantic design tokens for themes and states.
- Short motion for confirmation and spatial continuity.

Deprecated patterns:
- Decorative gradients without meaning.
- Dense multi-column layouts on narrow screens.
- Icon-only primary actions without labels.
- Blocking, looping, or layout-shifting animation.

Outlier patterns:
- Editorial reading layouts in utility products.
- Monochrome interfaces with one signal color.
- Spatial canvases for sequences or relationships.
- Split panes retaining context during detail review.

Extracted visual DNA:
- Calm neutral foundation, one functional accent, compact radii, thin borders, shallow elevation, consistent alignment.
- Semantic colors separated from decorative colors.
- Reusable tokens for spacing, type, radius, border, elevation, and focus.

Extracted interactional DNA:
- Direct manipulation when reversible.
- Visible current state and next action.
- Inline status, non-blocking feedback, and undo where practical.
- Keyboard and pointer parity.
- Progressive disclosure for advanced controls.

Extracted accessibility DNA:
- WCAG-aligned contrast.
- Persistent visible focus.
- Labels independent of color, icon, or position.
- Logical reading and focus order.
- Comfortable targets, clear status messaging, and reduced-motion support.

Extracted responsive DNA:
- Content-driven breakpoints.
- Fluid spacing and type within safe limits.
- Navigation condenses without removing essential destinations.
- Tables transform into stacked summaries or scrollable regions.
- Primary actions remain reachable and prioritized.

Candidate product domains:
1. Planning workspace — organizes priorities, milestones, and progress in a focused surface.
2. Knowledge library — supports structured discovery, reading, saving, and comparison.
3. Resource monitor — summarizes changing metrics, thresholds, and attention states.
4. Configuration console — presents layered settings with preview and confirmation.
5. Intake and review hub — collects structured entries and supports triage.
6. Budget overview — presents categorized totals, trends, and planned actions.

Weighted scoring matrix:
Weights: clarity 25, reuse 20, accessibility 20, responsive fit 20, visual range 15; scores 1–5.
- Planning workspace: 5, 5, 5, 5, 4 = 4.80
- Knowledge library: 5, 5, 5, 4, 4 = 4.60
- Resource monitor: 4, 4, 4, 4, 5 = 4.20
- Configuration console: 4, 4, 4, 5, 4 = 4.20
- Intake and review hub: 4, 4, 5, 4, 4 = 4.20
- Budget overview: 4, 4, 4, 4, 4 = 4.00

Selected domain rationale:
Planning workspace provides the strongest balance of hierarchy, reuse, accessibility, responsive behavior, and visual flexibility without requiring specialized assumptions.

Cycle lock:
Use planning workspace as the reference domain for this cycle, with neutral language, tokenized styling, and no specialized visual metaphors.

Fallback rule:
If planning requirements become too specialized, use knowledge library while preserving tokens, layout rules, accessibility requirements, and interaction principles.