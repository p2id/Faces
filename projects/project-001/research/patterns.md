DATE: 2026-12-11
PROJECT_ID: project-001
SCOPE: Generic, neutral, reusable product experience.

DOMINANT_PATTERNS:
- Strong hierarchy with one primary action per region.
- Modular cards, panels, tabs, filters, and progressive disclosure.
- Calm density, consistent spacing, restrained borders and elevation.
- Responsive layouts that preserve content priority and action order.

EMERGING_PATTERNS:
- Summary-first views with optional detail.
- Design tokens for adaptable color, spacing, and density.
- Inline validation, reversible actions, and contextual guidance.
- User-controlled density and reduced-motion presentation.

DEPRECATED_PATTERNS:
- Deep navigation without location context.
- Low-contrast supporting text.
- Stacked modals for routine actions.
- Decorative motion, excessive gradients, and heavy shadows.

OUTLIER_PATTERNS:
- Command-style quick actions for expert use.
- Dense comparison views with persistent filters.
- Timeline or board layouts for sequence-driven content.
- Monochrome systems with one high-salience accent.

EXTRACTED_DNA:
VISUAL: Neutral canvas, one controlled accent, clear borders, modest elevation, consistent radii, strong type scale.
INTERACTIONAL: Predictable controls, immediate feedback, progressive disclosure, reversible changes, complete keyboard paths.
ACCESSIBILITY: WCAG 2.2 AA target, visible focus, semantic structure, non-color status cues, reduced-motion support, minimum 44px targets.
RESPONSIVE: Fluid content-first breakpoints, stacked narrow layouts, preserved priority, limited horizontal overflow, no fixed-width dependency.

CANDIDATE_DOMAINS:
PLANNING: Organizes goals, tasks, milestones, and status.
ANALYTICS: Presents metrics, trends, comparisons, and explanations.
KNOWLEDGE: Supports browsing, finding, reading, and organizing information.
OPERATIONS: Coordinates repeatable requests, queues, statuses, and exceptions.
CONFIGURATION: Guides setup, preferences, rules, and reversible changes.
CATALOG: Supports discovery, filtering, comparison, and selection.

WEIGHTED_SCORING_MATRIX:
Weights: Reusability 25, clarity 20, accessibility 15, responsive fit 15, interaction breadth 15, neutrality 10. Scores are 1-5; totals normalized to 100.
PLANNING: 84
ANALYTICS: 82
KNOWLEDGE: 86
OPERATIONS: 82
CONFIGURATION: 88
CATALOG: 82

SELECTED_DOMAIN: CONFIGURATION.
SELECTED_DOMAIN_RATIONALE: Highest balanced score; supports hierarchy, disclosure, validation, review, responsive structure, and reusable neutral patterns.
CYCLE_LOCK: Lock CONFIGURATION and the extracted DNA for this cycle; allow only evidence-backed refinement.
FALLBACK_RULE: If evidence invalidates CONFIGURATION or lowers its score below 80, switch to KNOWLEDGE; retain shared DNA unless accessibility or responsive evidence requires revision.