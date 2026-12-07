# Surface Anatomy
- Shell: navigation region, content region, optional utility region.
- Header: context, page title, supporting text, primary action.
- Summary: metric cards arranged by available width.
- Filters: search, selects, clear action, result count.
- Results: table or cards, title, status, metadata, item action.
- Detail: title, status, metadata, description, edit, close.
- Form: title, labelled fields, hints, errors, validation summary, cancel, submit.
- Feedback: skeleton, empty, error, inline notice, toast.

## Composition Rules
- One dominant heading per surface.
- Group related controls in labelled regions.
- Keep primary action placement stable across states.
- Preserve narrow-screen content order on wide screens.
- Use badges as supplemental status, never the sole status signal.
- Keep destructive actions distinct and require clear confirmation.

## Shared Variants
- Density: comfortable, compact.
- Surface: canvas, raised, bordered.
- Content: populated, empty, loading, error.
- Emphasis: primary, secondary, muted, negative.

## Shared States
- Loading, populated, empty, filtered-empty, invalid, disabled, selected, error, success.

## Usage
- Compose surfaces from labelled regions and reusable components.
- Prefer native controls and progressive disclosure.
- Provide a visible recovery path for non-success states.

## Anti-Patterns
- Unlabelled controls.
- Hover-only information.
- Color-only meaning.
- Unbounded dense layouts.
- Hidden errors or silent state changes.
- Motion that prevents completion.

## Accessibility
- Every surface has a landmark or labelled region.
- Every control has an accessible name and exposed state.
- Status changes are announced without stealing focus.
- Focus remains visible and predictable.
- Essential information works without color, motion, hover, or pointer input.