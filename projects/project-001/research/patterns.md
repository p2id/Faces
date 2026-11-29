# Section A — Pattern Synthesis
date: 2026-11-29
project_id: project-001
scope: generic, neutral, reusable product experience

## Pattern landscape
dominant:
- Quiet information hierarchy: clear headings, compact cards, restrained borders, generous grouping.
- Responsive single-column-to-multi-column composition with persistent primary action.
- Progressive disclosure for secondary detail.
- Status expressed through text, icon, and color rather than color alone.
- Search, filter, sort, and save states exposed near relevant content.

emerging:
- Contextual command surfaces with plain-language labels.
- Dense but scannable data views using column priority and row emphasis.
- User-controlled density, contrast, and motion preferences.
- Inline validation and reversible actions.
- Modular empty states that explain the next useful action.

deprecated:
- Decorative gradients without semantic purpose.
- Hidden navigation dependent on hover.
- Color-only alerts and status indicators.
- Full-screen modal stacks for routine edits.
- Excessive shadows, glass effects, and ornamental animation.

outliers:
- Monochrome interfaces with one high-contrast action color.
- Editorial layouts applied to structured product data.
- Spatial canvas navigation for relationship-heavy content.
- Ultra-dense expert views with configurable columns.
- Voice-first or gesture-first controls without visible equivalents.

## Extracted DNA
visual:
- Neutral surface foundation, one accent family, one semantic status family.
- 8px spacing base, 1px dividers, medium-radius containers, restrained elevation.
- Strong contrast between primary text and background; accent reserved for action and selection.
interactional:
- One obvious primary action per view.
- Stable navigation, predictable back behavior, inline editing where safe.
- Immediate feedback, clear completion states, undo for reversible changes.
- Keyboard-operable controls with visible focus.
accessibility:
- WCAG-oriented contrast, semantic headings, labeled controls, logical tab order.
- Never communicate meaning by color alone.
- Minimum comfortable touch targets, reduced-motion support, readable error copy.
responsive:
- Design mobile-first; preserve task priority at every width.
- Collapse secondary panels before reducing primary content.
- Convert tables to priority cards or horizontally scrollable regions with headers retained.
- Keep primary actions visible without requiring hover.

## Candidate product domains
1. Personal planning: organize time-bound items, priorities, and progress in a calm workspace.
2. Knowledge library: browse, search, classify, and review reusable information.
3. Asset catalog: inspect, filter, compare, and maintain structured digital materials.
4. Routine tracker: record repeatable activities, states, and completion history.
5. Configuration console: manage options, rules, and safe previews for a complex product.

## Weighted scoring matrix
weights: clarity 30%, reuse 25%, responsive fit 20%, accessibility 15%, visual distinctiveness 10%
domain | clarity | reuse | responsive fit | accessibility | distinctiveness | weighted total
personal planning | 9 | 9 | 9 | 9 | 7 | 8.70
knowledge library | 9 | 10 | 8 | 9 | 7 | 8.85
asset catalog | 8 | 9 | 8 | 8 | 8 | 8.25
routine tracker | 8 | 8 | 9 | 9 | 6 | 8.15
configuration console | 7 | 9 | 7 | 8 | 8 | 7.75

selected domain: knowledge library.
rationale: highest weighted score; supports reusable navigation, search, metadata, progressive disclosure, responsive prioritization, and accessible status patterns without requiring domain-specific identity or complex visual treatment.

cycle lock: retain the selected domain, scoring weights, neutral visual DNA, and accessibility baseline for the current cycle.
fallback rule: if evidence invalidates the selected domain or its primary task, use personal planning; preserve the same DNA and re-score only the affected domain assumptions.