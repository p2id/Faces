# Pattern Synthesis
Date: 2027-01-01
Project ID: project-001

Dominant patterns:
- Clear hierarchy with one primary action per view.
- Modular surfaces, restrained borders, and consistent spacing.
- Neutral foundation with one focused accent.
- Persistent navigation with explicit active state.
- Concise labels and predictable controls.

Emerging patterns:
- Context summaries before detailed content.
- Adjustable density and display preferences.
- Inline validation and reversible actions.
- Shared design tokens for color, spacing, radius, and type.
- Motion used for orientation and state feedback.

Deprecated patterns:
- Unprioritized dense dashboards.
- Competing primary actions.
- Low-contrast decorative gradients.
- Hidden navigation and ambiguous icons.
- Persistent or auto-advancing motion.

Outlier patterns:
- Editorial composition in utility interfaces.
- Monochrome systems with one status accent.
- Split panes for comparison-heavy content.
- Large intentional empty states for pacing.

Extracted DNA:
Visual: Quiet, structured, modular, low-noise, high-contrast, surface-led.
Interactional: Predictable, reversible, progressively disclosed, with visible state changes.
Accessibility: Semantic structure, keyboard-complete operation, visible focus, minimum 4.5:1 body-text contrast, minimum 3:1 large-text and control contrast, non-color status cues, reduced-motion support.
Responsive: Mobile-first stacking, fluid type within safe limits, touch targets of at least 44px, transformed navigation, and persistent primary-action visibility.

Candidate product domains:
1. Planning workspace: Organizes priorities, schedules, context, and next actions.
2. Learning library: Presents structured material, progress, and discovery.
3. Finance overview: Summarizes categories, trends, and follow-up actions.
4. Inventory catalog: Supports browsing, filtering, comparison, and item-state review.
5. Routine tracker: Presents repeatable activities, status, and lightweight reflection.
6. Knowledge base: Enables fast retrieval, scanning, and cross-linking.

Weighted scoring matrix:
Weights: clarity 30, accessibility 25, responsive fit 20, extensibility 15, neutrality 10. Scores are 1–5; total is out of 5.

Domain                    Clarity  Access  Responsive  Extensible  Neutrality  Total
Planning workspace         5        5       5           5           5           5.00
Learning library           5        5       4           5           5           4.80
Finance overview           4        5       5           4           4           4.55
Inventory catalog          4        4       5           5           5           4.45
Routine tracker            4        5       4           4           5           4.35
Knowledge base             5        4       4           5           5           4.65

Selected domain rationale: Planning workspace has the strongest combined score and supports broad, reusable structures without specialized visual language.
Cycle lock: Use the selected domain, extracted DNA, and Direction A as the baseline for 2027-01-01 and project-001.
Fallback rule: If the selected domain cannot support the required structure, use Knowledge base while preserving the same DNA, accessibility thresholds, responsive rules, and neutral visual system.