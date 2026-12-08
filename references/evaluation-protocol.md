# Evaluate design results

Use this reference for substantial designs, redesigns, and explicit quality evaluations. Scale the review to the brief. Review findings independently of the agent's implementation notes where practical. Use [Visual direction and finish](visual-direction.md) for design decisions and [Benchmark-based design review](benchmark-review.md) for concrete launch issues.

## Review three outcomes

| Outcome | Look for | Evidence |
| --- | --- | --- |
| Visual finish | A clear focal point, considered typography and image placement, rhythm through the requested surface, and visual character that fits the product. | Compare the baseline and revision, or the concept and build, at matched viewport, content, and state. Record the most consequential visible improvement and any useful detail lost. |
| User friction | A person can identify the next action, predict what it does, see its result, and recover from a relevant error. Visual presentation supports that task. | Observe an attempt at the primary task with a pointer and keyboard as relevant. Record the first hesitation, misleading label, obscured control, or missing feedback and the effect on completion. Describe inferred friction as a review judgment. |
| Product specificity | Composition, flow, type, imagery, density, and color express this product and task. Shared patterns serve a useful purpose. | Compare meaningful alternatives for the same brief. When relevant samples are available, compare the same design decisions across unrelated briefs to see whether they repeat despite different requirements. |

## Perform a comparable review

1. State the user's task, the visual promise, and one improvement that should be visible in the rendered result. Use real content and assets or clearly marked sample data.
2. Inspect a comparable starting point and candidate at the intended mobile and desktop widths. Compare the full requested surface or relevant workflow states, including the second section or next step. Match viewport, input data, and UI state across versions. If rendering is unavailable, report the source-based evidence and mark visual conclusions unverified.
3. Compare the options in visual terms before running the pattern checklist. Use the current screen as the comparison baseline. Check the requested outcome, workflow, and fidelity before ranking. Keep a candidate in revision until it resolves any material mismatch or regression. If an alternative serves a different audience task, describe it as a separate direction and support any preference claim with a comparison for that task. Ask which screen makes the product recognizable and supports the task, and identify one reason from the screen. Keep the stronger visual or functional feature from the baseline. Recurring decorative patterns can help locate a problem. Apply changes that improve a recorded outcome.
4. When implementation is requested, address a material weakness revealed by the review and recheck modified states. Record result, tradeoff, and evidence. Place any task blocker, deceptive step, or accessibility barrier ahead of visual preferences.
5. When a finished comparison or 4.5/5 evaluation is requested and an independent reviewer is available within scope, provide comparable screenshots or previews without version or author hints. Give the same task and use the same prompts for both versions. Ask what they would do first, what they expect after that action, and which version they would choose for this product and why. Report who reviewed, what they saw, what they actually tried, and any disagreement. Treat self-review and simulated reviewers as separate evidence from target users.

## Test for a repeated template

Describe the first screen's structure, the content leading the experience, the image or graphic's role, the relative density, the main action's placement, and the role of color. Compare these choices across directions. A palette, font, or background swap does not make the same layout structurally different.

For a single unfamiliar product, briefly consider the same composition with another subject. If the structure would fit equally well without changing what the viewer does first, find a real asset, content relationship, or workflow action that can lead the design. For multiple distinct briefs, compare these choices across the rendered samples. When the same bundle of choices recurs despite different user tasks, change the part that conflicts with the actual brief. Preserve familiar forms, tables, navigation, and cards where the repeated structure supports users or an established design system. If no second comparable project is available, record cross-project diversity as unverified.

## Score only when requested

Give three scores, one per outcome, with evidence and confidence. This scale rates the evaluated design or workflow sample under stated conditions. Use the [launch rubric](benchmark-review.md#score-the-screen-when-comparison-is-requested) separately for detailed technical criteria.

| Score | Required evidence |
| --- | --- |
| 0 | The evaluated outcome is missing or fails outright. A blocked primary task with no recovery qualifies for this score on user friction. |
| 1 | A severe observed issue undermines the outcome. Completing the task requires a substantial workaround or help. |
| 2 | A material weakness remains, and the user can still complete the task. |
| 3 | Partial evidence of the relevant kind shows progress, with a material question still open. Source inspection alone supports a preparedness assessment. |
| 4 | Relevant matched evidence shows a concrete improvement and no material regression in the stated scope. A desktop-only visual comparison supports a desktop-only finish score. User friction calls for observing the relevant action, outcome, and recovery path when applicable. |
| 4.5 | The 4-point evidence is present and an independent reviewer corroborates that outcome with the same task and conditions. A color preference alone is style feedback. For cross-project diversity, compare at least three unrelated rendered briefs with materially different design choices where their jobs differ. |
| 5 | Repeat the 4.5-level result with relevant target users or stakeholders across comparable representative cases. Report the number of reviewers and paired tasks. |

Record unverified dimensions explicitly. If only instructions and simulation are available, report preparedness and simulated behavior. Reserve measured outcome scores for evidence of the relevant kind. Keep a blocker visible even when other criteria score highly.

## Representative test briefs

- **Brand-led landing page:** A neighborhood cinema has a real marquee photo, clickable showtimes, and an established palette. Check whether the result communicates the venue, keeps booking available, and gives the photo a meaningful role.
- **Data-heavy operations:** A warehouse dashboard shows order queues, time-sensitive exceptions, and shift status. Check visible data density, exception scanning, text and keyboard access, and whether the design supports work at a glance.
- **Transaction or information flow:** A checkout has numbered stages, selectable tiers, a pending state, and a review step. Check real labels and outcomes, selection and error recovery, and the purpose of each visual convention.

Use these as different tasks for evaluating the workflow. Respect the user's actual project and acceptance criteria when applying it.
