# UX writing — copy patterns

Reference for the [`ux-writing`](../SKILL.md) skill.

| Message | Formula | Example |
| --- | --- | --- |
| Button | Verb + object; matches the result message | "Invite teammate" → "Invitation sent" |
| Field label | Noun phrase; required or optional marked consistently | "Workspace name" |
| Helper text | Constraint or example, before the user errs | "Lowercase letters, numbers and hyphens" |
| Validation error | What is wrong + how to fix, next to the field | "Use only lowercase letters, numbers and hyphens" |
| System error | What happened + what to do + whether work is safe | "Couldn't save. Your changes are kept — try again." |
| Permission denied | What is blocked + who can grant it | "Only workspace admins can change billing. Ask an admin." |
| Empty state (first use) | What this place is + the one action that fills it | "No documents yet. Import a folder or create the first document." |
| Empty state (no results) | Why it is empty + how to widen | "No issues match 'Status: Done' and 'Me'. Clear filters" |
| Destructive confirmation | Question names the object and count; body names the consequence; buttons repeat the verb | "Delete 'Q3 plan'?" · "Delete document" · "Cancel" |
| Success | Past tense of the action + undo when possible | "3 issues archived · Undo" |
| Loading | What is loading, only if longer than a moment | "Indexing 1,240 documents…" |
| Partial result | What succeeded + what did not + how to finish | "38 imported. 2 skipped — unsupported format. View skipped files" |

## Rules

- Sentence case everywhere except proper names.
- Numbers as digits; counts with the noun ("3 issues", not "3 items" when the object is known).
- No exclamation marks in errors; no humour in errors or destructive actions.
- Never include tokens, internal IDs alone, stack traces or personal data in messages; a correlation ID may be offered for support.
- Accessible name of an icon-only button is the same verb + object as a visible label would be.
- Status and error messages are announced to assistive technology (live region or the framework's equivalent).
