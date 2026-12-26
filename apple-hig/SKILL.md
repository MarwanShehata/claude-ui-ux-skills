---
name: apple-hig
description: Use when designing or reviewing an iOS, iPadOS, macOS or web UI that should feel native to Apple platforms - layout, safe areas, touch targets, system typography, dark mode, motion, accessibility, navigation and alerts, following Apple's Human Interface Guidelines.
---

# Apple Human Interface Guidelines

Clarity, deference, depth: the content is the interface, the chrome recedes, and hierarchy gives structure.

## Layout

- Respect safe areas and the notch/home indicator; nothing critical under system bars or the keyboard.
- Lay out on an 8pt grid; use consistent margins and gutters rather than pixel-fiddling.
- Touch targets at least 44x44pt (iOS) with visible spacing between adjacent targets.
- Group related controls; align to edges; avoid arbitrary one-off spacing values.
- Support every size class: compact width, regular width, split view, landscape, and the largest text sizes.

## Typography

- Use the system font (SF) unless a brand face earns its place; system type gets Dynamic Type, optical sizing and language support for free.
- Body text at 17pt on iOS by default; support Dynamic Type and never hard-code a size that cannot scale.
- One or two families maximum. Use weight for emphasis, not extra colours.
- All-caps only for small labels, with added tracking; avoid light weights at small sizes.
- Respect the user's text size: layout must reflow, not clip, at the largest accessibility sizes.

## Colour and appearance

- Use semantic and dynamic colours so dark mode works without a second design.
- Do not hard-code hex values that only work in light mode; check both appearances for contrast.
- Body text 4.5:1 minimum, large text and non-text UI 3:1.
- Never convey meaning by colour alone; pair with an icon, label or position.
- Use tint/accent colour for interactive elements, consistently, and keep it out of non-interactive decoration.

## Navigation

- Tab bar for top-level destinations (three to five), sidebar on iPad/macOS, hierarchy push for depth.
- The back button carries the previous screen's title; never rename it to something generic.
- Titles large and clear at the top of a scroll view; search in the expected place.
- Modals are for a focused, short task with an explicit cancel; never bury navigation inside a modal.

## Controls and feedback

- One prominent primary button per screen; destructive actions in red, away from the primary.
- System controls before custom ones; a custom control must beat the system one on clarity, not novelty.
- Immediate feedback for every tap: pressed states, progress for anything over a moment, haptics sparingly and semantically.
- Motion should explain a change, be interruptible, and be replaced or reduced when Reduce Motion is on.

## Accessibility

- Label every control for VoiceOver; give images meaningful alt text or mark them decorative.
- Support Voice Control, Switch Control, full keyboard navigation on macOS/iPadOS, and Reduce Transparency/Increase Contrast.
- Do not trap focus, do not rely on hover, do not autoplay audio.
- Test with VoiceOver and the largest text size before shipping.

## Content and states

- Loading: skeleton or inline progress, never a blocking spinner over content that could already show.
- Empty states explain what will appear and how to start.
- Errors appear inline where the problem is, with a way forward.
- Localise: allow 30-40% text expansion; no text baked into images.

## Review checklist

- [ ] Are safe areas and the keyboard respected everywhere?
- [ ] Are all tap targets at least 44x44pt with spacing?
- [ ] Does the layout survive the largest Dynamic Type size and both orientations?
- [ ] Does dark mode use semantic colours and keep contrast?
- [ ] Is there exactly one primary action per screen?
- [ ] Is navigation conventional (tab bar/sidebar/push) with a labelled back button?
- [ ] Does every control have an accessibility label, and is it reachable by keyboard/VoiceOver?
- [ ] Does motion respect Reduce Motion, and does the app work with Reduce Transparency?
- [ ] Are empty, loading and error states designed?
- [ ] Is meaning ever carried by colour alone?

## Common fixes

- Cramped rows: raise to 44pt minimum, add vertical padding, align text baselines.
- Dark mode afterthought: swap hard-coded colours for semantic ones, re-check contrast.
- Custom tab bar: use the system one; it already handles safe areas, labels and accessibility.
- Blocking spinner: show the shell and a skeleton for the parts still loading.
