---
name: design-of-everyday-things
description: Use when reviewing discoverability and feedback in an interface - controls that look wrong, hidden state, missing affordances, confusing mappings, destructive actions without undo, or error messages that blame the user. Applies Norman's concepts to web and app UI.
---

# The Design of Everyday Things

Two questions for any screen: can I tell what to do (discoverability), and can I tell what happened (understanding)?

## Core concepts, translated to UI

- Affordance and signifier: a control should look like what it does. If it needs a tooltip to be understood, the signifier is missing. Hover-only affordances fail on touch and for novices.
- Mapping: the control's position and direction should match its effect. Sliders move left-to-right, scrollbars match scroll direction, "up" means up in the layout, not just in the data.
- Feedback: every action gets immediate, informative feedback. Silence reads as a broken button. Feedback must not be so noisy that it becomes the interface.
- Constraints: prevent invalid states instead of validating after the fact. Disable, restrict, or guide rather than error.
- Conceptual model: the user should be able to predict what happens next. Names, groupings and flows should match a model they already have (folders, drafts, inbox, cart).
- Gulf of execution: can they work out what to do? Gulf of evaluation: can they tell what happened? Close both, on every screen.

## Errors

- Distinguish slips (right intention, wrong action - preventable with constraints, confirmation, undo) from mistakes (wrong intention - fixed by clearer models, labels, guidance).
- Design for error rather than for perfect users: assume every field gets garbage, every button gets double-clicked, every step gets abandoned.
- Provide undo instead of confirmation dialogs. Undo is faster for the careful and recoverable for the careless. Reserve confirmation for irreversible, high-cost actions.
- Forcing functions where a mistake is catastrophic: type-to-confirm, hold-to-delete, no destructive action adjacent to a common one.
- Error messages: say what happened, why, and what to do next, in plain words, next to the field. Never blame the user, never say "invalid input" alone, never clear the form.
- Keep the user's work: preserve input on failure, autosave drafts, never lose a filled form to a session timeout.

## State and memory

- Show system state: what is selected, what is saved, what is syncing, what failed, how much is left.
- Recognise over recall: show options, recent items, and defaults instead of expecting memory.
- Progressive disclosure only when it does not hide something needed to decide.

## Human-centred process

- Observe real people using it in their own context; their workaround is the requirement.
- Prototype quickly, test the prototype, iterate on the model rather than on opinions.
- If a user errs repeatedly, the design is at fault, not the user.

## Review checklist

- [ ] Does every interactive element look interactive without hovering?
- [ ] Does every action give feedback within a moment, and is that feedback specific?
- [ ] Can the user always see the current state (selected, saved, pending, failed)?
- [ ] Do controls map to their effects in direction and position?
- [ ] Are invalid states prevented, not just rejected?
- [ ] Do destructive actions have undo, or a forcing function when undo is impossible?
- [ ] Do error messages say what happened and what to do, next to the problem, without losing input?
- [ ] Can a new user predict the next screen before clicking?
- [ ] Are there gestures, long-presses or hidden controls with no visible alternative?

## Common fixes

- Button with no visible result: add a pending state and a confirmation of what changed.
- Confirmation dialog on every click: replace with undo and a short toast.
- Form that wipes on error: preserve values, mark the failing field, keep focus there.
- "Something went wrong": name the failure, the likely cause, and the retry path.
