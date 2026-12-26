Project: project-001
Date: 2026-12-26

DOMINANT PATTERNS
- Calm, high-contrast surfaces with generous spacing and clear grouping.
- Persistent navigation, visible location state, concise labels, and card-based summaries.
- Progressive disclosure, inline feedback, and reversible consequential actions.

EMERGING PATTERNS
- Shared design tokens for color, spacing, radius, type, and elevation.
- Contextual filters paired with result summaries.
- Density preferences, reduced-motion support, and inline validation.

DEPRECATED PATTERNS
- Low-contrast text, dense data walls, decorative gradients, hidden navigation, auto-advancing content, ambiguous icon-only actions, and unconfirmed destructive actions.

OUTLIER PATTERNS
- Near-monochrome layouts with one functional accent.
- Split-view comparison layouts.
- Optional dense mode separated from the default low-density mode.

EXTRACTED DNA
Visual: Neutral surfaces, one accent color, 8px spacing rhythm, moderate radius, thin dividers, restrained elevation.
Interactional: One clear primary action, predictable focus order, visible state changes, undo or confirmation, persistent orientation.
Accessibility: WCAG-aligned contrast, visible keyboard focus, semantic labels, non-color status cues, reduced-motion behavior, minimum 44px touch targets.
Responsive: Fluid containers, readable measure, stacked content below tablet width, collapsed navigation, preserved action priority, no horizontal scrolling for primary tasks.

CANDIDATE DOMAINS
1. Personal planning: Organizes priorities, schedules, and progress in a structured workspace.
2. Learning library: Supports discovery, reading, saved content, and progress tracking.
3. Household services: Coordinates recurring requests, schedules, statuses, and confirmations.
4. Financial overview: Presents balances, activity, goals, and alerts with strong clarity.
5. Wellness tracking: Shows routines, trends, reminders, and private progress summaries.
6. Inventory catalog: Supports browsing, filtering, comparison, and item-state management.

WEIGHTED SCORING MATRIX
Weights: Clarity 25%, Accessibility 20%, Responsive fit 20%, Reusability 20%, Expression 15%; scores 1–5.
Domain                 C  A  R  U  E  Result
Personal planning      5  5  5  5  4  4.80
Learning library       5  5  4  5  4  4.65
Household services     4  4  5  5  3  4.20
Financial overview     5  5  4  4  3  4.35
Wellness tracking      4  4  5  4  4  4.20
Inventory catalog      4  4  4  5  4  4.20

SELECTED DOMAIN
Personal planning. It exercises hierarchy, status, responsive composition, accessibility, and reusable interaction patterns without requiring specialized visual conventions.

CYCLE LOCK
Retain the selected domain, extracted DNA, and 2026-12-26 basis for this cycle. Change core tokens or domain only for a critical usability or accessibility issue.

FALLBACK RULE
If the selected domain is unsuitable, use Learning library while preserving hierarchy, navigation, accessibility, and responsive rules.