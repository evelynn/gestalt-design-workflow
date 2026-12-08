# Handoff and review

## Direction card

Use the [priority plan](request-fit.md#turn-priorities-into-design-decisions) and [design master](design-master.md) before implementation. Write one short paragraph per viable candidate. Include the concept, first visible content, main structure, primary interaction, visual choices, and the tradeoff at smaller widths. Explain which task priority each major visual choice serves. Compare options using the facts in the brief. For example, a course site with supplied syllabus content could lead with a syllabus preview, a learner outcome, or an interactive sample. Those options change the order and user path. Choose based on what the audience needs to make a decision and what content actually exists.

## Brief for the coding pass

Fill only fields relevant to the job. Use concrete constraints and references to assets or project files. Keep any unresolved assumptions visible.

- **Goal and scope** — Route or component, audience, primary user action, and what current behavior or visual identity the brief calls to preserve.
- **Chosen direction** — Describe the composition and why it fits the brief. Define the visual focal point and name the elements that make this product recognizable on the page.
- **Content hierarchy** — Wide-screen structure, narrow-screen reading order, headings and supporting content, and placement of the primary action.
- **Visual system** — Existing tokens or explicit display and body type, color roles, spacing, alignment, and image treatment. Identify supplied or licensed assets by path. Specify the intended crop or placement, component finish, and how visual rhythm changes across sections. Use honest labels and copy.
- **Components and interactions** — Name the pieces to reuse or build. Specify input, keyboard and focus behavior, and data and states relevant to the feature.
- **Acceptance checks** — Map essential requirements to a design decision and observable result. Include the visible improvement and behavior to preserve. In the handoff, list the required controls and states. In verification, report which ones were actually tested.

Example micro-brief for a course page:

> Show the course title, audience, and enrollment action together, followed by a concrete syllabus preview. On mobile, place the action before the syllabus. Reuse the site's typography and form controls. Open the existing enrollment form and preserve validation. Verify at the project's phone and desktop widths that the title and action read in order, the syllabus does not overflow, and the form can be completed by keyboard.

## Rendered review

| Check | What to observe |
|---|---|
| First view | Can a person identify the product or page and find the primary action? |
| Content | Do headings, copy, imagery, and interactions describe the same product and real scope? |
| Visual finish | Compare the rendered baseline and revision, or compare the build to the chosen direction. Check the focal point, typography, image integration, section rhythm, and product character. Describe the visible changes. See [Visual direction and finish](visual-direction.md). |
| Responsive layout | Confirm wrapping, overflow, reading order, and action placement at relevant narrow and wide widths. |
| Primary flow | Run the actual interaction. Check relevant focus, errors, empty states, and confirmations. |
| Evidence | Report the screen, viewport, state, and outcome. Mark any unavailable preview or interaction check explicitly. |

## Launch review

Use [Benchmark-based design review](benchmark-review.md) for pattern evidence, severity, and an optional comparison score.

| Check | What to verify |
|---|---|
| Action label and outcome | Activate the primary control in a safe test state. Compare its visible label with the next screen or state, and verify what the user has actually completed. Check relevant errors and confirmations. If “Reserve” only selects a date, label the control “Select date” or make the later reservation step explicit. Record the label, actual outcome, route or selector, and whether the flow was exercised. Mark a live outcome unverified when only source inspection or a mock is available. |
| Visual priority | Inspect the primary action and its surrounding elements at narrow and wide viewports. Flag a card, border, badge, or heading treatment when it gives secondary information comparable visual weight or makes the main action harder to find. For example, a location note and a booking form may compete if both receive the same prominent card treatment. Record the viewport, the competing elements, and the smallest adjustment that restores the hierarchy. |

For a review-only request, rank findings by user impact and cite the observed evidence. For an implementation request, fix in-scope defects and repeat affected checks.
