# 0019. A product-designer agent owns UX, visual direction and interface copy

Status: proposed
Date: 2026-12-05
Deciders: repository owner (requested the change on 2026-12-05); council: Engineering Council for the routing change in `policies/team-routing.json`
Refines: [0009](0009-minimal-agent-roster.md)

## Context

[ADR 0009](0009-minimal-agent-roster.md) adds an agent only for a distinct zone of responsibility, with evidence. An audit of design coverage found such a zone with no owner:

- `frontend-engineer` lists "brand identity, visual direction and approval of design-system changes" as out of scope and hands them to a "UX/UI owner" that no agent or document defines; its escalation for missing states goes to "the design owner via `product-manager`".
- The `new-feature` workflow has a technical design step but no step that produces flows, wireframes, screen states or interface copy before implementation.
- Skills cover applying a design in code (`ui-design`, `design-system`, `accessibility`, `visual-regression-testing`), but none covers user flows and information architecture, generating and comparing visual directions, interface copy, or framework-neutral layout.

The zone has its own outputs (design brief, exploration prototypes, design review) and its own KPIs, and its author must differ from the frontend implementer for the design review to be independent of the code author.

## Options

1. **Extend `frontend-engineer` with design skills.** No new agent, but one agent would author the design and the code and review its own match; its context grows with skills it rarely needs.
2. **Extend `product-manager`.** Keeps the roster, but mixes "what and why" with "how it works and looks", and the core agent's context grows for every project, including those without a UI.
3. **A new extended agent `product-designer` with new skills `ux-design`, `design-exploration`, `ux-writing`; `css-layout` goes to `frontend-engineer`.** One more agent, loaded only in profiles with a UI.

## Decision

Option 3, proposed for the owner's acceptance.

- `product-designer`: department `product-delivery`, tier `extended`, fallback `product-manager`; active in `web-product`, `startup` and `full`.
- New skills: `ux-design`, `design-exploration`, `ux-writing` (product), `css-layout` (languages and frameworks).
- `new-feature` gains step 3 "UX and visual direction" in parallel group A and a design review in the independent reviews step; the human product owner chooses the visual direction.
- New artifacts: [design brief template](../../../templates/design-brief.md), [design review checklist](../../../checklists/design-review.md).
- `policies/team-routing.json` gains a `design` concern and Russian stems for design words; the bare word "design" is deliberately not a term, so "technical design" and "API design" do not pull the designer in.

## Consequences

- Roster: 38 agents, `core` unchanged at 20.
- In `core` the designer's steps fall back to `product-manager`, so the workflow still runs without the agent.
- The routing change needs Engineering Council review per [ADR 0009](0009-minimal-agent-roster.md); routing regressions are covered in `scripts/tests/runtime.test.mjs`.
- Evidence for keeping the agent: eval case `product-designer-001` with and without the skills, and design review findings on real features. If the evals show no gain, the agent is removed and its skills move to `frontend-engineer`.
