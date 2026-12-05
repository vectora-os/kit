---
name: design-exploration
description: Design exploration and ideation on the fly — turning a brief into two or three distinct visual directions (layout concept, type pairing, colour roles, density, shape, motion, imagery), building each as a quick clickable HTML prototype on synthetic data, screenshotting them at target viewports, comparing against weighted criteria and handing the choice to a human, then folding the chosen direction back into tokens. Use when there is no design yet, the current one feels generic, or a screen, landing page or redesign needs options (design ideas, visual direction, moodboard, concept, prototype, mockup, redesign, look and feel, style exploration).
metadata:
  category: product
---

# Design exploration

## Purpose

Generate real alternatives fast and choose between them with evidence, instead of shipping the first idea or the most generic one. Exploration is cheap and disposable; the chosen direction becomes tokens and components through `design-system` and `ui-design`.

**Use when:** a new product, screen, landing page or redesign has no visual design; the owner asks for "ideas" or "options"; the UI looks like every default template.

**Not for:** flows and wireframes (`ux-design` — do it first, or at least alongside), production implementation (`ui-design`, the framework skill), token pipelines (`design-system`).

## Inputs

- The design brief ([template](../../../templates/design-brief.md)): audience, primary job, tone words, constraints, wireframes if they exist.
- The existing design system and brand assets, if the project has them; otherwise "none" is a valid input.
- Target viewports and themes.

## Outputs

- Two or three directions, each with a one-paragraph rationale, a token sketch and a prototype.
- Screenshots of each direction at the smallest and largest target viewport.
- A comparison table and a recommendation; the choice is the owner's.

## Read first

- [Project Brain](../../../project-brain/README.md) — `npm run brain -- query "design direction"` for earlier directions and why they were rejected.
- [Accessibility standard](../../../standards/accessibility.md) — every direction passes contrast and focus rules; a striking direction that fails is not a direction.
- [Direction axes and prompts](references/direction-axes.md) — the axes to vary and starting points per tone.
- The project's design system, if it has one.

## Steps

1. **Frame.** Restate the brief in three lines: who, the one job the screen must make obvious, three tone words and their opposites ("calm, not sleepy"). List hard constraints: existing design system, brand colours, component library, theme support.
   Done when the frame fits in three lines and constraints are explicit.
2. **Diverge.** Pick two or three directions that differ on at least three [axes](references/direction-axes.md) (layout concept, type, colour, density, shape, motion, imagery). Give each a name and a one-sentence idea. At least one direction stays inside the existing design system; at least one deliberately does not, if the owner allowed it.
   Done when no two directions could be mistaken for each other in a thumbnail.
3. **Token sketch.** For each direction write the minimum tokens as CSS custom properties: type families and three to five type sizes, colour roles (surface, text, muted, accent, status), spacing base, radius, elevation, motion duration. Check text and non-text contrast for every pair now.
   Done when every direction's colour pairs pass the accessibility standard.
4. **Prototype.** Build the same key screen (and its empty or error state) in each direction as a self-contained HTML file in a scratch folder outside product code (for example `design/explorations/<feature>/`), with synthetic content of realistic length. Use the project's component library where the direction allows; no new dependencies.
   Done when each prototype opens in a browser and the primary action works with keyboard.
5. **Capture.** Screenshot each direction at the smallest and largest target viewport, in light and dark themes if both are required.
   Done when screenshots sit next to the prototypes and are named `<direction>-<viewport>-<theme>.png`.
6. **Compare.** Score directions against weighted criteria agreed in the frame: clarity of the primary job, fit with tone words, consistency with the design system, implementation cost, accessibility margin. Use the `decision-analysis` matrix when the choice is contested. Recommend one, say what it gives up.
   Done when the table, the recommendation and its trade-off are written and the owner is asked to choose.
7. **Converge.** After the owner chooses: record the decision and the rejected directions in Project Brain, hand the chosen token sketch to `design-system` and the screens to `ui-design`. Delete or archive the scratch prototypes per the project's rules.
   Done when the decision is recorded and the next owner has the tokens and screenshots.

## Best practices

- Vary structure, not just colour: a different layout concept changes more than a different accent.
- Use real-length synthetic content; lorem ipsum hides every density problem.
- Time-box: a direction is an hour, not a day. Polish goes into the chosen one only.
- Steal from the domain, not from templates: the tools, documents and objects the audience already knows.

## Common mistakes

- Three variations of the same idea with different accent colours.
- Picking the direction yourself; the agent recommends, the owner chooses.
- Prototypes that only show the happy path at desktop width.
- Leaving exploration code inside product source folders.

## Example

Workspace home page, no designer: frame "developers and agents; see what changed since yesterday; calm, dense, trustworthy". Directions: "Ledger" (monospace accents, table-first, tight density), "Briefing" (editorial serif headings, single column timeline), "Console" (dark-first, split panes). Prototypes and screenshots at 360 and 1440 px; "Ledger" recommended for density and fit with the existing library, giving up the warmth of "Briefing"; owner picks "Ledger" with Briefing's headings.

## Reusable prompt

```text
Apply the design exploration skill (.agents/skills/design-exploration/SKILL.md).
Context: {{design brief; design system or "none"; target viewports and themes}}
Constraints: {{scratch folder for prototypes; allowed files; no new dependencies}}
Produce two or three distinct directions with token sketches, HTML prototypes of the key screen and its empty state, and screenshots.
Return: a comparison table, a recommendation with its trade-off, and the question for the owner.
```

## Checks

- [ ] Directions differ on at least three axes.
- [ ] Every colour pair passes the accessibility standard.
- [ ] Each prototype works with keyboard and shows a non-happy state.
- [ ] Screenshots at the smallest and largest viewport.
- [ ] The owner, not the agent, chose the direction; the decision is in Project Brain.

## Out of scope

- Flows, IA and wireframes — `ux-design`.
- Token tiers, theming pipeline, component library — `design-system`.
- Production implementation and component rules — `ui-design`.
