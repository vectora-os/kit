# Workflow: New feature

## Purpose

Take a product idea to a released, documented feature with evidence at every step.

## Trigger

An approved idea or request from the product owner; or a roadmap item entering "now".

Keywords: add, build, implement, create, feature, capability, support, enable, new, integrate, login, page, endpoint, story, epic.

## Actors

- `product-manager` — brief, PRD, stories, acceptance
- `software-architect` — technical design, ADR; contracts before parallel work
- `product-designer` — UX flows, wireframes, visual direction, copy and design review (features with a UI)
- `security-architect` — threat model and security requirements
- `privacy-specialist` — personal data map (if any)
- `delivery-manager` — task cards and dependency graph
- `software-engineer` — implementation (or backend/frontend specialists)
- `qa-engineer` — test plan and tests
- `code-reviewer` — independent review
- `security-reviewer` — security review
- `technical-writer` — documentation
- `release-manager` — release
- Human owners — approve PRD, choose the visual direction, accept ADR, merge and release

## Inputs

- Idea or request; product vision; Project Brain context.

## Sequence

```mermaid
flowchart LR
  S1["1. Brief and PRD with criteria"]
  subgraph P2[parallel]
    S2["2. Technical design"]
    S3["3. UX and visual direction"]
    S4["4. Threat model update"]
    S5["5. Personal data map"]
  end
  S6["6. Architecture Council if major"]
  S7["7. Agree contracts"]
  S8["8. Task cards and graph"]
  subgraph P9[parallel]
    S9["9. Implement with tests"]
    S10["10. Test plan and automated tests"]
  end
  S11["11. Independent reviews"]
  S12["12. Product acceptance"]
  subgraph P13[parallel]
    S13["13. Documentation"]
    S14["14. Lessons to Project Brain"]
  end
  S15["15. Ship via release workflow"]
  S1 --> S2
  S1 --> S3
  S1 --> S4
  S1 --> S5
  S2 --> S6
  S3 --> S6
  S4 --> S6
  S5 --> S6
  S6 --> S7
  S7 --> S8
  S8 --> S9
  S8 --> S10
  S9 --> S11
  S10 --> S11
  S11 --> S12
  S12 --> S13
  S12 --> S14
  S13 --> S15
  S14 --> S15
```

| # | Actor | Action | Output | Gate |
| --- | --- | --- | --- | --- |
| 1 | `product-manager` | Brief and PRD with criteria | `templates/prd.md`, epic, stories | Human approves PRD |
| 2 (A) | `software-architect` | Technical design | design note / RFC | — |
| 3 (A) | `product-designer` | UX and visual direction (features with a UI) | `templates/design-brief.md`: flows, wireframes, directions, copy | Human chooses the direction |
| 4 (A) | `security-architect` | Threat model update | `templates/threat-model.md` | — |
| 5 (A) | `privacy-specialist` | Personal data map | privacy requirements | — |
| 6 | `council-facilitator` | Architecture Council if major | council record | Human accepts ADR |
| 7 | `software-architect` | Agree contracts | committed API/event contracts | Contracts merged |
| 8 | `delivery-manager` | Task cards and graph | `templates/task-card.md` | Definition of Ready |
| 9 (B) | `software-engineer` | Implement with tests | PRs + handoff reports | pre-merge gates: `npm run check` (policies/quality-gates.md) |
| 10 (B) | `qa-engineer` | Test plan and automated tests | tests, test report | — |
| 11 | `code-reviewer` + `security-reviewer` + `product-designer` | Independent reviews; design review for UI changes | review reports, `checklists/design-review.md` | Verdict Ready / PASS |
| 12 | `product-manager` | Product acceptance | acceptance with evidence | Human merge decision — merging to `main` is never done by an agent |
| 13 (C) | `technical-writer` | Documentation | docs PR | — |
| 14 (C) | `context-engineer` | Lessons to Project Brain | brain entries | — |
| 15 | `release-manager` | Ship via release workflow | release record | Release Council + human |

Steps with the same letter in parentheses run in parallel, in separate sessions and worktrees with disjoint allowed files.

## Parallel execution

Technical design, UX and visual direction, threat model and privacy run in parallel after the PRD (group A); a feature without a UI skips step 3. Implementation and test automation run in parallel only after contracts are merged (group B); frontend and backend become separate cards with disjoint allowed files. Documentation and knowledge capture run in parallel after acceptance (group C).

## Checkpoints

- PRD approved by the product owner.
- Visual direction chosen by the product owner (features with a UI).
- ADR accepted (if any) — through the Architecture Council for major decisions.
- Contracts merged before group B starts.
- Every acceptance criterion has evidence before product acceptance.

## Quality gates

- pre-merge gates: `npm run check` (policies/quality-gates.md)
- independent review in fresh sessions: `code-reviewer`; `security-reviewer` when access, secrets, trust boundaries or invariants change
- Acceptance criteria coverage (`criteria-coverage`) — every criterion maps to a test or described check.
- Design review (`checklists/design-review.md`) for UI changes — every screen state matches the design brief.
- Release gates: `npm run gates -- --stage pre-release`.

## Escalation

- Scope or criteria unclear → `product-manager`; conflicting goals → product owner.
- Design needs a new major decision → Architecture Council.
- Flow branch needs a business rule the PRD lacks → `product-designer` asks `product-manager` → product owner.
- Blocked task beyond 3 attempts → `delivery-manager` → owner.

## Outputs and artifacts

- PRD, design brief (features with a UI), ADR (if any), threat model update, task cards, PRs with handoff reports, review reports, test report, documentation, release record, Project Brain entries.
