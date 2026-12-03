# Component Contracts

## Button
- Anatomy: label, optional icon, progress indicator.
- Variants: primary, secondary, quiet, destructive.
- States: default, hover, active, focus-visible, disabled, loading.
- Usage: use one primary action per region and explicit result labels.
- Anti-patterns: unnamed icon-only control, ambiguous label, unnecessary disabled state.
- Accessibility: native button semantics, 44px target, visible focus, announced loading.

## Input
- Anatomy: label, control, helper text, validation message.
- Variants: text, search, numeric, multiline.
- States: empty, filled, focused, invalid, valid, disabled, readonly.
- Usage: label every field and explain required format.
- Anti-patterns: placeholder-only label, clearing values on error, color-only validation.
- Accessibility: associated label and description, keyboard access, error association.

## Select
- Anatomy: label, trigger, value, menu, option, helper/error text.
- Variants: single-select, grouped, compact.
- States: closed, open, selected, focus-visible, invalid, disabled.
- Usage: use for bounded choices and show the current value.
- Anti-patterns: excessive options, nested menus for simple choices, hidden selection.
- Accessibility: correct select or combobox semantics and keyboard navigation.

## Card/List Item
- Anatomy: heading, supporting content, metadata, status, action.
- Variants: selectable, actionable, compact, loading.
- States: default, hover, selected, focus-visible, disabled, loading.
- Usage: provide one clear destination or action.
- Anti-patterns: competing nested actions, dense ungrouped text, hover-only content.
- Accessibility: meaningful heading, logical order, clear accessible name.

## Dialog
- Anatomy: title, description, content, actions, close control.
- Variants: confirmation, form, informational.
- States: closed, opening, open, submitting, success, error.
- Usage: reserve for interruption or focused decisions.
- Anti-patterns: nested dialogs, destructive default, silent loss of entered data.
- Accessibility: modal semantics, labelled title, focus trap, Escape handling, focus restoration.

## Status Message
- Anatomy: marker, message, optional detail, action, dismiss control.
- Variants: info, success, caution, error.
- States: hidden, visible, dismissing, persistent.
- Usage: place feedback near its cause and provide recovery where applicable.
- Anti-patterns: vague failure text, auto-dismissed critical error, color-only status.
- Accessibility: text-first content, suitable live-region priority, sufficient contrast.