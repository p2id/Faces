Project: project-001 | Date: 2026-12-15 | Scope: generic product experience

Dominant patterns:
- Clear hierarchy, one primary action, restrained secondary actions, and persistent status context.
- Modular cards, compact tables, progressive disclosure, and responsive column stacking.
- Neutral surfaces, high-contrast text, semantic color reserved for status and feedback.
- Inline validation, explicit empty/loading/error states, visible focus, and reversible actions.

Emerging patterns:
- Adjustable density with compact, comfortable, and spacious modes.
- Search or command entry paired with visible navigation.
- Container-based responsive composition rather than device-specific layouts.
- Shared tokens for color, spacing, typography, focus, and motion.
- Reduced-motion alternatives for every nonessential transition.

Deprecated patterns:
- Decorative gradients that reduce contrast.
- Hidden navigation, unlabeled icon-only controls, and hover-only information.
- Dense dashboards without grouping or prioritization.
- Modal-first flows for routine actions.
- Color-only status communication.

Outlier patterns:
- Asymmetric editorial summaries for high-priority information.
- Timeline or canvas views where sequence or spatial relationships are central.
- Single-surface layouts with contextual panels replacing deep navigation.

Extracted DNA:
Visual: Quiet neutral base, one restrained accent, 8-point spacing rhythm, medium radius, thin borders, limited elevation, consistent icon geometry, no decorative character imagery.
Interactional: Discoverable direct manipulation, logical focus order, immediate feedback, progressive disclosure, reversible actions, explicit system states, predictable navigation.
Accessibility: WCAG 2.2 AA target, 4.5:1 normal-text contrast, visible focus, keyboard parity, 44px minimum touch targets, semantic labels, non-color status cues, reduced-motion support.
Responsive: Fluid containers, 16–24px gutters, minimum viable control widths, stacked content below 768px, reflow before overflow, preserved action priority across breakpoints.

Candidate product domains:
- Analytics workspace: Presents measures, trends, filters, comparisons, and drill-down summaries.
- Planning board: Organizes dates, priorities, dependencies, and status across flexible views.
- Inventory console: Tracks items, quantities, thresholds, and exceptions in scannable layouts.
- Learning library: Organizes structured content, progress states, search, and reference details.
- Finance planner: Supports categorized scenarios, comparisons, totals, and reviewable changes.
- Content catalog: Supports browsing, filtering, grouping, and structured item inspection.

Weighted scoring matrix (weights: clarity 30, adaptability 25, accessibility 20, responsive fit 15, trust 10):
Domain | Clarity | Adaptability | Accessibility | Responsive | Trust | Weighted / 5
Analytics workspace | 5 | 5 | 4 | 5 | 4 | 4.65
Planning board | 4 | 5 | 4 | 4 | 4 | 4.25
Inventory console | 4 | 4 | 4 | 4 | 5 | 4.15
Learning library | 4 | 4 | 5 | 4 | 4 | 4.20
Finance planner | 4 | 4 | 4 | 4 | 5 | 4.15
Content catalog | 4 | 4 | 5 | 5 | 4 | 4.35

Selected domain: Analytics workspace.
Selected-domain rationale: Highest score and broadest reuse for information-rich experiences, with strong alignment to modular hierarchy, accessible status communication, responsive composition, and progressive disclosure.

Cycle lock: Keep the selected domain, scoring weights, and extracted DNA fixed for this cycle; change only factual, accessibility, or consistency defects.
Fallback rule: If the selected domain becomes unsuitable, use Planning board without changing the DNA or scoring method.