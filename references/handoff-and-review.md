# Handoff and review

## Direction card

Use the [priority plan](request-fit.md#turn-priorities-into-design-decisions) and [design master](design-master.md) before implementation. Write one short paragraph per viable candidate. Include the concept, first visible content, main structure, primary interaction, visual choices, and the tradeoff at smaller widths. Explain which task priority each major visual choice serves. Compare options using the facts in the brief. For example, a course site with supplied syllabus content could lead with a syllabus preview, a learner outcome, or an interactive sample. Those options change the order and user path. Choose based on what the audience needs to make a decision and what content actually exists.

## Mockup review

Use a design study before implementation when a material choice needs visual evidence or the user asks for one. Study the smallest representative region or screen that can answer the question. Use existing captures as the baseline and hold the audience, task, data, target width, and state constant. Compare reading at full size even when an overview is shown side by side.

- Use the real content, numbers, and labels of that screen. Placeholder text hides density and wrapping problems.
- Render at matching widths and states with comparable visual fidelity. Describe the first focal point, the strongest detail carried over, and one visible change that solves the brief. Identify differences caused by a different use case separately.
- Critique each rendered mockup before presenting it. Check the focal point, hierarchy, empty or crowded areas, wrapping, and whether the color, type, and layout fall into a recipe listed in [benchmark-review.md](benchmark-review.md), such as content boxed in cards or a cream surface with serif numerals and a terracotta accent. Revise and re-render until no material issue remains. Do not hand the user a known defect to find.
- Compare the alternatives against the existing screen for hierarchy, contrast, rhythm, legibility, content retained, and finish. A compact table can serve an operations view while weakening the narrative of an executive report. Match the comparison to the user's intended task. Use the baseline to identify what a stronger candidate should retain and improve. Revise alternatives that fail that check.
- Recommend the strongest in-scope refinement and explain the visible gains. When the baseline still serves the request better, identify the candidate's regression and revise it before presenting a recommendation. Use [Fit the design to the request](request-fit.md) to check that the same people can complete the same task across candidates. For substantial builds, record the user's choice and reasons before proceeding.
- If the user says a mockup looks generic or AI-made, ask which part reads that way when it is unclear, and revise the mockup rather than adding rules to the full build.
- Record the selected study and final visual rules in the design master before implementation. Use one shared stylesheet or token set to apply them consistently.

## Brief for the coding pass

Fill only fields relevant to the job. Use concrete constraints and references to assets or project files. Keep any unresolved assumptions visible.

- **Goal and scope** — Route or component, audience, primary user action, and what current behavior or visual identity the brief calls to preserve.
- **Chosen direction** — Describe the composition and why it fits the brief. Define the visual focal point and name the elements that make this product recognizable on the page.
- **Content hierarchy** — Wide-screen structure, narrow-screen reading order, headings and supporting content, and placement of the primary action.
- **Visual system** — Existing tokens or explicit display and body type, color roles, spacing, alignment, and image treatment. Identify supplied or licensed assets by path. Specify the intended crop or placement, component finish, and how visual rhythm changes across sections. Use honest labels and copy.
- **Components and interactions** — Name the pieces to reuse or build. Specify input, keyboard and focus behavior, and data and states relevant to the feature.
- **Acceptance checks** — Map essential requirements to a design decision and observable result. Include the visible improvement and behavior to preserve. In mockups, distinguish represented controls and states from tested behavior.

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
