# Patterns
Project: project-001
Date: 2026-12-29
Cycle: 2026-12-29

## Pattern inventory
- Dominant: Clear hierarchy, restrained surfaces, card-grouped information, persistent navigation, compact status indicators, direct primary actions.
- Emerging: Progressive disclosure, contextual filtering, command-friendly search, denser responsive tables, preference-aware contrast and motion reduction.
- Deprecated: Decorative gradients without semantic purpose, hidden critical actions, excessive modal stacking, dense text-only dashboards, low-contrast secondary labels.
- Outlier: Calm editorial layouts with unusually large section titles and generous empty space; useful for high-complexity overview states when paired with compact detail controls.

## Extracted DNA
- Visual: Neutral foundation, one controlled accent, thin borders, moderate radii, layered elevation used sparingly, semantic status colors.
- Interactional: Stable navigation, visible system state, reversible actions, inline validation, progressive disclosure, filter persistence, keyboard-complete controls.
- Accessibility: WCAG-oriented contrast, visible focus, semantic landmarks, labels independent of color, minimum 44px touch targets, reduced-motion mode, logical reading order.
- Responsive: Mobile-first stacking, fluid type, two-column desktop / one-column narrow layouts, horizontally scrollable data regions, preserved action priority, no essential hover-only behavior.

## Candidate product domains
1. Resource catalog: Browse, filter, compare, and organize structured reference materials.
2. Operations overview: Monitor schedules, capacity, status, and exceptions across a configurable workspace.
3. Asset register: Track equipment records, maintenance states, ownership fields, and history.
4. Energy insights: Review consumption patterns, targets, alerts, and period comparisons.
5. Inventory planner: Inspect stock levels, thresholds, replenishment priorities, and location summaries.
6. Document workspace: Classify, search, preview, and maintain versioned reference files.

## Weighted scoring matrix
Weights: Clarity 25%, Reusability 20%, Responsive fit 20%, Accessibility 15%, Visual distinctiveness 10%, Content neutrality 10%. Scores 1–5.
Domain                 Clarity Reuse Responsive Access Distinct Neutral Weighted
Resource catalog       5       5     5         5      3         5       4.70
Operations overview    5       4     5         4      4         4       4.45
Asset register         4       5     4         5      3         5       4.35
Energy insights        4       4     4         4      5         4       4.10
Inventory planner      4       4     5         4      3         4       4.05
Document workspace     5       4     4         5      3         5       4.35

## Selection
Selected domain: Resource catalog.
Rationale: Highest balanced score, broad information architecture, strong fit for reusable browsing patterns, and neutral content structure without requiring specialized visual language.
Cycle lock: Keep domain, core navigation model, accessibility baseline, and semantic color roles fixed for this cycle.
Fallback rule: If evidence contradicts catalog browsing needs, switch to Document workspace while retaining the same DNA, responsive rules, and accessibility baseline.