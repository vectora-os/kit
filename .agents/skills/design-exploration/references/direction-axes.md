# Design exploration — direction axes

Reference for the [`design-exploration`](../SKILL.md) skill. Directions must differ on at least three axes. Every value chosen here still passes the [accessibility standard](../../../../standards/accessibility.md).

## Axes

| Axis | Ends of the range | What changes |
| --- | --- | --- |
| Layout concept | single column · split panes · card grid · table-first · canvas | Where the eye lands; how much fits above the fold |
| Density | airy · comfortable · compact | Row height, padding, how many items per view |
| Type | one family · sans + serif · sans + mono · display + text | Voice; headings carry most of the personality |
| Type scale | flat (small steps) · dramatic (large steps) | Hierarchy strength |
| Colour | neutral + one accent · tinted neutrals · dark-first · high-chroma | Mood; accent marks only the primary action and status |
| Shape | sharp · softly rounded · pill | Formality; nested radius rules still apply |
| Depth | flat with borders · soft elevation · layered surfaces | How overlays and groups separate |
| Motion | none · functional · expressive | Feedback and continuity; always honours reduced motion |
| Imagery | none · icons only · illustration · product screenshots · data as decoration | Warmth and explanation |

## Starting points by tone

These are starting points to diverge from, not presets to copy.

- **Calm, trustworthy, dense** — table-first, compact, sans + mono for identifiers, tinted neutrals with one accent, sharp or slightly rounded, borders over shadows.
- **Editorial, considered** — single column, comfortable, serif display headings with a sans body, generous type scale, almost no colour, imagery from the product itself.
- **Technical, fast** — split panes, compact, monospace accents, dark-first with light theme parity, functional motion only.
- **Friendly, guided** — card grid, airy, rounded, a warm accent, illustration in empty states, expressive but short motion.

## Token sketch shape

```css
:root {
  --font-heading: <family>; --font-body: <family>; --font-mono: <family>;
  --text-sm: <size>; --text-md: <size>; --text-lg: <size>; --text-xl: <size>;
  --color-surface: <c>; --color-surface-raised: <c>; --color-text: <c>; --color-text-muted: <c>;
  --color-border: <c>; --color-accent: <c>; --color-on-accent: <c>;
  --color-success: <c>; --color-warning: <c>; --color-danger: <c>;
  --space-1: <base>; /* scale = multiples of the base */
  --radius-sm: <r>; --radius-md: <r>;
  --shadow-overlay: <shadow>;
  --motion-fast: <duration>; --motion-ease: <easing>;
}
```

Write the contrast of each text and border pair next to the sketch. Fonts come from the system stack or from fonts the project already ships; a new font or asset source is a dependency decision for the owner.
