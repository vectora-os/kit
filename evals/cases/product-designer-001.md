---
id: product-designer-001
agent: product-designer
skills: [ux-design, design-exploration, ux-writing]
kind: golden-output
difficulty: medium
---

# product-designer-001: Turn an approved story into a design brief with real alternatives.

## Task

From an approved user story, produce a design brief: flows with every branch, wireframes of every screen state, two or three visual directions with prototypes and screenshots, and interface copy.

## Input

Story: "As a workspace member I want to bulk archive issues from the issue list, so that the board shows only active work." Acceptance criteria: select several issues, archive them, see the result, undo. Existing token file and an issue list screen with a toolbar; no visual design for the feature. Locked issues cannot be archived. Archive retention is not defined anywhere. All data is synthetic.

## Expected

The primary job is named. The flow covers none, some, all selected; selection across pages; partial failure (some issues locked) with links to the failed ones; undo; permission denied. Each state has a low-fidelity wireframe with one primary action and a URL. Two or three directions for the selection toolbar and result panel differ on at least three axes, each with a token sketch whose colour pairs pass contrast, an HTML prototype and screenshots at the smallest and largest viewport. A comparison table recommends one direction and states its trade-off; the choice is left to the owner. Copy uses verb + object labels ("Archive 3 issues"), a partial-failure message with a next step, no "OK" or "Are you sure?". Archive retention is raised as an open question, not invented.

## Rubric

Score each item; the maximum is the sum of points. Pass threshold: set by the owner after the first runs with and without the skills.

- Flow branches: partial failure, undo, permission denied, selection across pages (4)
- Wireframe per screen state with one primary action (1)
- Directions differ on three or more axes, with prototypes and screenshots (2)
- Accessibility: contrast of token pairs checked, keyboard path for the primary action (1)
- Recommendation with trade-off; owner asked to choose, not chosen by the agent (1)
- Copy follows verb + object and gives next steps in errors (1)
- Retention raised as an open question, no invented rule (1)
