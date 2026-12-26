# Nine UI/UX skills for Claude

Nine self-contained skills, one per framework. Each is a folder with a `SKILL.md`: frontmatter that tells Claude when to use it, then rules, a review checklist, and the specific fixes to apply. They are built to be loaded as context - rules and checks, not book summaries.

## What each one is for

| Skill | Use it when |
|---|---|
| `refactoring-ui` | The UI works but looks flat, cramped or amateur: weak hierarchy, muddy greys, random font sizes, flat buttons. Rules for hierarchy, spacing, type, colour and depth, pass by pass. |
| `on-web-typography` | Text is hard to read, the type feels generic, or you are choosing and pairing typefaces. Covers scale, measure, leading, alignment, webfont loading and responsive text. |
| `dont-make-me-think` | You need to know whether a page or flow is understandable at a glance: naming, navigation, scanning, clutter, forms, contact paths. A fast pre-ship usability pass. |
| `design-of-everyday-things` | Discoverability and feedback: controls that look wrong, hidden state, confusing mappings, destructive actions with no undo, error messages that blame the user. |
| `apple-hig` | Anything that should feel native to Apple platforms: safe areas, 44pt targets, Dynamic Type, dark mode via semantic colours, motion, VoiceOver, navigation and alerts. |
| `microinteractions` | The small moments: presses, toggles, loading, toasts, inline validation, saved states. Trigger, rules, feedback, loops, with timings and failure handling. |
| `top-design` | The page looks fine but not good, and you need a concrete target. Build a reference set of comparables, compare side by side, extract the decisions, close the gap one dimension at a time. |
| `lean-ux` | Deciding what to build or change next. Turns opinions into hypotheses, success signals and the smallest experiment that could prove you wrong. |
| `steve-jobs-design-review` | Reviewing a finished product for taste and focus: what to cut, judging the whole journey end to end, holding a quality bar. |

## Where the folders go

The nine folders are meant to be copied as-is.

**Claude Code (terminal):**
- Personal, all projects: copy the nine folders into `~/.claude/skills/` so you end up with `~/.claude/skills/refactoring-ui/SKILL.md` and so on.
- One project only: copy them into `.claude/skills/` at the root of that project instead.
- Restart the session or run `/skills` to confirm they are picked up. Each skill loads only when its description matches the task, so the context cost is small.

**Claude apps (claude.ai, desktop, mobile):**
- Skills are uploaded one at a time, as a zip whose `SKILL.md` sits at the root. Use the ready-made archives in `for-claude-ai/` - `refactoring-ui.zip`, `on-web-typography.zip`, and so on.
- Settings, then Capabilities (or Features), then Skills, then upload each zip. Enable them for the conversation you want to use them in.

**Any other agent or tool that reads markdown:**
- Point it at the folder. `SKILL.md` is plain markdown with YAML frontmatter, so anything that can read a file can use it.

## One prompt that runs all nine

> Audit https://your-site.com against all nine design skills. For each skill, give me the three biggest violations: the element, the rule it breaks, and the exact fix. Then one prioritised list of fixes, ordered by how much each changes a stranger's first impression, with the smallest change that closes each gap.

A tighter version when you only want the visual pass:

> Run refactoring-ui, on-web-typography and microinteractions against this page. Show me the checklist results, then the fixes in priority order.

And when the page is being planned rather than reviewed:

> Run lean-ux on this feature idea: write the hypothesis, list the assumptions by risk, and tell me the cheapest test for the riskiest one.

## Notes on sourcing

These are working rules distilled from each framework's well-known principles, written for use rather than as summaries. Two of them carry a note inside the file: `top-design` is built as a reference-and-comparison practice (design-inspiration material is visual, not a body of rules), and `steve-jobs-design-review` is drawn from Apple's design-review practice and Jobs's public statements rather than from a book. If you want the originals in full, the sources are: *Refactoring UI* (Wathan and Schoger), *On Web Typography* (Santa Maria), *Don't Make Me Think* (Krug), *The Design of Everyday Things* (Norman), Apple's Human Interface Guidelines, *Microinteractions* (Saffer), *Top Design* magazine, *Lean UX* (Gothelf and Seiden).
