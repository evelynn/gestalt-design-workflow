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

## Confirm the problem before choosing a design

Use the existing screen, real content, or user evidence to establish what fails and what works. Test a plausible alternative explanation when it would change the design. Agree on the intended gain and a concrete regression condition before implementation. Use [Pre-build design review and design master](design-master.md) to record the decision.

## Turn priorities into design decisions

Work from real content and actions. Decide what a person must see or do first, the evidence they need next, and what they can open on demand. Include essential controls and the intended order at relevant widths. Call out a genuine tradeoff, such as bringing trend data higher while preserving comfortable reading space for the summary.

For each high-priority item, write a short chain of **user need → information or action → design treatment → check**. Design treatment means a concrete choice about placement, type, contrast, spacing, grouping, or interaction. Choose the most expressive treatment that serves the task and fits the product. Before drawing or coding, be able to explain what leads, what supports it, and why that hierarchy serves the user's purpose.

## Keep the same job across options

- Compare candidates with the same audience, primary task, scope, relevant data, and UI state. A structural change earns its place through a better result on that same task.
- For a redesign, inspect working controls and the strongest visible elements before drawing. Carry the functions and content the task relies on into the candidate whenever the user requests implementation. In a representative mockup, show where those controls and states belong and label any interaction that is still simulated. A shared screenshot does not confirm functionality outside what it shows.
- Check scope fit before visual preference. Put a candidate back into revision when it drops a required function, solves a different job, hides essential information, or leaves the requested improvement unsupported. Record the specific miss and use it to guide the next design.

## Improve the result

- Use the existing screen as evidence of strengths and weaknesses. Keep its effective choices in a revised design where they help the task. Make the improvement tangible through composition, writing, hierarchy, typography, imagery, or behavior. When a candidate loses a useful strength, revise the weak area and compare again.
- Move toward a stronger in-scope design when the current candidate falls short. For substantial design work, establish the chosen design and design master before a full build. Use a representative study when visual evidence is needed or requested. Confirm the direction unless the user asked to build directly. When a limitation prevents verifying a change, show the best completed work, state the specific limitation, and identify which checks remain open.
- Report the requested outcome, the visible improvement, and proof such as a matched capture or a tested interaction. Use “unverified” for visual quality or behavior proven only by a design description.

## Example: redesign an executive monthly report

The user wants a more finished executive report. The first read is this month's result and why it changed. The next step is to see what needs a decision. Existing month switching, chart exploration, and export are part of the report's workflow.

| Priority and user need | Content or action | Design treatment | Observable check |
| --- | --- | --- | --- |
| First read: understand performance | Month, revenue, goal attainment, and business driver | Make revenue easy to locate through placement and proportion. Give the business driver sufficient type size, line spacing, and reading width in the same summary. | At the same viewport and period, participants can identify the primary figure and state why it changed. |
| First action: see what needs a decision | Priority follow-up, owning team, and detail | Give the follow-up a distinct position within the summary and link to the full detail below. | Find the task and owner in the first view, then reach details from its link. |
| Supporting evidence: check the trend | Six-month trend and business breakdown | Give these charts the next reading position. Use spacing and contrast that keep values legible as the charts move higher. | Compare the first view at the same size, then select a chart bar and verify its value. |
| Report controls: change or share the period | Month selection, CSV, and print | Group the controls with the report period. Keep selected data and output in sync. | Change the month and verify that the screen and export use the selected period. |

A finance ledger can serve a separate lookup task. Evaluate it as a distinct brief when the user asks for that mode.
