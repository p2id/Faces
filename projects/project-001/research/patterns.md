Date: 2026-12-31
Project: project-001

DOMINANT PATTERNS
- Clear hierarchy: title, primary status, supporting detail, next action.
- Modular surfaces: cards, grouped rows, filters, and persistent context.
- Calm utility: neutral canvas, restrained accent, high information density.
- Progressive disclosure: summary first, detail on demand.
- Explicit loading, empty, success, warning, and error states.

EMERGING PATTERNS
- Inline refinement instead of modal-heavy editing.
- Adjustable compact and comfortable density.
- Contextual summaries with visible timestamps.
- Status colors paired with text and icons.
- Responsive split views collapsing into ordered panels.

DEPRECATED PATTERNS
- Decorative gradients without semantic purpose.
- Hidden navigation and ambiguous icon-only actions.
- Dense tables without grouping or row emphasis.
- Motion used for attention rather than orientation.
- Color-only status communication.

OUTLIER PATTERNS
- Monochrome surfaces with one operational accent.
- Edge-to-edge detail panels for focused review.
- Command-like search with direct result actions.
- Oversized numerical summaries within compact layouts.

EXTRACTED DNA
- Visual: soft neutral canvas, crisp surfaces, 1px separators, medium radius, one functional accent, strong contrast.
- Interactional: predictable focus order, immediate feedback, reversible actions, inline controls, persistent context.
- Accessibility: semantic headings, 44px minimum targets, visible keyboard focus, text-plus-icon status, WCAG AA contrast, reduced-motion support.
- Responsive: three density tiers; wide layouts use two columns, medium layouts stack priority groups, narrow layouts preserve primary action and collapse secondary detail.

CANDIDATE PRODUCT DOMAINS
1. Resource planning: organize capacity, priorities, allocation, and progress in a structured overview.
2. Document review: compare, annotate, filter, and approve content through focused review surfaces.
3. Inventory monitoring: inspect quantities, thresholds, movement, and exceptions across a catalog.
4. Schedule coordination: view time-based commitments, conflicts, availability, and changes.
5. Learning progress: track modules, completion states, milestones, and next steps.
6. Service status monitoring: summarize conditions, incidents, dependencies, and recovery states.

WEIGHTED SCORING MATRIX
Weights: clarity 25, responsive fit 20, accessibility 20, reuse 20, differentiation 15. Scores 1–5; totals normalized to 100.

Domain                    Clarity  Responsive  Accessibility  Reuse  Differentiation  Total
Resource planning         5        5           5               5      4                96
Document review           4        4           5               5      4                88
Inventory monitoring      5        4           4               5      3                84
Schedule coordination     4        5           4               4      4                84
Learning progress         4        4           5               4      4                84
Service status monitoring 5        4           4               4      5                87

SELECTED DOMAIN
Resource planning is selected because it supports strong hierarchy, modular information architecture, explicit state patterns, responsive behavior, and broad reuse without specialized visual language.

CYCLE LOCK
Locked for 2026-12-31: selected domain, extracted DNA, accessibility baseline, and neutral visual foundation.

FALLBACK RULE
If resource-planning evidence is insufficient, use service-status monitoring while retaining the same DNA, accessibility baseline, and responsive rules.