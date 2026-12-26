---
name: on-web-typography
description: Use when text on a page is hard to read, when type feels generic or unconsidered, when choosing or pairing typefaces, or when setting up a type scale, measure, leading, webfont loading and responsive text for a real site.
---

# On Web Typography

Typography is the interface. Get measure, scale and leading right before adding personality.

## Choosing type

- Pick for the job: a neutral workhorse for UI and body, personality only where there is room (headings, marketing).
- One family is enough for most products. Two only if they contrast clearly (serif vs sans, or geometric vs humanist) and you have a reason.
- Judge a candidate in situ, at the sizes and weights you will ship, with real copy - not in a specimen at 96px.
- Check what you actually get: number of weights, italics, tabular figures, small caps, language coverage.
- Prefer families with a variable version; it costs one file and gives you the weight range you will end up wanting.

## Scale and hierarchy

- Set a modular scale (for example 1.125-1.25 ratio) and use only those steps.
- Body copy is the anchor: choose it first, then derive everything else from it.
- Vary size, weight, case and colour together, sparingly. One clear step beats four subtle ones.
- Headings need less leading than body; small text needs more.
- Keep hierarchy consistent across pages; a heading level should look the same everywhere it appears.

## Measure, leading, alignment

- Measure 45-75 characters per line; about 66 is a good default. Set it with `max-width` in `ch`.
- Leading 1.4-1.6 for body; 1.1-1.3 for display sizes; 1.6-1.8 for very small text.
- Left-align. Justified text on the web produces rivers and bad word spacing unless hyphenation is carefully tuned.
- Do not centre more than a line or two; centred long text destroys the return sweep.
- Set paragraph spacing instead of blank lines or `<br>`; keep it proportional to line-height.

## Detail

- Tracking: tighten large display type slightly, loosen all-caps and small text.
- Use real small caps, real italics, and tabular or lining figures where the context calls for them (tables, prices, timers).
- Avoid ultra-light weights at small sizes and on dark backgrounds; they disappear.
- Underlines for links, or a strong enough colour difference to not rely on colour alone.
- Widows, orphans and single-word last lines are worth a manual fix on short marketing copy.

## Loading and performance

- Subset fonts, preload the one file used above the fold, and use `font-display: swap` (or `optional` for large display faces).
- Always define a fallback stack matched for metrics so the swap does not shift layout; test with the webfont blocked.
- Cap the number of files: two families at three weights each is already five requests.
- Test at 200% zoom and with the browser's minimum font size raised; nothing should clip or overlap.

## Review checklist

- [ ] Is body text at least 16px with 1.5 leading?
- [ ] Is every paragraph within 45-75 characters?
- [ ] Does the scale have clear steps, with no near-duplicate sizes?
- [ ] Is anything justified, centred over multiple lines, or set in a light weight on a dark background?
- [ ] Do headings keep the same treatment on every page?
- [ ] Are numbers in tables and prices tabular?
- [ ] Does the page hold up with the webfont blocked (no layout shift, readable fallback)?
- [ ] At 200% zoom, does text still fit its containers?

## Common fixes

- Wall of text: add `max-width: 66ch`, raise leading to 1.55, add paragraph spacing, break with subheads.
- Mushy hierarchy: cut to three sizes, make the top step noticeably bigger, drop one weight.
- Generic look: change one thing only - the body typeface - and re-evaluate.
- Text jump on load: preload the primary weight, `font-display: swap`, metric-matched fallback.
