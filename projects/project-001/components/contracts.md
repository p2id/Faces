Global contract:
- Anatomy exposes label, content, action, status, and dismissal regions when applicable.
- Variants change appearance or density, not meaning.
- States preserve layout, semantics, keyboard operation, and recovery.
- Usage defines one primary action per region.
- Anti-patterns: placeholder-only labels, color-only status, unexplained icons, nested controls, unexpected navigation.
- Accessibility requires semantic HTML, names, focus visibility, contrast, keyboard support, and reduced-motion support.

Component contracts:
- Button: anatomy=label, optional icon, progress; variants=primary, secondary, quiet, danger; states=default, hover, focus-visible, pressed, disabled, loading, success, error; usage=one clear action; anti-patterns=multiple primary actions, vague labels; accessibility=button semantics, accessible name, disabled and busy state.
- Input: anatomy=label, control, hint, error; variants=text, search, numeric; states=empty, filled, focus-visible, read-only, disabled, loading, error, success; usage=persistent label; anti-patterns=placeholder as label, silent validation; accessibility=label, description, error linkage.
- Select: anatomy=label, trigger, options, status; variants=single, multi; states=closed, expanded, selected, disabled, loading, error; usage=bounded choices; anti-patterns=keyboard-incomplete custom list; accessibility=expanded, selected, and option semantics.
- Checkbox/radio: anatomy=control, label, hint, error; variants=standard, grouped, indeterminate where applicable; states=unchecked, checked, indeterminate, focus-visible, disabled, error; usage=independent or grouped choice; anti-patterns=ambiguous grouping; accessibility=checked state and group label.
- Tabs: anatomy=tab list, tabs, panels; variants=line, pill; states=default, hover, selected, focus-visible, disabled; usage=peer views; anti-patterns=sequential process tabs; accessibility=tablist, tab, tabpanel relationships.
- Dialog: anatomy=backdrop, title, body, actions, close; variants=alert, form, confirmation; states=closed, opening, open, closing, error; usage=focused short task; anti-patterns=stacked dialogs, unclear purpose; accessibility=labelled dialog, focus trap, escape handling, focus return.
- Toast/banner: anatomy=status icon, message, action, dismissal; variants=info, success, warning, error; states=entering, visible, dismissing, dismissed; usage=non-blocking or persistent feedback; anti-patterns=critical information only in toast; accessibility=appropriate live-region semantics.
- Card/table: anatomy=heading or caption, content, action, status; variants=static, interactive, selectable, compact, bordered; states=default, hover, selected, loading, empty, error; usage=group or compare information; anti-patterns=unclear whole-card action, clipped headers; accessibility=heading structure, table semantics, sort and selection announcements.