# Pattern Synthesis
Date: 2027-01-01
Project ID: project-001

## Dominant patterns
- Clear hierarchy with one primary action per view.
- Modular cards, restrained borders, and generous spacing.
- Neutral foundations with one focused accent.
- Persistent navigation with explicit active state.
- Short labels, concise supporting text, and predictable controls.

## Emerging patterns
- Contextual summaries before detailed content.
- User-controlled density and display preferences.
- Inline validation and reversible actions.
- Tokenized color, spacing, radius, and typography systems.
- Motion used as orientation feedback rather than decoration.

## Deprecated patterns
- Dense dashboards without prioritization.
- Multiple competing primary actions.
- Decorative gradients that reduce contrast.
- Hidden navigation or ambiguous icon-only controls.
- Permanent motion and auto-advancing content.

## Outlier patterns
- Editorial layouts inside utility products.
- Monochrome interfaces with a single high-salience status color.
- Split-pane views for comparison-heavy tasks.
- Large empty states used as intentional pacing devices.

## Extracted DNA
Visual: Quiet, structured, low-noise, high-contrast, modular, and surface-led.
Interactional: Predictable, reversible, progressively disclosed, with visible state changes.
Accessibility: Keyboard-complete, semantic structure, minimum 4.5:1 body-text contrast, 3:1 large-text/UI contrast, visible focus, reduced-motion support, and non-color status cues.
Responsive: Mobile-first stacking, fluid type within safe bounds, touch targets at least 44px, compact navigation transformation, and preserved primary-action visibility.

## Candidate product domains
1. Planning workspace: Organizes priorities, schedules, and related details in a focused utility.
2. Learning library: Presents structured content, progress, and discovery with low cognitive load.
3. Personal finance overview: Summarizes categories, trends, and next actions without visual excess.
4. Inventory catalog: Supports browsing, filtering, comparison, and item-state review.
5. Wellness routine tracker: Presents repeatable routines, status, and lightweight reflection.
6. Reference knowledge base: Enables fast retrieval, scanning, and cross-linking of information.

## Weighted scoring matrix
Weights: clarity 30, accessibility 25, responsive fit 20, extensibility 15, visual neutrality 10. Scores are 1–5; weighted total is out of 5.

Domain                      Clarity  Access  Responsive  Extensible  Neutrality  Total
Planning workspace           5        5       5           5           5           5.00
Learning library             5        5       4           5           5           4.80
Personal finance overview    4        5       5           4           4           4.55
Inventory catalog            4        4       5           5           5           4.45
Wellness routine tracker     4        5       4           4           5           4.35
Reference knowledge base     5        4       4           5           5           4.65

Selected domain rationale: Planning workspace scores highest across clarity, accessibility, responsive behavior, extensibility, and neutral reuse. Its information structure supports a broad product experience without requiring specialized visual language.

Cycle lock: Use the selected domain, extracted DNA, and Direction A as the default baseline for this cycle dated 2027-01-01 under project-001.

Fallback rule: If the selected domain cannot support the required content structure, use Reference knowledge base; preserve the same DNA, accessibility thresholds, responsive rules, and neutral visual system.