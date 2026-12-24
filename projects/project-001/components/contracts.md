ActionButton
- Anatomy: root button, optional leading icon, label, optional trailing icon, loading indicator.
- Variants: primary, secondary, subtle, critical; small, medium, large; icon-only.
- States: default, hover, focus-visible, active, disabled, loading, success, error.
- Usage: discrete actions, submissions, confirmations.
- Anti-patterns: no nested controls, no icon-only button without accessible name, no navigation-only use.
- Accessibility: native button, explicit type, aria-busy during loading, minimum target size.

TextInput
- Anatomy: wrapper, visible label, input frame, input, optional clear control, helper/error message.
- Variants: text, search, numeric; small, medium, large; default, invalid.
- States: empty, hover, focused, filled, valid, invalid, disabled, readonly.
- Usage: filtering and parameter entry.
- Anti-patterns: placeholder-only labels, unlinked errors, premature validation.
- Accessibility: label-for/id association, aria-describedby, aria-invalid when invalid, keyboard-clear control.

SelectMenu
- Anatomy: label, trigger, value, popup, option list, option rows, validation message.
- Variants: single, searchable; small, medium, large.
- States: closed, open, focused, option-hover, option-selected, disabled, invalid.
- Usage: bounded choices such as sorting or status.
- Anti-patterns: custom list without keyboard behavior, inaccessible hover-only options.
- Accessibility: use native select where practical; otherwise implement combobox/listbox semantics and Arrow-key navigation.

CollectionItem
- Anatomy: row/card, selection control, identifier, title, metadata, status, trailing actions.
- Variants: table-row or stacked-card; compact or comfortable; selectable or read-only.
- States: resting, hover, focus-within, selected, disabled, skeleton, error.
- Usage: homogeneous resource collections.
- Anti-patterns: row-wide click conflict with nested controls, truncated status without accessible text.
- Accessibility: table semantics for tables; list/article semantics for cards; labeled selection control.

DetailPanel
- Anatomy: optional scrim, panel, heading, close control, tabs, scrollable body, sticky footer.
- Variants: overlay or docked; standard or wide.
- States: closed, entering, open, dirty, saving, saved, validation-error, exiting.
- Usage: inspect or edit selected item without leaving the canvas.
- Anti-patterns: stacked panels, silent loss of unsaved changes, horizontal body overflow.
- Accessibility: dialog and aria-modal for overlays; labeled aside when docked; focus trap and restoration.