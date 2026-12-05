# CSS layout — recipes

Reference for the [`css-layout`](../SKILL.md) skill. Values in angle brackets come from the project's tokens.

## Primitives

```css
/* Stack: vertical rhythm without sibling margins */
.stack { display: flex; flex-direction: column; gap: var(--space-<n>); }

/* Cluster: a row that wraps (buttons, tags, toolbars) */
.cluster { display: flex; flex-wrap: wrap; gap: var(--space-<n>); align-items: center; }
.cluster > * { flex-shrink: 0; }

/* Auto grid: as many columns as fit, never narrower than the minimum */
.grid { display: grid; gap: var(--space-<n>);
  grid-template-columns: repeat(auto-fit, minmax(min(100%, <min-size>), 1fr)); }

/* Sidebar: side panel that drops under the content when space runs out */
.with-sidebar { display: flex; flex-wrap: wrap; gap: var(--space-<n>); }
.with-sidebar > :first-child { flex-basis: <sidebar-size>; flex-grow: 1; }
.with-sidebar > :last-child { flex-basis: 0; flex-grow: 999; min-inline-size: 50%; }

/* Readable column */
.measure { max-inline-size: 70ch; margin-inline: auto; padding-inline: var(--space-<n>); }

/* Row with a shrinking label and fixed trailing content */
.row { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: var(--space-<n>); align-items: center; }
```

## Container queries

```css
.card { container-type: inline-size; }
@container (inline-size < <breakpoint>) {
  .card__meta { grid-column: 1 / -1; }
}
```

Use a container query when the same component appears in containers of different widths (sidebar and main area). Use a media query for page-level changes (navigation collapses).

## Fluid type and space

```css
--text-lg: clamp(<min>, <preferred with vi unit + rem>, <max>);
```

Always include a `rem` part in the preferred value so text still scales with user font size.

## Long content

```css
.text-safe { overflow-wrap: anywhere; }
.clamp-2 { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; overflow: hidden; }
.media { aspect-ratio: 16 / 9; object-fit: cover; inline-size: 100%; }
```

A clamped or truncated value must be fully available elsewhere (tooltip on focus and hover, detail view).

## Cascade

```css
@layer reset, tokens, base, components, utilities;
.button:where(.is-quiet) { /* zero added specificity */ }
```

## Stress fixture

Render every component once with: the longest realistic string in each text slot, a 60-character unbroken token (URL, hash), 0, 1 and 100 items, missing images, RTL direction where supported, 200% zoom and the text-spacing override from the accessibility standard.
