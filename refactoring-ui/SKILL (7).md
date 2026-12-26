---
name: refactoring-ui
description: Use when a web UI technically works but looks flat, cramped, or amateur - weak hierarchy, muddy greys, cramped spacing, random font sizes, flat buttons, or "it just doesn't look designed". Gives concrete rules plus a pass-by-pass checklist for hierarchy, spacing, typography, colour and depth.
---

# Refactoring UI

Tactical UI decisions. Work in passes: hierarchy, then spacing and layout, then type, then colour, then depth, then finishing.

## Hierarchy

- Decide the single most important thing on the screen before touching style. Make it the biggest, boldest, or darkest element; deliberately de-emphasise everything else.
- Build hierarchy with weight and colour, not size alone. Three text colours are usually enough: dark for primary, medium for secondary, light for tertiary.
- Use a small set of font sizes with obvious jumps (12, 14, 16, 20, 24, 32, 48). A 15px vs 16px difference reads as a mistake, not a decision.
- Two or three font weights maximum (400, 500/600, 700). Weight is a hierarchy tool; do not use it for decoration.
- De-emphasise with a lighter colour or lower opacity before shrinking text; shrinking hurts legibility.
- Every screen needs one clear primary action. Secondary actions get lower contrast, tertiary get plain text or a link.

## Spacing and layout

- Start with too much white space, then remove. Cramped is the default failure, not empty.
- Use a spacing scale (4, 8, 12, 16, 24, 32, 48, 64, 96) and only those values.
- Space encodes relationship: things that belong together sit closer than things that do not. If a group needs a border to read as a group, the spacing is wrong.
- Do not stretch content to full width. Constrain measure to roughly 45-75 characters.
- Do not let a design rely on one breakpoint's width. Use a max-width container plus fluid columns.
- Avoid full-width text blocks; avoid centring long paragraphs.
- Right-align numbers in tables, left-align text, and keep column widths stable so rows can be scanned.

## Typography

- Body text at 16px minimum, 1.5 line-height for reading density, tighter (1.1-1.25) for large headings.
- Never use pure black on pure white. Use a very dark grey for text and off-white for surfaces.
- Avoid grey text on coloured backgrounds; use a lighter or darker shade of the background's own hue.
- Keep line-height inversely proportional to size: big text tight, small text loose.
- One typeface is usually enough. If pairing, contrast the two clearly rather than picking two near-identical sans.

## Colour

- Design in greys first. A page should read correctly with no colour at all; colour is emphasis, not structure.
- Build 8-10 shades per hue in HSL by moving lightness, not by guessing hex values.
- Greys need a hint of the brand hue, or they look dead next to colour.
- Saturated colour on large surfaces tires the eye: use it for small areas, icons, and accents.
- Body text contrast at least 4.5:1, large text and UI boundaries at least 3:1. Check, do not eyeball.
- Do not put white text on a light or mid-tone button; if the fill is light, the text must be dark.

## Depth, borders, finishing

- Shadows signal elevation, not decoration. Light source from the top; smaller elements get tighter, subtler shadows.
- Layer shadows (a tight dark one plus a wide soft one) instead of one heavy blur.
- Prefer a background shift or a shadow to a 1px border for separation; borders everywhere make a UI look like a wireframe.
- Add a thin accent border or a coloured background to make an element feel finished without adding chrome.
- Design the states people actually hit: empty, loading, error, long text, no image, one item, 400 items.

## Review checklist

- [ ] Can I name the most important element, and does the styling agree?
- [ ] Are there more than three text colours or more than three font sizes doing hierarchy work?
- [ ] Does any spacing value fall off the scale?
- [ ] Is any paragraph wider than about 75 characters?
- [ ] Does the page still read correctly with colour removed?
- [ ] Do all text/background pairs pass 4.5:1 (3:1 for large)?
- [ ] Do buttons communicate priority by contrast, not by colour alone?
- [ ] Are borders carrying separation that spacing or background could carry better?
- [ ] Are empty, loading and error states designed?
- [ ] Does it survive real content (long names, missing images, 0 results)?

## Common fixes

- Flat page: darken the primary text, lighten the secondary text, increase the gap between sections, make one element clearly dominant.
- Cramped card: double the internal padding, drop the border, add a subtle shadow.
- Amateur buttons: one filled high-contrast primary, the rest outlined or plain text; consistent height and padding.
- Noisy table: remove vertical rules, lighten horizontal rules, right-align numbers, tighten row height, use tabular figures.
- Grey-on-colour illegibility: replace grey with a translucent white or a tint of the background hue.
