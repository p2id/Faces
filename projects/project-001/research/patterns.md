A — Pattern inventory
Date: 2026-12-30 | Project ID: project-001 | Cycle lock: 2026-12-30

Dominant patterns:
- Clear hierarchy with stable navigation, primary content, contextual actions, and explicit status.
- Modular surfaces using cards, tables, tabs, filters, summaries, and empty states.
- Progressive disclosure for advanced controls and secondary detail.
- Tokenized spacing, color, radius, elevation, typography, and focus behavior.

Emerging patterns:
- Command-style search and filtering.
- Adjustable density, column visibility, and content prioritization.
- Inline validation, reversible actions, and preserved filter context.
- Responsive panels that become ordered mobile sections.
- Motion used for state feedback and spatial continuity.

Deprecated patterns:
- Decorative gradients without semantic purpose.
- Nested modal stacks and hidden navigation.
- Dense full-width tables without prioritization.
- Color-only status indicators.
- Auto-advancing or looping animation.

Outlier patterns:
- Persistent split-view inspection.
- Keyboard-first command access.
- Timeline or activity views as secondary representations.
- Configurable density and column visibility.

Visual DNA:
- Neutral foundation, one restrained accent, high-contrast text, quiet borders, moderate radius, low elevation, consistent icon geometry, semantic status colors.

Interactional DNA:
- One primary action per surface; predictable navigation; immediate feedback; undo where practical; keyboard support for navigation, search, selection, and dismissal.

Accessibility DNA:
- WCAG-aligned contrast; visible focus; logical reading order; semantic labels; minimum 44px targets; non-color status cues; adjacent error text; reduced-motion support.

Responsive DNA:
- Wide: persistent navigation and multi-column content.
- Medium: condensed navigation and two-column priority layout.
- Narrow: stacked content, drawer or bottom navigation, compressed controls, and horizontal overflow only for essential structured data.

Candidate product domains:
1. Analytics workspace — Reviews trends, metrics, filters, comparisons, and prioritized status.
2. Document workspace — Browses, organizes, inspects, and revises structured content.
3. Inventory catalog — Searches and compares items, attributes, availability, and lifecycle state.
4. Scheduling board — Views and adjusts planned items across time-based layouts.
5. Configuration console — Manages settings, validation, permissions, and operational state.

Weighted scoring matrix:
Criteria: Reusability 25%, information clarity 25%, responsive fit 20%, interaction depth 15%, visual neutrality 15%.
Analytics workspace: 5, 5, 4, 5, 4 = 4.65
Document workspace: 5, 4, 5, 4, 5 = 4.60
Inventory catalog: 4, 5, 4, 4, 5 = 4.40
Configuration console: 4, 4, 4, 4, 5 = 4.20
Scheduling board: 4, 4, 3, 5, 4 = 3.95

Selected domain rationale:
Analytics workspace provides the broadest reusable test of hierarchy, dense information, filtering, responsive restructuring, accessibility states, and purposeful motion without imposing a specialized visual language.

Cycle lock:
Use Analytics workspace as the reference domain for this cycle. Preserve the extracted DNA, scoring assumptions, and responsive model unless evidence shows a fundamental usability conflict.

Fallback rule:
If the selected domain fails clear responsive behavior or accessible information hierarchy, use Document workspace while preserving the extracted DNA.