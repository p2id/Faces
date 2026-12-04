Project: project-001
Date: 2026-12-04

Dominant patterns:
- Clear hierarchy, one primary task per view, persistent orientation, grouped content, concise status feedback.
- Modular cards, lists, tabs, filters, summaries, inline validation, progressive disclosure.
- Responsive-first layouts that stack by priority and preserve primary actions.

Emerging patterns:
- Contextual action bars, adjustable content density, explainable summaries, semantic design tokens, reduced-motion modes.

Deprecated patterns:
- Decorative hero areas, icon-only actions, deep nested menus, modal-heavy flows, placeholder-only labels, color-only status.

Outlier patterns:
- Split-view comparison, exception-first summaries, chronological activity strips, focus-mode workspaces.

Visual DNA:
- Neutral surfaces, high-contrast text, one restrained accent, compact elevation, 8px spacing rhythm, 10–12px radius, semantic colors, purposeful dividers.

Interactional DNA:
- One clear primary action, direct manipulation where useful, immediate feedback, progressive disclosure, predictable focus order, reversible consequential actions.

Accessibility DNA:
- WCAG-aligned contrast, semantic headings, persistent labels, visible focus, keyboard access, minimum 44px targets, non-color status cues, reduced-motion support, logical reading order.

Responsive DNA:
- Content-driven breakpoints, stacking before shrinking, preserved primary actions, labeled card conversion for dense tables, discoverable navigation, limited horizontal scrolling.

Candidate product domains:
- Resource planning: Organizes items, priorities, allocation, and progress in reusable overview and detail structures.
- Learning library: Supports browsing, filtering, content detail, saved states, and progress summaries.
- Service request center: Presents guided intake, request status, categorization, and resolution information.
- Finance overview: Combines summaries, trends, categories, and review states in a dense dashboard.
- Inventory catalog: Supports search, filtering, comparison, item detail, and availability states.
- Schedule coordination: Organizes time blocks, conflicts, priorities, and agenda views.

Weighted scoring matrix:
Criteria weights: task clarity 25, reusable structure 20, accessibility fit 20, responsive fit 15, distinctiveness 10, simplicity 10. Scores use 1–5; totals are out of 500.
Domain                         Clarity Reuse Access Responsive Distinct Simple Total
Resource planning              4       5     5      4          3          4      430
Learning library               5       4     4      5          3          4      425
Service request center         5       4     5      4          3          4      430
Finance overview               4       4     4      4          4          3      395
Inventory catalog              4       5     4      4          4          4      420
Schedule coordination          4       4     4      3          3          4      385

Selected domain rationale:
- Select resource planning because it covers overview, filtering, detail, comparison, status, and responsive structures without requiring specialized assumptions or sensitive content. Its top score is tied, and its structure is the simplest broad reusable base.

Cycle lock:
- Keep the selected domain, core hierarchy, navigation model, accessibility baseline, and token system stable for this cycle; vary only presentation details under review.

Fallback rule:
- If evidence is insufficient or scores remain within five points, use the simplest selected-domain structure and preserve all accessibility and responsive rules.