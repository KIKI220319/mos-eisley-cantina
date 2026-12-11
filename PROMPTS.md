# PROMPTS.md

## Review 1 · Sample AI draft of the features section

| #   | Problem                                                                                                               | Consequence on the page                                                                                                                       | Fix                                                                         |
| --- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1   | **Setup**: `<script src="https://cdn.tailwindcss.com">` inside the section                                            | Loads Tailwind v3 a second time, on top of the v4 script already in the `<head>`. Two versions conflict and the page loads slower             | Delete the script: Tailwind v4 is already loaded in the `<head>`            |
| 2   | **Invented class**: `text-primary-500`                                                                                | `primary` does not exist in the default palette and the page defines no theme, so the class does nothing: the eyebrow keeps the default color | Use a real palette color, e.g. `text-violet-400`                            |
| 3   | **Broken accessibility link**: `<h2 id="features-heading">` while the section says `aria-labelledby="features-title"` | `aria-labelledby` points to an id that no longer exists: screen readers announce the section without a name                                   | Keep `id="features-title"` on the `<h2>`                                    |
| 4   | **Layout fails on a phone**: `grid grid-cols-3` with no breakpoint                                                    | Three columns even at 375px: the cards are squeezed and the text wraps word by word                                                           | Mobile first: `grid grid-cols-1 gap-6 md:grid-cols-3`                       |
| 5   | **Copy changed**: card 2 reads "Discreet booths for discreet business, any night of the week."                        | The owner's fixed copy is lost                                                                                                                | Restore the exact copy: "No questions asked. Back booths, no records kept." |

## Review 2 · My prompt and the agent's diff

**Tool:** GitHub Copilot in VS Code, Agent mode.

### Prompt sent

```text
STACK
HTML + Tailwind v4 Play CDN, already loaded in the <head>. Do not add any <script>, <link> or config. No JavaScript.

SCOPE
Edit only the selected <section id="features"> in index.html. Do not touch anything outside it.

LAYOUT (mobile first)
- Section heading: an <h2> centered, text-3xl font-bold text-white, md:text-4xl. Text: "Why the trip is worth it".
- Under it, a grid of three cards: grid grid-cols-1 gap-6, then md:grid-cols-3.

SEMANTICS AND ACCESSIBILITY
- Keep id="features" and aria-labelledby="features-title" on the section.
- The <h2> must keep id="features-title" exactly.
- One <article> per card, containing: a rounded icon box (size-12 rounded-xl, with aria-hidden="true"), an <h3>, and one <p>.

LOOK
- Dark glass cards: rounded-2xl border border-white/10 bg-white/5 p-6 backdrop-blur.
- Slight lift on hover: transition hover:-translate-y-1 hover:border-white/20.
- Icon boxes: bg-violet-500/15, bg-amber-500/15, bg-fuchsia-500/15.
- h3: text-lg font-semibold text-white. p: mt-2 text-sm text-slate-400.

CONSTRAINTS
- Default Tailwind palette only. No custom color names (no "primary", "brand", etc.): the page defines no theme.
- Use this copy exactly, word for word:
  1. "Live music nightly" / "Sunset to sunrise, loud enough to drown out a bounty hunter."
  2. "Smugglers welcome" / "No questions asked. Back booths, no records kept."
  3. "Droids: see house policy" / "Limits on the floor. Power-down recommended."
```

### Review of the diff

| Check                                           | Result                                                       |
| ----------------------------------------------- | ------------------------------------------------------------ |
| Changes outside the section                     | None: `+32 -0`, additions only                               |
| Unknown classes                                 | None: every class exists in Tailwind v4, no invented color   |
| Card copy, word for word                        | Matches for all three cards                                  |
| `<h2>` has text and keeps `id="features-title"` | Yes: "Why the trip is worth it"                              |
| Layout at 375px                                 | One column, no horizontal overflow; three columns from 768px |

**Deviations found (accepted):**

- The placeholder section was not in `index.html`, so the agent created it after the hero. Lesson: prepare the target block **before** calling the agent.
- The agent added decorative SVG icons in the icon boxes. They are hidden from screen readers (`aria-hidden="true"` on the box), so they stay.
- The section uses `pb-16` instead of `py-20`: no visible gap, since the hero above already has bottom padding.

**Result:** diff accepted unchanged.
