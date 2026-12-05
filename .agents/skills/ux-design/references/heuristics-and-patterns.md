# UX design — heuristics and patterns

Reference for the [`ux-design`](../SKILL.md) skill. The accessibility standard and the project's design system take precedence over anything here.

## Heuristic review

Walk every flow once per heuristic. A finding names the heuristic, the screen state, the severity and a fix.

| Heuristic | Question to ask on each screen |
| --- | --- |
| Visibility of status | Does the user know what is happening now and what just happened (saving, saved, failed)? |
| Match with the user's words | Are labels the user's terms, not the database's? |
| Control and freedom | Can the user undo, cancel or go back without losing work? |
| Consistency | Does the same thing look and behave the same as elsewhere in the product? |
| Error prevention | Does the design make the wrong action hard (constraints, defaults, disabled with a reason)? |
| Recognition over recall | Is the needed information visible, not remembered from a previous screen? |
| Efficiency | Do frequent users have shortcuts, bulk actions, saved filters, keyboard paths? |
| Minimal design | Does every element serve the primary job of this screen? |
| Error recovery | Does each error say what happened and what to do, next to where it happened? |
| Help | Is help available in context, at the moment it is needed? |

Severity: **blocker** (the job cannot be completed), **major** (completed with errors or a workaround), **minor** (slower or confusing), **polish**.

## Patterns for data-dense screens

### Tables and lists

- The first column identifies the row; the primary action on a row is the row itself or a single visible button, other actions go to a menu.
- Sorting, filters, paging and selection live in the URL, so a link restores the view.
- Long values truncate with the full value available on focus and hover, never hover only.
- Choose paging, "load more" or virtual scroll by task: paging for finding a known item, infinite lists only for browsing.

### Filters and search

- Active filters are visible as removable chips with a "clear all".
- Zero results say which filter excluded everything and offer to remove it.
- Search keeps the query in the field and in the URL.

### Bulk actions

- Selection count is always visible; "select all" says whether it means the page or every match.
- Partial failure lists what failed and why, with links; successes are not rolled back silently.
- Destructive bulk actions offer undo or a summary before commit.

### Forms

- One column; labels above fields; required or optional marked consistently (mark the minority).
- Validate on blur and on submit, not on every keystroke; the first invalid field receives focus on submit.
- Long forms are split by meaning, not by count; progress is saved.

### Dashboards

- Start from the decision the dashboard supports; every widget answers a question that feeds it.
- Numbers carry their period and comparison; empty and stale data are shown as such, not as zero.
- Chart choice and colour follow the project's data-visualization rules, if the project has them.

## Lightweight usability test

- Five participants, five tasks taken from the jobs; synthetic data only, never real customer records.
- Record per task: completed or not, time, where they hesitated, what they said they expected.
- A problem seen with two or more participants is a finding; one is a note.
