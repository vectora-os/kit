# Checklist: Design review

Owner: `product-designer` · Used in: new-feature workflow, before product acceptance of UI changes

## When to use

An implemented screen or flow is ready for product acceptance and has a design brief ([template](../templates/design-brief.md)). Not for backend-only changes or for WCAG conformance testing, which follows the [accessibility standard](../standards/accessibility.md).

## Checklist

### Flow

- [ ] Every flow in the brief can be completed end to end — evidence: screen recording or numbered screenshots.
- [ ] Empty, error, permission denied, conflict and slow states are implemented as wireframed — evidence: screenshot per state.
- [ ] Each screen state has the URL from the brief; reload restores it — evidence: URLs listed.

### Visual

- [ ] One primary action per section; hierarchy matches the brief — evidence: annotated screenshot.
- [ ] Only design-system values; new values are reported gaps — evidence: `ui-design` findings or "none".
- [ ] State contract complete for interactive elements — evidence: `ui-design` checks.
- [ ] Matches the chosen direction at the smallest and largest target viewport, and in every required theme — evidence: screenshots side by side with the brief.

### Layout

- [ ] No horizontal scroll or clipped content with the stress fixture and at 200% zoom — evidence: screenshots.

### Copy

- [ ] Strings match the copy table; terms match the glossary — evidence: diff of i18n resources against the table.
- [ ] Every error and empty state gives a next step — evidence: screenshots.

### Accessibility

- [ ] Keyboard-only walk-through of each flow passes; focus is visible — evidence: notes or recording.
- [ ] Automated accessibility check is clean — evidence: tool output.

## Evidence

The completed checklist with screenshots is attached to the PR or to the product acceptance record.
