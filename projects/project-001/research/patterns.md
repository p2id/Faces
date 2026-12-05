Project ID: project-001
Date: 2026-12-05
Cycle lock: Neutral utility system; planning workspace selected.

Dominant patterns:
- Clear hierarchy with compact header, primary content, secondary context, and persistent status.
- Modular cards, grouped controls, tabs, tables, filters, and progressive disclosure.
- Neutral surfaces, restrained accent color, strong contrast, and limited decoration.
- Inline editing, direct manipulation, visible confirmation, and reversible changes.

Emerging patterns:
- Command-style search for navigation and actions.
- Contextual side panels that preserve the primary view.
- Compact or comfortable density modes.
- Semantic status colors paired with labels and icons.
- Configurable responsive panels with stable content priority.

Deprecated patterns:
- Excessive gradients, ornamental glass effects, and low-contrast text.
- Ambiguous icon-only primary actions.
- Modal-heavy flows and long introductory carousels.
- Fixed-width layouts and hover-dependent functionality.

Outlier patterns:
- Asymmetric comparison views.
- Timeline and calendar hybrids embedded in data surfaces.
- Single-screen workspaces with configurable panels.
- Structured empty states without decorative imagery.

Visual DNA:
- Neutral canvas, elevated surfaces used sparingly, restrained borders.
- 8px spacing base, 10–14px radius, consistent alignment.
- One accent family plus semantic success, warning, and error colors.
- Strong contrast among titles, labels, values, and supporting text.
- No imagery, character, avatar, or human representation required.

Interactional DNA:
- One obvious primary action per surface.
- Immediate feedback for input, filtering, sorting, and saving.
- Persistent filter and sort state.
- Keyboard operation, visible focus, and escape-to-dismiss overlays.
- Explicit confirmation for destructive or irreversible actions.

Accessibility DNA:
- WCAG-aligned contrast; status never depends on color alone.
- Logical headings, landmarks, labels, and reading order.
- Inline error messaging with programmatic association.
- Minimum 44px touch targets.
- Reduced-motion support and focus preservation after updates.

Responsive DNA:
- Wide screens: primary workspace with optional contextual panel.
- Medium screens: collapsible secondary panel and condensed navigation.
- Narrow screens: single-column flow with stacked controls.
- Dense tables may scroll horizontally without hiding essential status.
- Primary task, status, and action visibility remain stable at every breakpoint.

Candidate product domains:
1. Planning workspace: Organizes tasks, milestones, priorities, and progress in one adaptable view.
2. Resource catalog: Enables browsing, filtering, comparison, and saving of structured items.
3. Operations dashboard: Presents statuses, exceptions, trends, and required actions.
4. Learning library: Supports discovery, filtering, progress tracking, and content resumption.
5. Service booking: Supports availability review, option selection, and schedule confirmation.
6. Finance overview: Presents categories, balances, trends, and upcoming commitments.

Weighted scoring matrix:
Weights: task clarity 25%; responsive fit 20%; accessibility 20%; visual reuse 15%; interaction depth 10%; neutral extensibility 10%.
Planning workspace: 9, 9, 9, 9, 9, 9 = 9.0
Resource catalog: 9, 9, 9, 9, 8, 9 = 8.9
Learning library: 8, 9, 9, 8, 8, 9 = 8.6
Operations dashboard: 8, 8, 8, 9, 9, 8 = 8.2
Service booking: 8, 8, 8, 8, 8, 8 = 8.0
Finance overview: 8, 8, 8, 8, 8, 7 = 7.9

Selected domain rationale:
Planning workspace scores highest because it supports modular hierarchy, readable density, progressive disclosure, responsive prioritization, and a reusable neutral system.

Fallback rule:
If planning workspace fails clarity, narrow-screen usability, or accessibility checks, use resource catalog while retaining the same visual, interactional, and responsive DNA.