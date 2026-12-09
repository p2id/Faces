Project: project-001
Date: 2026-12-09
Cycle: 01, locked

Dominant patterns
- Neutral surfaces, strong hierarchy, one restrained accent, compact cards, consistent spacing.
- Persistent navigation, search, filter, sort, progressive disclosure, inline validation.
- Visible status, reversible actions, explicit empty/loading/error states.
- Keyboard access, clear focus, semantic labels, responsive priority stacking.

Emerging patterns
- Saved views, density controls, contextual command areas, adaptive summaries.
- Tokenized color, spacing, radius, elevation, and motion.
- Reduced-motion variants and status communication using text, icon, and color.

Deprecated patterns
- Decorative gradients, dashboard ornament, hidden navigation, unlabeled icon-only controls.
- Long modal forms, excessive shadows, autoplay motion, color-only status, horizontal mobile scrolling.

Outlier patterns
- Monochrome interfaces with one high-salience state color.
- Editorial grids for structured information.
- Near-zero elevation using borders and spacing as structure.

Visual DNA
- Off-white or cool-neutral canvas, charcoal text, muted secondary text, single accent.
- 8px spacing base, 10–12px radius, thin borders, limited elevation.
- Compact icons, short labels, consistent status tokens.

Interactional DNA
- Direct manipulation, explicit confirmation for irreversible actions, reversible changes.
- Persistent primary action, contextual detail, predictable search/filter/sort behavior.
- Stable empty, loading, error, selected, disabled, and success states.

Accessibility DNA
- Semantic landmarks, logical tab order, visible focus, strong contrast.
- Minimum 44px touch targets, text alternatives, reduced-motion support.
- Status never communicated by color alone.

Responsive DNA
- Wide: persistent navigation, two-pane workspace, stable detail region.
- Medium: collapsible navigation, reduced secondary density.
- Narrow: single-column priority stack, bottom-safe actions, no horizontal scroll.

Candidate product domains
1. Project planning: Organizes work items, milestones, status, and progress.
2. Inventory tracking: Presents stock, movement, thresholds, and exceptions.
3. Content review: Coordinates drafts, revisions, approvals, and readiness.
4. Booking calendar: Manages availability, reservations, conflicts, and schedules.
5. Learning library: Organizes lessons, references, progress, and completion.
6. Service monitoring: Summarizes conditions, incidents, trends, and acknowledgements.

Weighted scoring matrix
Weights: task clarity 25, responsive fit 20, accessibility leverage 20, reusable pattern depth 20, visual differentiation 15.
Project planning: 24+18+19+19+12 = 92
Inventory tracking: 21+17+18+18+11 = 85
Content review: 22+18+18+18+12 = 88
Booking calendar: 20+16+17+17+13 = 83
Learning library: 21+18+19+18+13 = 89
Service monitoring: 23+17+18+19+11 = 88

Selected domain rationale
Project planning scores highest and provides the broadest reusable combination of navigation, filtering, status, detail, responsive density, and progressive disclosure.

Cycle lock
Cycle 01 locks the selected domain, scoring weights, visual DNA, interactional DNA, accessibility DNA, and responsive DNA.

Fallback rule
If the selected domain becomes unsuitable, use the highest-scoring remaining domain and retain all locked DNA unless specific evidence invalidates a rule.