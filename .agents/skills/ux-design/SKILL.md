---
name: ux-design
description: UX design — jobs and scenarios from the PRD, user flows with every branch (empty, error, permission denied, offline), information architecture and navigation, low-fidelity wireframes of every screen state, interaction patterns for data-dense UIs (tables, filters, bulk actions, forms, dashboards), heuristic evaluation and lightweight usability testing with synthetic data. Use before a screen is built, when a flow feels wrong, or to review a feature's usability (UX, user flow, information architecture, IA, wireframe, journey, usability, heuristic review, navigation).
metadata:
  category: product
---

# UX design

## Purpose

Decide what the user does, in which order and on which screen, before anyone decides how it looks. The output is a flow and wireframes that a `ui-design` implementation and a `design-exploration` direction can both build on.

**Use when:** a PRD is approved and the feature has a UI; a flow has dead ends or users get lost; navigation or IA changes; a usability review is needed before release.

**Not for:** visual style and alternatives (`design-exploration`), pixel-level rules, tokens and states of components (`ui-design`), interface text (`ux-writing`), WCAG conformance (`accessibility`), the requirements themselves (`product-requirements`).

## Inputs

- The approved PRD or user story with acceptance criteria (`templates/prd.md`, `templates/user-story.md`).
- Existing screens, navigation and the design system, if the project has them.
- Roles and permissions that change what a user sees.

## Outputs

- A design brief ([template](../../../templates/design-brief.md)) with jobs, flows, IA changes and wireframes.
- A list of open product questions for the owner — never invented business rules.

## Read first

- [Project Brain](../../../project-brain/README.md) — `npm run brain -- query "ux"` for prior flows, patterns and anti-patterns.
- [Accessibility standard](../../../standards/accessibility.md) — keyboard paths and focus order are part of the flow.
- [Heuristics and patterns](references/heuristics-and-patterns.md) — the review checklist and patterns for data-dense screens.

## Steps

1. **Jobs.** From the PRD, write each job as "When <situation>, <role> wants to <goal>, so that <outcome>". Name the primary job of the feature and its success signal.
   Done when every acceptance criterion maps to a job and the primary job is named.
2. **Flows.** Draw each job as a flow (Mermaid `flowchart`): entry points, decisions, system responses and exits. Add the branches the happy path hides: first use with no data, validation error, server error, permission denied, conflict (someone else changed it), slow or offline, undo.
   Done when every branch ends in a screen state or an exit, and no node is a dead end.
3. **Information architecture.** Place the feature in the navigation: where it lives, how the user finds it, what it is called (terms from the glossary, if the project has one), what URL or deep link restores the state. Prefer extending an existing place over a new top-level section.
   Done when the navigation change and the URL of every screen state are written down.
4. **Wireframes.** One low-fidelity wireframe per screen state: grey boxes and real-length synthetic content, no colour or style. Mark the primary action, the reading order and what changes between states. Plain HTML with system fonts, ASCII or Mermaid is enough; the format is whatever the reviewer can open.
   Done when each state from step 2 has a wireframe with one marked primary action.
5. **Patterns.** For tables, filters, bulk actions, forms, search and dashboards apply the [patterns](references/heuristics-and-patterns.md#patterns-for-data-dense-screens); reuse the project's existing pattern before inventing one.
   Done when every pattern choice cites an existing screen or a pattern in the reference.
6. **Review.** Walk each flow against the [heuristics](references/heuristics-and-patterns.md#heuristic-review), with keyboard only and at the smallest target viewport. Where possible, run a five-task hallway test on the wireframes with synthetic data and record where testers hesitate.
   Done when every finding has a severity, a location and a fix or an open question.

## Best practices

- Count steps and decisions per job; fewer steps beat clever screens.
- Design the empty state as an onboarding moment: what it is, why it is empty, the one action that fills it.
- Keep destructive actions reversible (undo) before reaching for confirmation dialogs.
- Defaults matter more than options: choose the safe, common default and say so.

## Common mistakes

- Wireframing only the happy path with perfect, short data.
- A new top-level navigation item for every feature.
- Styling wireframes, so the review argues about colour instead of flow.
- Inventing a business rule to close a branch instead of asking the owner.

## Example

"Bulk archive issues": jobs → one primary job (clean up a sprint); flow adds partial failure (3 of 40 locked) and undo; IA keeps it in the issue list toolbar, selection survives paging via URL; wireframes for none, some, all selected and partial failure; heuristic review finds no way to see which 3 failed → result panel with links added.

## Reusable prompt

```text
Apply the UX design skill (.agents/skills/ux-design/SKILL.md).
Context: {{PRD or story; existing screens and navigation; roles}}
Constraints: {{allowed files; approved documents}}
Write jobs, flows with every branch, the IA change and a low-fidelity wireframe per screen state; review them against the heuristics.
Return: the design brief, findings with severity, and open product questions.
```

## Checks

- [ ] Every acceptance criterion maps to a job and a flow.
- [ ] Empty, error, permission, conflict and slow states have wireframes.
- [ ] Each screen state has a URL or a reason it has none.
- [ ] Keyboard-only walk-through done.
- [ ] No invented business rules; open questions listed.

## Out of scope

- Visual directions and mood — `design-exploration`.
- Tokens, component states and geometry — `ui-design`.
- Labels, messages and empty-state copy — `ux-writing`.
- Requirements and priorities — `product-requirements`.
