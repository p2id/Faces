Page shell
- Anatomy: header, navigation, main landmark, page header, content, feedback region.
- Variants: desktop, mobile, constrained, loading.
- States: default, loading, offline, error.
- Usage: preserve stable landmarks and section order.
- Anti-patterns: multiple main landmarks; hover-dependent layout; hidden essential controls.
- Accessibility: one main landmark, logical headings, skip link, responsive reflow.

Card
- Anatomy: container, title, content, metadata, actions.
- Variants: informational, selectable, actionable, bordered, elevated.
- States: default, hover, focus-visible, selected, disabled, loading.
- Usage: group related content; make the full card interactive only for one clear action.
- Anti-patterns: nested links and buttons; excessive elevation; truncating essential text.
- Accessibility: meaningful heading, logical reading order, exposed selected state, keyboard access.

Table/list
- Anatomy: caption or heading, filters, header, rows or items, status, pagination.
- Variants: table, dense table, list, grouped list.
- States: loading, populated, empty, filtered-empty, error, selected, sortable.
- Usage: prioritize useful fields and retain context during filtering.
- Anti-patterns: unexplained abbreviations; unsignaled sorting; inaccessible overflow.
- Accessibility: correct table or list semantics, announced sort direction, exposed selection, mobile alternative.

Tabs and accordion
- Anatomy: trigger, indicator, panel or region.
- Variants: line tabs, contained tabs, disclosure list.
- States: inactive, active, hover, focus-visible, disabled, expanded, collapsed, loading.
- Usage: use tabs for peer views and accordion for optional detail.
- Anti-patterns: tabs that submit actions; automatic panel changes; hiding required content.
- Accessibility: correct tablist or disclosure pattern, keyboard behavior, exposed selected and expanded states.