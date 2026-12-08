# Benchmark-based design review

Use this reference while comparing design directions and when reviewing a build for launch. Treat a repeated visual device as a cue to inspect its purpose. Report a defect when the screen shows a concrete loss of clarity, usability, accessibility, or trust.

## How to read the benchmark

Contra Labs reports expert head-to-head preference (Elo), execution checks (Design Critique Rubric), and an AI-likeness estimate (Slop Detector). Read each on its own scale. The published research snapshot shows Gestalt at 1,928 Elo and an 89% expert win rate. Designer references scored 73.6 on execution checks and won 74% of their pairwise votes (425 of 574). The human-reference AI-likeness score was 0.9, while the model range was 1.2–66. DeepSeek V4 Pro had one of the lowest AI-likeness scores and the lowest preference ranking in that snapshot, with unfinished pages noted by the authors. Use these results to test design craft, execution, and task completion independently. The figures below use the [published research article](https://contralabs.com/research/frontier-design-benchmark) as accessed on 2026-12-09. The [live rubric](https://contralabs.com/frontierdesign/rubric) may show a later evaluation round.

## Patterns to avoid by default

Ask what meaning or affordance the device adds. Keep it when the answer is visible in the design.

| Pattern | What the source measured | When to change it |
| --- | --- | --- |
| Heading repeated by a small label | In the detector's training set, 93% of AI pages used this on at least half their sections, compared with 11% of human pages. | Remove labels that repeat the heading. Keep a category or status when it conveys a separate fact. |
| Decorative section numbers | The training set showed 17% of AI pages and 0% of human pages using them. | Remove indices from unrelated marketing sections. Keep numbering for real steps, rankings, or references. |
| Habitual italic emphasis in hero text | In the article's benchmark results, Kimi K3.1 Pro used it on 51% of pages and GPT-6 Astra (ultra) on 43%. None of the human references in that report used it. | Remove emphasis that does not change how the sentence should be read. Keep italics with a clear editorial, semantic, or brand purpose. |
| Most content put in cards | The reported rates were 97% for Gemini 4 Argon, 94% for Gemini 4 Carbon, and 86% for Muse Spark 1.3. The article gives model figures for this example. | Use spacing or headings to group static content. Keep boundaries for selectable objects, comparisons, or meaningful units that need separation. |

The article also reports model-specific habits, including repeated link arrows, slogan-only headings, faux technical readouts, and tilted visuals. Inspect them when they appear repeatedly. A real external-link indicator, a meaningful status, or a deliberately composed image can serve a clear purpose. For product copy, check whether a person can tell what the product does, how it works, and what happens next.

## User friction and trust

These checks apply independently of who made the design. User impact takes priority over visual pattern frequency.

| What people may experience | Check and repair |
| --- | --- |
| Hard to scan or find the next action | On narrow and wide rendered views, find the primary action and important information. Remove or reduce badges, containers, effects, and competing buttons when they pull attention away from the task. Preserve meaningful grouping. |
| Uncertainty about what just happened | Trace the visible button label to the next screen, state, or commitment. If a button labeled Reserve only selects a date, adjust the label or clarify the remaining step. Check feedback and error recovery. |
| Required content is difficult to read or operate | Check actual foreground and background contrast, text reflow, clipping, visible keyboard focus, and keyboard access. Use the applicable WCAG 2.2 criteria and record observed measurements or states. |
| A decision is made on incomplete or misleading information | Check claims, prices, fees, availability, and consequences against real product data. Keep opt-out and cancellation discoverable where relevant. Flag fabricated reviews, artificial urgency, or wording that disguises a commitment. |
| The page feels unfinished | Exercise the primary flow in a safe test state, including loading, empty, error, or success states where relevant. Report dead controls and placeholder copy. Verify after the fix. |

The first-impression experiments by Tuch et al. found that visual complexity and familiarity affected aesthetic ratings of website screenshots. They did not test these specific AI patterns. NN/g's usability heuristics support visible feedback, understandable language, user control, and reducing low-value information. Experimental research on deceptive patterns supports treating hidden or misleading choices as a separate user-impact concern. Avoid inferring individual reactions or authorship from a pattern count.

## Score the screen when comparison is requested

Use the same task, viewport, page state, and checks for each version. Score each applicable criterion from 0 to 2 and attach evidence.

| Criterion | Evidence to collect |
| --- | --- |
| Hierarchy | First visible content, primary action, any element competing for attention |
| Purposeful presentation | Repeated labels, typography, numbering, or containers and what they contribute |
| Content and trust | Specific product explanation, verifiable claims, visible terms and consequences |
| Interaction clarity | Control label, actual outcome, and the next step or status |
| Accessibility and reflow | Contrast where measured, visible focus, keyboard use, clipping at compared widths |
| Completion | Core flow and relevant loading, empty, error, and success states |

- **2** meets the criterion in the checked state. **1** has a clear weakness and the user can still complete the task. **0** materially blocks, misleads, or excludes the user, or leaves the required flow incomplete.
- Use **Unverified** when the needed preview, data, interaction, or measurement is unavailable. Use **N/A** for a criterion that does not apply. Exclude both from the denominator and report them. Compare totals only across the same verified criteria, and give the per-criterion scores.
- Report the total as points out of twice the number of verified criteria, for example **9/12**. This skill's scale records observations on the reviewed screen. Contra's Elo, rubric, and detector scores retain their original meanings.
- A blocked primary flow, an undisclosed commitment, or an accessibility barrier belongs at the top of the findings regardless of total. Include the route, viewport, state, selector or visible control, and the smallest useful fix. Mark source-only or simulated evidence explicitly.

## Sources

- [Contra Labs research article](https://contralabs.com/research/frontier-design-benchmark) and [rubric](https://contralabs.com/frontierdesign/rubric) — metrics, sample distinctions, observed design patterns.
- [Tuch et al., International Journal of Human-Computer Studies, 2012](https://doi.org/10.1016/j.ijhcs.2012.06.003) — website first impressions and visual complexity.
- [Nielsen Norman Group usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and [aesthetic and minimalist design](https://www.nngroup.com/articles/aesthetic-minimalist-design/) — status feedback, user control, and the cost of irrelevant information.
- [Schaffner, Heysen, and Chetty, CHI 2026](https://doi.org/10.1145/3772318.3790383) — systematic review of user experiments on deceptive patterns.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — accessibility criteria, including text contrast (1.4.3), reflow (1.4.10), keyboard access (2.1.1), and visible focus (2.4.7).
