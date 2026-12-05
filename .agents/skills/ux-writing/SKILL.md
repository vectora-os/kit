---
name: ux-writing
description: UX writing and interface copy — labels and button verbs, error messages that say what happened and what to do, empty states, confirmations and destructive actions, success and status messages, helper text and placeholders, onboarding hints, consistent terminology from the glossary, voice and tone, writing for localization and screen readers. Use when a screen needs words or its copy is reviewed (UX writing, microcopy, interface text, error message, empty state, button label, tone of voice).
metadata:
  category: product
---

# UX writing

## Purpose

Make the interface say the right thing in the fewest words, in the user's terms, the same way everywhere. Copy is part of the design: a vague error or a misleading button is a usability defect.

**Use when:** a new screen, dialog, error or empty state needs text; copy is inconsistent; a review flags confusing wording.

**Not for:** documentation and tutorials (`documentation`, `tutorial-writing`), release notes (`release-management`), product requirements (`product-requirements`), marketing pages beyond the product UI.

## Inputs

- Flows and wireframes (`ux-design`) with every screen state.
- The project's glossary and voice guidelines, if it has them.
- Locales the product supports.

## Outputs

- A copy table per screen: key, context, text, notes for translators; or review findings with the rule broken.
- New terms proposed for the glossary before they appear in the UI.

## Read first

- [Project Brain](../../../project-brain/README.md) — `npm run brain -- query "copy"` for terminology and tone decisions.
- [Glossary](../../../docs/glossary.md) — or the project's own glossary, if it has one; terms are never invented in the UI.
- [Accessibility standard](../../../standards/accessibility.md) — accessible names, error identification and status messages.
- [Copy patterns](references/copy-patterns.md) — formulas for each message type.

## Steps

1. **Inventory.** List every string the screen states need: headings, labels, buttons, helper text, placeholders, errors, empty states, confirmations, success, loading, tooltips, accessible names for icon-only controls.
   Done when every element in every wireframe state has a string or is marked as needing none.
2. **Terms.** Use one term per concept, matching the glossary. A new concept gets a glossary entry first (question for the owner if the meaning is unclear).
   Done when no concept has two names and no name has two concepts on the screen.
3. **Actions.** Buttons and links say what happens: a verb plus an object ("Archive 3 issues"), consistent with the result message ("3 issues archived"). The destructive action names the consequence; "OK" and "Yes" are not labels.
   Done when every action label predicts its outcome.
4. **Messages.** Write errors, empty states, confirmations and success messages with the [patterns](references/copy-patterns.md): what happened, why if useful, what to do next. Never blame the user; never expose internal codes alone; no secrets or personal data in messages.
   Done when every error and empty state has a next step.
5. **Fit and localize.** Front-load the key word; sentence case; no text in images; leave room for longer translations; no concatenated sentence fragments; plurals and dates through the project's i18n library. Placeholders are examples, never the label.
   Done when strings live in the i18n resources with translator notes, and no string is assembled from fragments.
6. **Review.** Read the flow aloud and with a screen reader: accessible names match visible labels, status messages are announced, errors are linked to their fields.
   Done when the copy table is reviewed against the patterns and accessibility checks.

## Best practices

- Shorter is better until it becomes ambiguous; then add the object.
- Same action, same word everywhere: "Delete" in the menu, the dialog and the toast.
- Tone adapts to the moment: neutral for routine, calm and specific for errors, brief for success.
- Write the empty state as the first step of the job, not as an apology.

## Common mistakes

- "Something went wrong" with no next step.
- "Submit", "OK", "Click here".
- A placeholder used as the only label.
- Technical terms from the database or API leaking into the UI.
- Sentences built by concatenation, which break in translation.

## Example

Archive dialog: "Are you sure?" / "OK" → "Archive 3 issues?" / "Archived issues leave the board and can be restored from Archive for the period your workspace keeps them." / "Archive 3 issues" · "Cancel"; toast "3 issues archived · Undo"; partial failure "2 issues archived. 1 is locked by another edit — open it to resolve."

## Reusable prompt

```text
Apply the UX writing skill (.agents/skills/ux-writing/SKILL.md).
Context: {{flows and wireframes; glossary; locales; voice guidelines if any}}
Constraints: {{allowed files; i18n resource paths}}
Write or review all interface copy for the screen states: terms, action labels, errors, empty states, confirmations and status messages.
Return: the copy table with translator notes, findings per rule, and new terms for the glossary.
```

## Checks

- [ ] Every screen state has its strings, including accessible names.
- [ ] One term per concept, from the glossary.
- [ ] Every action label predicts its outcome; no "OK", "Submit", "Click here".
- [ ] Every error and empty state has a next step; no secrets or personal data.
- [ ] Strings in i18n resources, no concatenation.

## Out of scope

- Product documentation and tutorials — `documentation`, `tutorial-writing`.
- Flows and screen states — `ux-design`.
- Visual treatment of messages — `ui-design`.
