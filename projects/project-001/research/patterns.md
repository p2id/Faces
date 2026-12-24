PROJECT_ID: project-001
DATE: 2026-12-24

PATTERN TAXONOMY
Dominant: Structured data grids, restrained surface elevation, persistent search/filter controls, inline status feedback, keyboard-parity actions.
Emerging: Container-based responsive reflow, progressive disclosure, contextual side panels, faceted filter groups, reduced-motion-aware transitions.
Deprecated: Deep nested menus, shadow-heavy cards, blocking dialogs for routine edits, hover-only controls, unbounded infinite scroll.
Outlier: Radial navigation, terminal-style monochrome matrices, animated typography as primary state feedback.

EXTRACTED DNA
Visual: 4px/8px spacing rhythm, neutral surfaces, one primary accent, 1px dividers, restrained radii, tabular numerals.
Interactional: Direct manipulation, visible selection state, inline validation, reversible actions, persistent filter context, keyboard access.
Accessibility: Text contrast at least 4.5:1, non-text contrast at least 3:1, visible 2px focus indicator, semantic labels, 44px minimum targets, reduced-motion support.
Responsive: Multi-column layouts above 1200px, collapsible split regions from 768px to 1199px, stacked cards and bottom actions below 768px, no horizontal overflow.

CANDIDATE DOMAINS
1. Inventory Ledger: Search, classify, inspect, and update structured item records.
2. Schedule Planner: Arrange time-bound entries, dependencies, and exceptions in a clear planning surface.
3. Capacity Monitor: Compare usage, limits, and availability across configurable categories.
4. Rule Composer: Assemble, inspect, and validate conditional configuration blocks.
5. Metrics Review: Filter, compare, and annotate grouped measurements across time periods.
6. Content Catalog: Organize, review, filter, and maintain reusable content records.

WEIGHTED SCORING MATRIX
Weights: Reusability 30%, State Coverage 25%, Responsive Range 25%, Accessibility Fit 20%.
Inventory Ledger: 9, 8, 9, 9 = 8.75
Schedule Planner: 8, 8, 8, 8 = 8.00
Capacity Monitor: 8, 9, 8, 8 = 8.35
Rule Composer: 8, 9, 7, 8 = 8.00
Metrics Review: 8, 9, 7, 8 = 8.00
Content Catalog: 9, 7, 9, 9 = 8.50

SELECTED DOMAIN RATIONALE
Inventory Ledger scores highest and covers reusable primitives including search, filters, sorting, pagination, status labels, detail panels, validation, and batch selection without requiring specialized visualization.

CYCLE LOCK
Lock domain to Inventory Ledger for project-001 on 2026-12-24. Scope: reusable interface structure, visual tokens, view states, and interaction patterns.

FALLBACK RULE
Below 768px, transform dense rows into prioritized summary cards while preserving search, selection, primary status, and essential actions. If a split panel causes overflow, move detail content below the selected record.