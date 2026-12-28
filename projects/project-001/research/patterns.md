Project: project-001
Date: 2026-12-28
Scope: Generic, reusable product experience.

DOMINANT PATTERNS
- Clear hierarchy with one primary action per view.
- Modular surfaces using sections, cards, lists, and grouped controls.
- Calm density with concise labels, consistent spacing, and restrained decoration.
- Explicit states for active, loading, empty, success, warning, and error conditions.

EMERGING PATTERNS
- Inline filtering, sorting, search, and removable criteria.
- Expandable summaries that reveal detail progressively.
- Responsive split views that become ordered sections.
- Semantic color paired with text or icon labels.
- Motion used for confirmation and orientation rather than decoration.

DEPRECATED PATTERNS
- Low-contrast decorative gradients and excessive shadows.
- Hidden primary actions, ambiguous icon-only controls, and nested modal chains.
- Dense tables without prioritization or small-screen alternatives.
- Auto-advancing content and uninterruptible animation.

OUTLIER PATTERNS
- Nearly monochrome systems with one semantic accent.
- Edge-to-edge content with minimal framing.
- Compact command areas paired with plain-language guidance.
- Asymmetric layouts where hierarchy remains immediately clear.

EXTRACTED DNA
Visual: neutral base, one restrained accent, high-contrast text, 8-point spacing, medium-radius surfaces, thin borders, minimal shadow, geometric icons, no decorative character imagery.
Interactional: direct manipulation, predictable focus order, visible status, inline validation, reversible actions, progressive disclosure, keyboard-complete controls.
Accessibility: WCAG 2.2 AA target, 4.5:1 normal-text contrast, visible focus, 44px minimum touch targets, non-color state cues, reduced-motion support, semantic headings, actionable error guidance.
Responsive: fluid containers, single-column small screens, two-region medium screens, bounded multi-column large screens, priority-based reordering, persistent primary action only when essential.

CANDIDATE PRODUCT DOMAINS
1. Planning workspace: organize tasks, dates, status, notes, and progress.
2. Learning library: browse, filter, save, and resume structured content.
3. Resource dashboard: monitor summaries, metrics, alerts, and details.
4. Comparison catalog: evaluate options across consistent criteria.
5. Routine tracker: record recurring activities, progress, reminders, and history.
6. Reference hub: search, classify, annotate, and revisit information.

WEIGHTED SCORING MATRIX
Weights: Reusability 25, clarity 20, responsive fit 15, accessibility 15, visual flexibility 15, neutrality 10. Scores 1–5; total /5.
Planning workspace: 5,5,5,5,5,5 = 5.00
Learning library: 4,4,5,5,4,4 = 4.30
Resource dashboard: 4,4,4,4,5,5 = 4.20
Comparison catalog: 4,4,4,4,4,5 = 4.10
Routine tracker: 4,4,5,5,4,4 = 4.30
Reference hub: 5,4,5,5,5,5 = 4.80

SELECTED DOMAIN AND RATIONALE
Selected: Planning workspace. It supports the broadest reusable set of list, detail, status, filtering, progress, empty, and responsive patterns while remaining category-neutral.

CYCLE LOCK
Locked baseline: planning workspace, calm neutral visual system, explicit states, content-first responsiveness, and reduced-motion support. Lock date: 2026-12-28. Change only for demonstrated accessibility or comprehension failure.

FALLBACK RULE
If the selected domain lacks sufficient evidence or compromises neutrality, use Reference hub while retaining the extracted DNA.