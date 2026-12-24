ActionButton
- Anatomy: root, icon, label, spinner.
- Variants: primary uses accent background; secondary uses surface and border; subtle is transparent; critical uses critical surface.
- States: hover changes surface, focus uses visible ring, active uses pressed surface, disabled uses reduced opacity, loading locks width.
- Usage: place one primary action per action group.
- Anti-patterns: mixed heights, multiline labels, decorative icons announced as content.
- Accessibility: native button, accessible name, 44px touch target, focus-visible styling.

TextInput
- Anatomy: wrapper, label, frame, native input, clear control, message.
- Variants: text, search, numeric; small, medium, large.
- States: hover border, focused ring, filled value, invalid critical border, disabled muted surface, readonly dashed border.
- Usage: toolbar filters and panel forms.
- Anti-patterns: label replaced by placeholder, hidden clear action, layout jump on errors.
- Accessibility: visible label, linked description/error, keyboard-operable clear action, readable placeholder contrast.

SelectMenu
- Anatomy: label, trigger, popup, option list, option, message.
- Variants: single, searchable; compact, standard.
- States: closed, open, focused, highlighted option, selected option, disabled, invalid.
- Usage: sorting, filtering, and bounded parameter selection.
- Anti-patterns: popup detached from trigger context, selection dependent on color alone.
- Accessibility: correct combobox/listbox semantics, active descendant or roving focus, Escape closes and restores trigger focus.

StatusBadge
- Anatomy: pill container, geometric indicator, explicit text.
- Variants: neutral, positive, warning, critical.
- States: static, disabled-context.
- Usage: concise state communication in rows, cards, and panel headers.
- Anti-patterns: color-only meaning, unexplained codes, interactive behavior on a static badge.
- Accessibility: text remains visible; indicator shape and text supplement color.

DetailPanel
- Anatomy: scrim, panel, header, title, close button, tab bar, body, footer.
- Variants: overlay or docked; standard or wide.
- States: closed, entering, open, dirty, saving, saved, validation-error, exiting.
- Usage: contextual inspection and editing.
- Anti-patterns: primary navigation inside panel, hidden unsaved changes, nested overlays without a clear return path.
- Accessibility: labeled dialog or aside, focus containment for overlay mode, Escape support, restored focus, reduced-motion transitions.