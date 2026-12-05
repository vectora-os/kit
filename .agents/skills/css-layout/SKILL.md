---
name: css-layout
description: Markup and CSS layout without a framework lock-in — semantic HTML structure, choosing Grid or Flexbox, intrinsic and fluid layouts (minmax, auto-fit, clamp), container queries and content-driven breakpoints, logical properties for RTL, cascade layers and specificity control, custom properties as the token bridge, overflow and long-content handling, stacking contexts, CSS for themes and reduced motion, avoiding layout shift. Use to build or fix page and component layout in any stack (HTML, CSS, layout, responsive, grid, flexbox, container queries, markup, верстка).
metadata:
  category: languages-frameworks
---

# CSS layout

## Purpose

Make layouts that hold up under real content, any viewport, zoom, translation and theme, with as little CSS as possible. Framework skills (`react`, `angular-developer`, `svelte-core-bestpractices`) cover how styles are attached; this skill covers what the markup and the CSS do.

**Use when:** building a page or component layout, fixing overflow, breakage at some width or theme, reviewing markup and styles.

**Not for:** visual decisions — hierarchy, spacing choices, states (`ui-design`); tokens and their pipeline (`design-system`); rendering and bundling (`web-frontend-architecture`); WCAG testing (`accessibility`).

## Inputs

- The wireframe or design and the design system tokens.
- The component library and styling approach the project uses (component styles, CSS modules, utility classes), if any.
- Target viewports, languages (RTL?) and themes.

## Outputs

- Markup and styles, or review findings with `file:line` and the rule broken.
- Screenshots at the smallest and largest target viewport and at 200% zoom.

## Read first

- [Project Brain](../../../project-brain/README.md) — `npm run brain -- query "css layout"` for project conventions.
- [Accessibility standard](../../../standards/accessibility.md) — reflow, text spacing and resize are layout requirements.
- [Layout recipes](references/layout-recipes.md) — patterns used in steps 2–5.
- The project's styling approach and lint rules for CSS, if it has them.

## Steps

1. **Structure first.** Write the semantic HTML before any CSS: landmarks, headings in document order, lists for lists, `button` for actions and `a` for navigation, `table` for tabular data, `form` with labels. Source order equals reading and focus order.
   Done when the page is understandable with CSS disabled.
2. **Pick the layout primitive.** Two-dimensional placement → Grid; one row or column that wraps → Flexbox; vertical rhythm → a stack with `gap`; centred readable column → `max-inline-size` + `margin-inline: auto`. Use `gap` instead of margins between siblings. See [recipes](references/layout-recipes.md#primitives).
   Done when every container uses one named primitive and no sibling margins remain.
3. **Intrinsic before breakpoints.** Let content decide: `repeat(auto-fit, minmax(min(100%, <size>), 1fr))`, `flex-wrap`, `clamp()` for fluid type and space. Add a container query where a component must change shape in narrow containers; a media query only for page-level changes. Breakpoints come from where content breaks, not from device lists.
   Done when the layout works at every width between the smallest and largest target without horizontal scroll.
4. **Robust content.** Handle long words and URLs (`overflow-wrap: anywhere` where needed), long labels, missing images (reserved `aspect-ratio`), many items, and empty containers. Set `min-inline-size: 0` on flex and grid children that must shrink. Use logical properties (`margin-inline`, `inset-block`) so RTL works.
   Done when a stress fixture (longest strings, 0 and 100 items, RTL if supported) renders without overflow or clipping.
5. **Cascade control.** Values come from tokens via custom properties; no raw values where a token exists. Keep specificity flat (classes, `:where()`), order with `@layer` if the project uses layers, no `!important` outside utilities and resets. Stacking: create stacking contexts deliberately and use the project's z-index scale.
   Done when no selector needs an ID or `!important` to win, and z-index values come from the scale.
6. **Themes, motion and stability.** Colours via semantic tokens so themes switch by variables; `color-scheme` set; animations wrapped in `prefers-reduced-motion`; images and embeds reserve space so nothing shifts on load.
   Done when light and dark themes, reduced motion and slow image loading are checked with no layout shift.
7. **Verify.** Screenshot at the smallest and largest target viewport and at 200% zoom; tab through; run the project's CSS lint and visual tests (`visual-regression-testing`) if it has them.
   Done when screenshots are attached and checks pass.

## Best practices

- Fewer wrappers: Grid and `gap` remove most layout divs.
- Size with content (`fit-content`, `min-content`, `ch` for line length) before fixed widths.
- One spacing scale; space between groups larger than inside them (`ui-design`).
- Prefer `:focus-visible`, `:has()` and container queries over JS-driven layout where browser support targets allow.

## Common mistakes

- Fixed heights on text containers, so translations and zoom clip content.
- `100vw` widths that create horizontal scroll next to a scrollbar; use `100%` or `dvi` units.
- Absolute positioning for ordinary layout.
- Visual order changed with `order` or grid placement so focus order no longer matches what users see.
- Media queries tuned to one device width.

## Example

Issue list row broke at 375 px: title pushed the status badge out. Fix: row as Grid `grid-template-columns: minmax(0, 1fr) auto`, title with `overflow-wrap: anywhere` and two-line clamp with full text on focus, badge `white-space: nowrap`; container query stacks metadata under the title below 28rem; screenshots at 320, 1440 and 200% zoom.

## Reusable prompt

```text
Apply the CSS layout skill (.agents/skills/css-layout/SKILL.md).
Context: {{wireframe or design; tokens; styling approach; target viewports, languages, themes}}
Constraints: {{allowed files}}
Build or review the markup and layout: semantic structure, one primitive per container, intrinsic sizing, container queries, robust content, token-only values.
Return: the change or findings with file:line, and screenshots at the smallest and largest width and 200% zoom.
```

## Checks

- [ ] Semantic HTML; reading order equals source order.
- [ ] No horizontal scroll between the smallest and largest target width or at 200% zoom.
- [ ] Stress fixture renders without overflow.
- [ ] Token-only values; flat specificity; z-index from the scale.
- [ ] Themes, reduced motion and layout-shift checks done.

## Out of scope

- Visual hierarchy and component states — `ui-design`.
- Design tokens and the component library — `design-system`.
- Framework-specific styling APIs — the framework skill.
