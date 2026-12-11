# FIXES.md

## Legacy menu stylesheet (`menu.css`) breaks the Tailwind page

### Why a plain rule beats a Tailwind class

Tailwind v4 puts its utilities in a cascade layer (`@layer utilities`). `menu.css` is not in any layer. The browser compares layers **before** specificity: unlayered CSS always wins over layered CSS. So a rule as weak as `a { … }` (specificity 0,0,1) beats a class like `.text-white` (0,1,0). In DevTools > Styles, the Tailwind declaration shows up **crossed out** under `@layer utilities`, below the winning `menu.css` rule.

### The three global rules

| #   | Rule in `menu.css`                                               | Tailwind classes it beats                                               | What breaks                                                                                                                      |
| --- | ---------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `* { margin: 0; padding: 0; }`                                   | every `p-*`, `px-*`, `py-*` and `mx-auto`                               | Header loses its padding, content is no longer centered, hero buttons, badge, feature cards and caption lose their inner spacing |
| 2   | `a { color: #f59e0b; text-decoration: underline; }`              | `text-white`, `text-slate-300`, `hover:text-white` on links             | Every link turns amber and underlined: logo, nav links, both hero buttons                                                        |
| 3   | `h2 { font-family: Georgia…; font-size: 2rem; color: #fbbf24; }` | `text-white`, `text-3xl`, `md:text-4xl` and the default sans-serif font | The features heading turns serif, amber and fixed-size                                                                           |

### Fix

- **Delete** the `*` reset: Tailwind's Preflight already resets margins and paddings.
- **Scope** the `a` and `h2` rules to the menu: `.menu a { … }` and `.menu h2 { … }`, so they only reach the menu.
- No `!important`, and no change to the Tailwind classes of the page.
