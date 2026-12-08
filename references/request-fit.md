# Fit the design to the request

Use the latest request and the existing product to define the work before drawing a screen. A user asking for a company report, a report redesign, or an audit is asking for different outcomes. Carry the request through option selection, implementation, and verification.

## Establish the job

| Record | What to make explicit |
| --- | --- |
| Deliverable and scope | The page, flow, artifact, or findings requested. Include whether the user wants new work, a visual redesign, a narrow change, or review only. |
| Audience and task | Who uses the result, what they should learn or do first, and what outcome completes the task. Treat discovery of new audiences or jobs as a separate design decision. |
| Requirements | Real content, data and comparison basis, existing controls, states, brand choices, device widths, and any behavior the request relies on. |
| Desired improvement | A visible outcome the requester can verify, such as retaining a recognizable report headline while bringing the explanation and next decision into the first view. |
| Assumptions | A material assumption and its impact. Use project evidence and reversible choices where possible. Ask when materially different answers would change the deliverable or primary workflow and the current context cannot resolve that difference. |

For a substantial task, make the link from requirement to design decision to verification explicit. Three fields are enough. For a narrow request, record the requested change and the adjacent behavior it touches.

## Keep the same job across options

- Compare candidates with the same audience, primary task, scope, relevant data, and UI state. A structural change earns its place through a better result on that same task.
- For a redesign, inspect working controls and the strongest visible elements before drawing. Carry the functions and content the task relies on into the candidate whenever the user requests implementation. In a representative mockup, show where those controls and states belong and label any interaction that is still simulated. A shared screenshot does not confirm functionality outside what it shows.
- Check scope fit before visual preference. Put a candidate back into revision when it drops a required function, solves a different job, hides essential information, or leaves the requested improvement unsupported. Record the specific miss and use it to guide the next design.

## Improve the result

- Use the existing screen as evidence of strengths and weaknesses. Keep its effective choices in a revised design where they help the task. Make the improvement tangible through composition, writing, hierarchy, typography, imagery, or behavior. When a candidate loses a useful strength, revise the weak area and compare again.
- Move toward a stronger in-scope design when the current candidate falls short. For substantial design work, present the improved representative screen for the user's confirmation before a full build, unless the user asked to build directly. When a limitation prevents verifying a change, show the best completed work, state the specific limitation, and identify which checks remain open.
- Report the requested outcome, the visible improvement, and proof such as a matched capture or a tested interaction. Use “unverified” for visual quality or behavior proven only by a design description.

## Example: redesign an executive monthly report

The user wants a more finished executive report. The first read is this month's result and why it changed. The next step is to see what needs a decision. Existing month switching, chart exploration, and export are part of the report's workflow.

| Requirement | Design choice | Observable check |
| --- | --- | --- |
| Identify the result and explain it | Pair the primary number with the actual business driver in one visual group. Keep the value, unit, period, and comparison visible. | At the same viewport and month, the number leads and the explanation is immediately adjacent. |
| Identify the next decision | Place the known follow-up close to the executive summary and link to its detail. Preserve owners and action content supplied by the product. | Can the reader find the priority and reach its details without searching a new page? |
| Preserve reporting workflow | Carry over the period control, chart interaction, and export/print affordances into the implemented candidate. | Change the month, select a chart point, and verify that export uses the selected period. |
| Improve the first view | Use spacing, contrast, and hierarchy to fit context and a useful view of the trend into the same viewport. | Compare the two rendered screens at the same size and verify that the added context remains readable. |

A finance ledger can serve a separate lookup task. Evaluate it as a distinct brief when the user asks for that mode.
