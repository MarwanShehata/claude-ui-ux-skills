---
name: microinteractions
description: Use when designing or reviewing the small moments in an interface - button presses, toggles, loading, toasts, inline validation, saved states, notifications and animation timing. Covers triggers, rules, feedback and loops, with concrete timings and failure handling.
---

# Microinteractions

Every small interaction has four parts: a trigger, rules, feedback, and loops and modes. Design all four or the interaction will feel broken at the edge.

## Trigger

- Manual triggers must be discoverable: a visible control, not a hover, long-press or swipe with no alternative.
- System triggers (new message, sync finished, session expiring) must be worth interrupting for. If it can wait, it goes in a list, not a popup.
- One trigger, one outcome. A control that does different things depending on hidden state needs visible modes.

## Rules

- Keep the rules short enough to state in one sentence. If you cannot, split the interaction.
- Define what happens on: success, failure, slow network, repeat click, and cancellation.
- Prevent double submission at the rule level, not by disabling with no explanation.
- Optimistic UI for actions that almost always succeed (toggle, like, rename); reconcile and offer a clear failure path for the rest.

## Feedback

- Timing: under 100ms feels instant; under 1s keeps flow if you show immediate acknowledgement; over 1s needs visible progress; over 10s needs progress plus a way out.
- Feedback must be proportional. A full-screen takeover for saving a draft is wrong; silence for a destructive delete is also wrong.
- Use animation to show cause and effect: where a thing came from, where it went, what changed. Duration 150-300ms, ease-out entering, ease-in exiting, no bounce on frequent actions.
- Never block input for a purely decorative animation.
- Stack feedback by priority and never stack toasts on top of toasts; pick one channel per event type (inline, banner, toast, modal).
- Text in feedback says what happened and what to do next, in the user's words.
- Respect `prefers-reduced-motion`; replace movement with a cross-fade or instant change.

## Loops and modes

- Short loops: the interaction repeats within a session (typing, scrolling). Make it cheap and quiet.
- Long loops: the interaction repeats over days (habits, notifications). Reward use, do not nag; every reminder has a cost.
- Modes must be visible and escapable. The user should always know which mode they are in and how to leave it.
- Destructive modes (delete, multi-select) get their own visual state and a clear exit.

## Patterns worth getting right

- Toggles: change state instantly, show the new state, persist it, and confirm with the value not a toast.
- Inline validation: validate on blur or submit, not on every keystroke; keep the error visible until fixed.
- Loading: skeleton for content-shaped waits, spinner for short unknown waits, progress bar for known long ones.
- Toasts: short, dismissible, never the only record of something important.
- Undo beats confirmation for reversible actions; show the undo affordance for a few seconds.
- Copy/save actions: confirm with a state change on the control itself.

## Review checklist

- [ ] Does every trigger have a visible, touch-friendly control?
- [ ] Can I state the rule for each interaction in one sentence?
- [ ] Is there feedback within 100ms for every action?
- [ ] Is any feedback out of proportion (too loud, too quiet, stacked, duplicated)?
- [ ] Is anything over 1s shown without progress?
- [ ] Does failure have a defined, visible path - retry, undo, or a message that explains?
- [ ] Are double clicks, repeat submits and cancellations handled?
- [ ] Does animation explain a change rather than decorate it, and does it respect reduced motion?
- [ ] Are modes visible and escapable?

## Common fixes

- Dead-feeling button: add a pressed state, a pending state, and a result state on the control.
- Toast spam: batch into one message, or move to an inline status area.
- Form that errors while typing: validate on blur, keep messages beside the field.
- Spinner over an empty page: render the layout immediately with skeletons in the content slots.
