date: 2026-11-29
project_id: project-001
section: A

dominant:
- Clear hierarchy, compact grouping, restrained surfaces, and explicit primary actions.
- Search, filter, sort, and progressive disclosure for complex content.
- Responsive layouts that preserve task priority.
- Status conveyed through text, icon, and color together.
- Inline feedback, reversible changes, and visible focus states.

emerging:
- Contextual command surfaces with plain-language labels.
- Configurable density and column priority.
- Modular empty states with useful next actions.
- Reduced-motion and contrast preferences exposed as first-class settings.
- Inline editing with immediate validation.

deprecated:
- Decorative gradients without semantic purpose.
- Hover-only controls and hidden navigation.
- Color-only status communication.
- Stacked modal flows for routine tasks.
- Excessive shadows, glass effects, and ornamental animation.

outlier:
- Spatial canvas navigation for relationship-heavy content.
- Ultra-dense configurable expert views.
- Editorial layouts for structured records.
- Voice-first or gesture-first controls without visible equivalents.
- Monochrome interfaces with one high-contrast action color.

visual_dna:
- Neutral surfaces, graphite text, one restrained accent, and limited semantic colors.
- 8px spacing base, 1px dividers, moderate radii, and restrained elevation.
- Strong text contrast and consistent alignment.

interactional_dna:
- One clear primary action per view.
- Stable navigation, predictable back behavior, and safe inline editing.
- Immediate status feedback, completion confirmation, and undo where applicable.
- Keyboard, touch, and pointer parity.

accessibility_dna:
- Semantic headings, labeled controls, logical focus order, visible focus, and strong contrast.
- Meaning never depends on color alone.
- Comfortable target sizes, clear error text, reduced-motion support, and readable density.

responsive_dna:
- Mobile-first priority ordering.
- Secondary panels collapse before primary content.
- Tables become priority cards or retain labeled horizontal scrolling.
- Primary actions remain visible without hover.

candidate_domains:
1. Knowledge library — Find, classify, review, and organize reusable information.
2. Personal planning — Arrange time-bound items, priorities, and progress.
3. Asset catalog — Inspect, filter, compare, and maintain structured materials.
4. Routine tracker — Record repeatable activities, states, and completion history.
5. Configuration console — Manage options, rules, and safe previews.
6. Reference dashboard — Monitor categorized summaries, statuses, and linked detail.

scoring_weights: clarity 30%, reuse 25%, responsive_fit 20%, accessibility 15%, distinctiveness 10%
domain_scores:
- knowledge library: 9, 10, 8, 9, 7 = 8.85
- personal planning: 9, 9, 9, 9, 7 = 8.70
- asset catalog: 8, 9, 8, 8, 8 = 8.25
- routine tracker: 8, 8, 9, 9, 6 = 8.15
- configuration console: 7, 9, 7, 8, 8 = 7.75
- reference dashboard: 8, 8, 8, 8, 7 = 7.90

selected_domain: knowledge library
selected_domain_rationale: Highest weighted score with broad support for search, metadata, filtering, progressive disclosure, responsive prioritization, and accessible status patterns.
cycle_lock: Retain the selected domain, scoring weights, neutral visual DNA, and accessibility baseline for this cycle.
fallback_rule: If the selected domain or primary task is invalidated, use personal planning and preserve the same DNA; re-score only affected assumptions.