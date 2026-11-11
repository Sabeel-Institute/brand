---
name: sabeel-brand
description: Apply the Sabeel Institute brand accurately and appropriately — the Option 1 palette (the five colours, their roles and proportions, the accessibility-driven text and gold cuts, the single-light-theme rule) and the logo (which version to use where, small sizes, icons), with the logo files. Use when designing or building any Sabeel Institute surface (the kanban app, the time tracker, the recording app, web pages, flyers, printed statements, illustrations, charts, icons).
---

# Sabeel Institute brand: colours and logo

The brand palette is **"Option 1"** (designer, 2026-07-21). It supersedes the
older colour-usage-guide JPG. The same five colours are used across every Sabeel
surface, so this skill is the one place to get them right.

**Read the whole thing before picking a colour.** The palette is small and the
mistakes are specific: using taupe for body text, using gold where it can't be
read, saturating raspberry into a background, or inventing a dark theme.

The latest version of this skill, with the logo files, is in
[Sabeel-Institute/brand](https://github.com/Sabeel-Institute/brand) under
`skills/sabeel-brand/`. Change the brand there first.

## The five brand colours

| Colour | Hex | Share | Role |
|---|---|---|---|
| **Warm Ivory** | `#F6EBDD` | ~35% | Foundation — page and card backgrounds, forms |
| **Soft Sage** | `#A8B89A` | ~30% | Calm & community — alternate sections, footers, decor, success |
| **Dark Raspberry** | `#83114F` | ~20% | Brand identity — headings, buttons, links, CTAs. A **plum**, not a red |
| **Antique Gold** | `#C6A15B` | ~10% | Elegance — dividers, borders, small accents, hover |
| **Mushroom Taupe** | `#A58D7A` | ~5% | Support — captions, borders, shadows |

The proportions matter as much as the hexes. The base is ivory and sage, light
and airy. Raspberry is the identity, spent **with purpose** — a button, a
heading, a link — never a full-bleed background wash. Gold is a garnish:
dividers, a focus ring, a selected state. If a layout is more than a fifth
raspberry or shows large fields of gold, it is off-brand even with the right
hexes.

### Chrome vs content: where raspberry may and may not go

The proportion rule is easy to honour in *content* and quietly break in
*chrome* — nav headers, app bars, sign-in and splash screens. Two Sabeel apps
diverged on exactly this while sharing identical hexes: one painted a raspberry
app bar on every screen and a full-raspberry sign-in, the other kept ivory
throughout. Both authors read "raspberry with purpose" and answered the chrome
question differently, because it was never stated. It is now:

- **Backgrounds and content areas are ivory.** Always. Never raspberry.
- **Chrome is ivory too** — a nav header / app bar is a dark title
  (`text.primary`) and a plain/taupe back control on the ivory canvas, **not** a
  raspberry bar. A brand-coloured app bar repeated on every screen puts raspberry
  well past its ~20% share; that it is "just the header" does not exempt it.
- **Sign-in / splash / auth is an ivory screen** — the logo (main version, see
  below) on the ivory canvas, a heading, and a raspberry *button*. It is
  **not** a full-bleed raspberry field. A whole screen of raspberry is the
  "background wash" the proportion rule forbids, and it is the single most
  common way to blow the budget.
- **Raspberry earns its place on:** primary buttons, selected/active states,
  links, headings, and small key accents — the things a person acts on or reads
  as the brand, not the surface they sit on.

The check that catches this: **put two Sabeel apps side by side.** They must read
as one identity. Verifying a screen against its *own* previous version confirms
the hexes changed; only the side-by-side exposes a proportion/chrome drift, and
that is the comparison that is easy to skip.

## Accessibility: three cuts you must know

The palette is a *brand* palette; two of its colours fail WCAG contrast in the
uses people reach for first. Legibility wins, and these are the sanctioned
substitutes.

1. **Never set body text in Mushroom Taupe.** `#A58D7A` on ivory is ~2.7:1, well
   under the 4.5:1 minimum. Use:
   - **Primary text `#3A2F28`** — deep warm brown, ~11:1. Same family, reads.
   - **Secondary text `#6A5748`** — darkened taupe, ~5.8:1.
   - Keep true taupe `#A58D7A` for **captions, borders, dividers, shadows** —
     where softness is the point and contrast is not load-bearing.

   **The test for muted-vs-secondary**, since it decides many sites at once: use
   true taupe (`muted`) only for text you could delete without losing
   information — placeholders, field hints, a legend key, a timestamp/metadata
   line, a decorative dev label. Anything that *conveys content* — a value, a
   status word, an empty-state message, a field label, a note someone typed — is
   `secondary`. When unsure, choose `secondary`: at 2.7:1, true taupe is genuinely
   hard to read, so the only safe home for it is text that carries no load.

2. **Gold cannot be read as text or a signal at brand strength.** `#C6A15B` on
   ivory is ~2.1:1. Deepen it for any job where it must be *read*:
   - **Gold as text** (a label, a badge caption): `#795E2A` (~5.2:1).
   - **Gold as a status/warning signal**: `#977535` (~3.6:1, fine for a UI dot
     or icon at ≥3:1).
   - Leave gold true (`#C6A15B`) only where it is **decoration** — a divider, a
     hairline border, a hover tint.

3. **Raspberry is comfortable.** `#83114F` on ivory is ~8.3:1, and ivory
   (`#F9F2E9`) on a raspberry fill is ~8.8:1. Headings, links and primary buttons
   are fine exactly as specified. Text on a raspberry surface should be **warm
   ivory, never pure white** (`#F9F2E9`); a *quieter* line on that fill (a
   timestamp, a subtitle) can be a muted ivory-pink like `#D0A3B3` (~4:1 on the
   plum) rather than full ivory.

**These cuts are measured ON IVORY, and they do not transfer to the raspberry
surface.** The gold cut in particular *inverts* there: on a dark plum fill, **true
gold `#C6A15B` reads (~3.7:1) and the deepened `#795E2A` reads worse**, because the
background is dark, not light. So gold-on-ivory → deepen it; gold-on-plum → leave
it true. Whenever you put a palette colour on anything other than ivory, re-check
the pair against that background — the ivory table below is not a general answer.

## Single light theme — there is NO dark mode

The Sabeel apps ship **one light appearance** (decided 2026-07-21). Do not add a
dark theme, a `prefers-color-scheme` branch, or a "derived dark" palette to a
Sabeel surface unless the team explicitly reverses this. A dormant dark theme
was deliberately removed rather than disabled, precisely so it does not creep
back. On native apps, `userInterfaceStyle` is pinned to `"light"`.

If you are building a *standalone* web page (a landing page, a preview) that is
not one of the apps, you may still honour the viewer's OS theme for the page
chrome — but the brand specimens themselves render in these fixed light values.

## Applying it in an app: semantic tokens, one file

Both Sabeel apps put **every** colour behind role-named semantic tokens and
forbid raw hex literals in screens (ESLint-enforced), with a single palette file
as the only exception. Follow the same discipline — it is what made the Option 1
refresh a one-file change. Names describe **role, not appearance**
(`text.muted`, never `text.grey`).

**What is authoritative here is the values, the roles, and the accessibility
cuts** (above and below). The token *tree* is not — its shape is an app
implementation choice, so the block below is **one working derivation**, not a
spec to copy verbatim. A given app adds, drops or renames tokens to fit what it
actually renders (this is how it should be — see "per-app extensions").

```
bg.canvas       #F6EBDD   app background
bg.surface      #FBF6F0   cards, sheets, rows (a touch brighter, so they lift)
bg.raised       #FFFFFF   menus, a dragged card
bg.inset        #E7DDD0   inputs, recessed areas
bg.accentSoft   #E6CCC9   tint behind a selected/active item
bg.dangerSoft   #F8E4E1   tint behind destructive confirmation

text.primary    #3A2F28   body text
text.secondary  #6A5748   secondary text
text.muted      #A58D7A   captions, placeholders (NOT body)
text.inverse    #F9F2E9   text on a raspberry fill
text.accent     #83114F   links, brand text
text.danger     #A32218

border.subtle   #DFD1C1
border.strong   #C9B7A7

accent.base     #83114F   primary buttons, brand
accent.hover    #660D3E
accent.onAccent #F9F2E9

feedback.danger   #A32218   (~6.4:1 on ivory)
feedback.success  #4E7A43   sage darkened to read (~4.3:1)
feedback.warning  #977535   gold deepened to read (~3.6:1)
```

**Feedback colours are a FUNCTIONAL scale, not brand colour.** Red/amber/green
must read as urgency; do not replace them with brand hues. They are tuned to sit
beside the palette (and now that raspberry is a plum, the reds no longer risk
reading as it) and to stay mutually distinguishable.

### Per-app extensions (do not push these back into this skill)

The token tree above stops at what is common. Anything an app needs beyond it is
a **product decision that lives in that app**, not a brand fact — keeping it out
of here is what stops this shared skill from drifting into one app's
implementation. Two kinds come up:

- **A functional category/priority scale** (e.g. a kanban board's
  none/low/medium/high/urgent). Same rule as feedback — a functional scale, not
  brand colour, tuned to stay mutually distinct and legible on ivory — but the
  *scale itself* belongs to the app that has that feature. An app without the
  feature has no such tokens.
- **Decorative gold or sage accents.** Some surfaces use gold and sage as
  deliberate accents more than others. Add explicit tokens rather than
  hardcoding — e.g. `accent.gold #C6A15B` (decorative only), `accent.goldText
  #795E2A` (gold as text), `accent.sage #A8B89A`, and for a quiet line on the
  raspberry fill, `accent.onAccentMuted #D0A3B3`. Note the split: gold-as-text
  and gold-as-decoration are **different tokens**, because of the contrast cut.

## Fixed swatch sets (labels, categories)

When users pick a colour (board labels, tags), offer a **fixed set**, never a
free picker — a free picker guarantees someone chooses something that vanishes on
ivory. A set that works: the brand raspberry `#83114F`, gold `#C6A15B`, a
darkened sage `#4E7A43`, taupe `#A58D7A`, plus clay `#A32218`, burnt orange
`#C2611F`, slate `#3E6B8A`, violet `#6B4C8A`. Keep any additions mutually
distinct (aim for ΔE > ~15) and legible on the ivory surfaces.

**Do NOT render the chip's own text in the swatch colour.** A tag/label chip that
colours its label the same as the swatch reads fine for raspberry and clay and
fails the instant the swatch is light — the gold chip's text lands at ~2.1:1 and
is barely readable. Put the colour where contrast does not matter (a filled dot,
a left bar, a thin outline) and keep the **text** at `text.primary`/`secondary`.
The swatch communicates the colour; the word communicates the word. This is the
same cut as gold-as-text above, and it is easy to miss because most of the set is
dark enough to hide it — you only see it on the light swatch, on a real screen.

## Section and role icons

When building Sabeel web pages or apps with distinct sections or role highlights—such as **"Meet the Teachers"** and **"From Student to Service"**—use distinct, realistic, and representative icons for each role to reflect real-life concepts rather than generic shapes or identical avatars.

- **"Meet the Teachers" icon:** Use imagery representing instruction, scholarship, or guidance (such as an open book/mushaf, a teaching podium, or a teacher figure with an open text).
- **"From Student to Service" icon:** Use imagery representing active learning transitioning into community service (such as a student with a notebook/scroll transitioning into hands in service or community outreach).
- **Icon style and consistency:**
  - Keep a uniform stroke weight and line style across all section icons on the same page.
  - Use brand palette colours (such as Dark Raspberry `#83114F` or Soft Sage `#A8B89A`) for key strokes, with Antique Gold `#C6A15B` for small accents.
  - Ensure icons maintain a clear contrast against Warm Ivory `#F6EBDD` or surface cards (`#FBF6F0`).

## The logo

The logo (designer, 2026-09-28) replaced the earlier black-and-gold one. It is a
stacked lockup: Arabic calligraphy reading *Sabeel* in raspberry with a gold
accent stroke, above the wordmark — **SABEEL** in raspberry and **INSTITUTE** in
taupe, both in widely spaced serif capitals. Use the designer's files as they
are: no plate and no tint (a flat `tintColor` throws the gold and taupe away),
and no recolouring or rearranging of the parts.

- **Main version** (raspberry, gold, taupe; transparent PNG). The logo for every
  Sabeel surface: on the ivory canvas and the other light surfaces, which is
  everywhere, since Sabeel surfaces are light-only.
- **Reverse version** (calligraphy and SABEEL in warm ivory, the same gold
  stroke, INSTITUTE in the same taupe; transparent PNG). Only for a dark or
  raspberry field, such as a raspberry band. Its file has two small ivory
  diamonds centred below INSTITUTE that the main version lacks; confirm with the
  designer before using it.
- **Small sizes.** INSTITUTE is about 5% of the lockup's height, so it reads only
  when the lockup is about 130 px tall; smaller, it becomes a fine line, which
  is acceptable in a header. SABEEL stays legible down to about 60 px tall.
- **Icons** (favicons, app icons). The wordmark is illegible at icon size, so
  use the calligraphy alone, centred on an ivory tile. The tile also keeps the
  icon visible on dark browser tabs and launchers.

The files are in this skill's `logo/` folder:

- `sabeel-logo.png`: the main version on a transparent background, cropped to
  the artwork (3756 × 3017 px).
- `sabeel-logo-ivory.png`: the reverse version, likewise (3676 × 3490 px,
  including the two diamonds).
- `sabeel-icon.png`: the icon, 1024 × 1024 px: the calligraphy across 76% of
  the width of an opaque ivory square. Scale it down for favicons and app
  icons.
- `sabeel-mark-earlier.png`: the calligraphy of the logo before 2026-09-28,
  black with a gold stroke, its wordmark removed (1536 × 949 px): the mark
  of the apps' icons, beside each app's badge. Nothing else uses it.

### The apps' icons

Every Sabeel app's icon is made by this skill's `tools/make-app-icons.py`
and written into that app's repository: `app/assets/icon.png`,
`adaptive-icon.png`, `favicon.png`, and the Android launcher resources Gradle
compiles (each app commits `android/`, so `app.json` alone changes nothing a
build sees). Nothing in an app's icon is edited by hand.

```sh
uv run tools/make-app-icons.py lms --repo <path to the lms repository>
uv run tools/make-app-icons.py lms --repo <path> --check   # compare, write nothing
```

Every app carries the same mark, the calligraphy before 2026-09-28
(`sabeel-mark-earlier.png`), with a raspberry badge saying which app: a
mortarboard (`lms`), a board (`kanban`), a stopwatch (`timetracker`). One
family, told apart by the badge. Android's adaptive foreground keeps the
composition inside the central 72dp a launcher shows; the square icon (the
iPhone, an older launcher, the Play listing, a browser tab) shows the whole
tile, so it draws the composition 1.35 times larger, 74% of the width.

`--check` proves no ink leaves the circle every Android launcher keeps, no
badge hides calligraphy and the square icon stays clear of its corners, and
lists any of the app's icon files that differ
from what the generator makes. Run it after changing the logo, the generator
or an app's icons.

## Quick do / don't

- **Do** carry the base with ivory and sage; spend raspberry sparingly on the
  things that matter; garnish with gold.
- **Do** use `#3A2F28`/`#6A5748` for text and keep taupe for captions/borders.
- **Do** deepen gold (`#795E2A` text, `#977535` signal) whenever it must be read.
- **Don't** set body text in Mushroom Taupe or read-critical text in gold.
- **Don't** wash a large area in raspberry, or scatter big fields of gold.
- **Don't** add a dark theme.
- **Don't** hardcode a hex in a screen — route it through a semantic token.

## Contrast cheat-sheet (on Warm Ivory `#F6EBDD`)

| Foreground | Ratio | Verdict |
|---|---|---|
| text.primary `#3A2F28` | 11.0 | body ✓ |
| text.secondary `#6A5748` | 5.8 | body ✓ |
| accent `#83114F` | 8.3 | body ✓ |
| gold-as-text `#795E2A` | 5.2 | body ✓ |
| success `#4E7A43` | 4.3 | large/UI ✓, borderline for small body |
| danger `#A32218` | 6.4 | body ✓ |
| warning `#977535` | 3.6 | UI/large ✓, not body |
| Mushroom Taupe `#A58D7A` | 2.7 | captions/decoration only |
| Antique Gold `#C6A15B` | 2.1 | decoration only |

And ivory `#F9F2E9` on a raspberry `#83114F` fill: 8.8 ✓.

## Right values are not a right screen — look

Every mistake in this skill survives a code review that only checks *the hex is
correct*. The token file can be flawless while the screen is wrong, because the
bugs are about **which token is used where**: content set in `muted`, a chip that
colours its own text, gold reused on a dark fill. All of these had the right
values and the wrong result.

So the values are the start, not the finish. Before calling a colour decision
done, **look at the actual rendered screen** — authenticated, with real content,
on the surface people use (a phone especially, where the low-contrast misuses
show first). A correct palette applied wrongly looks washed-out on someone's
phone outdoors, and no amount of checking the hexes finds it.
