# Benchmark-based design review

Use this reference for launch review or when the user explicitly requests a pattern audit. During design and refinement, work from [Visual direction and finish](visual-direction.md). A pattern's frequency gives review context. Only propose a change when it improves this screen's clarity, use, or visual craft. Compare the proposed change with the current treatment and preserve meaningful visual character, contrast, and information.

## How to read the benchmark

Contra Labs reports expert head-to-head preference (Elo), execution checks (Design Critique Rubric), and an AI-likeness estimate (Slop Detector). Read each on its own scale. The published research snapshot shows Gestalt at 1,928 Elo and an 89% expert win rate. Designer references scored 73.6 on execution checks and won 74% of their pairwise votes (425 of 574). The human-reference AI-likeness score was 0.9, while the model range was 1.2–66. DeepSeek V4 Pro had one of the lowest AI-likeness scores and the lowest preference ranking in that snapshot, with unfinished pages noted by the authors. Use these results to test design craft, execution, and task completion independently. The figures below use the [published research article](https://contralabs.com/research/frontier-design-benchmark) as accessed on 2026-12-09. The [live rubric](https://contralabs.com/frontierdesign/rubric) may show a later evaluation round.

## Pattern observations for review

Ask what meaning, affordance, or visual role the device adds. Keep it when that role supports the brief. Check that a proposed replacement does not create a different generic look or a less finished screen.

| Pattern | What the source measured | When to change it |
| --- | --- | --- |
| Heading repeated by a small label | In the detector's training set, 93% of AI pages used this on at least half their sections, compared with 11% of human pages. | Remove labels that repeat the heading. Keep a category or status when it conveys a separate fact. |
| Decorative section numbers | The training set showed 17% of AI pages and 0% of human pages using them. | Remove indices from unrelated marketing sections. Keep numbering for real steps, rankings, or references. |
| Habitual italic emphasis in hero text | In the article's benchmark results, Kimi K3.1 Pro used it on 51% of pages and GPT-6 Astra (ultra) on 43%. None of the human references in that report used it. | Remove emphasis that does not change how the sentence should be read. Keep italics with a clear editorial, semantic, or brand purpose. |
| Most content put in cards | The reported rates were 97% for Gemini 4 Argon, 94% for Gemini 4 Carbon, and 86% for Muse Spark 1.3. The article gives model figures for this example. | Use spacing or headings to group static content. Keep boundaries for selectable objects, comparisons, or meaningful units that need separation. |

## Additional patterns measured in the benchmark

These observations compare the named model's pages with other model pages in the research article. They do not measure how many people disliked a device. Use the rates to decide where to inspect, then assess the effect on this screen.

| Pattern | Observed frequency | Look for | Improve it when it interferes |
| --- | --- | --- | --- |
| Arrows repeated on links and buttons | Horizontal arrows appeared on 96% of Claude Fable 5.2 pages vs. 46% for other labs. Diagonal arrows appeared on 94% of GPT-6 Astra pages vs. 12% elsewhere. | In a list, every row, link, and button ends in an arrow. A diagonal arrow also marks internal actions, so it no longer identifies external links. | Use a clear verb or destination name and a consistent link style. Keep an arrow where it describes a direction, a disclosure, or a genuinely external destination. |
| Slogan-only headings | Most headings used short, parallel slogans on 55% of GPT-6.1 Sol pages vs. 4% for other labs. | Skim the page by headings alone. Several sections use variations of a benefit slogan and the reader cannot distinguish pricing, features, or instructions. | Name the subject or outcome of each section, such as “예약 가능 시간”. Keep a campaign tagline where it has a distinct role. |
| Benefits without an explanation | GPT-6.1 Sol explained the benefit without describing how the product works on 68% of pages vs. 11% for other labs. | The opening promises speed or ease but omits who uses it, what the user provides, or what happens next. | Add the smallest verifiable explanation of the workflow, such as selecting a date and reviewing the booking details. Use real constraints and data. |
| Marketing sections styled as system readouts | Gemini 4 Argon used technical-readout styling on 91% of pages vs. 35% elsewhere. | Fake statuses, figure references, counters, or system metadata appear in a section about a product benefit. They may look live or factual. | Keep real status and telemetry where users rely on them. Use a plain heading, example, or product image for an explanation. Remove fabricated readings. |
| Layers of tiny labels | Gemini 4 Argon used three or more levels of small text beneath a heading on 78% of its pages. The article provides the model figure here. | An eyebrow, badge, caption, and metadata line each ask for attention before the useful detail. At narrow widths they wrap into extra rows. | Consolidate the labels into a clear title and meaningful supporting text. Preserve important status, price, and constraints at a readable size. |
| Tilted cards, devices, and stickers | Kimi K3.1 Pro used tilted elements on 68% of pages vs. 28% for other labs. | A rotated product preview obscures text, overlaps the main action, or clips at narrow widths. | Straighten the preview or place the decoration outside the reading path. Retain deliberate angles if the product remains legible and the composition works at target widths. |
| Hero text dominates supporting details | A headline taller than four times the body text appeared on all Kimi K3.1 Pro pages in the article vs. 62% elsewhere. | A title wraps into several lines, crowds out the explanation or button, or clips with zoom or long labels. | Check wrapping and the position of useful content on supported screens. Use a responsive heading size and allow content to flow naturally. A large headline can work when it still leaves room for the task. |
| Center alignment across every section | DeepSeek V4 Pro centered every section heading on 44% of its pages vs. 1% of other labs' pages. | Long sections, forms, or comparable rows have inconsistent reading starts because each block is centered. | Align headings, fields, and comparison rows to stable reading edges. Keep centered treatment where it serves a short introduction or another deliberate composition. |

## Palette defaults and role collisions

The [Anthropic Frontend Design guide](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) identifies a very dark surface with a vivid yellow-green or red accent as a recurring default in generated designs. The guide also describes a cream surface paired with a high-contrast serif and a terracotta accent. Assess the color, typography, and composition together. A random hue swap can leave the same generic design. This is a qualitative design observation. Separately, [Recolor's CSS study of 1,000 highly linked homepages](https://recolor.page/research/colors-of-the-web-2026/) put blue first for 49%, green for 4.5%, and lime for 2.2% of its sample. The study used the HTML and CSS delivered by the server without running page scripts, and classified the main hue using its own method. Use these figures for context about the sample. They do not estimate the share of AI output using any color, apply to internal dashboards, or indicate preference.

| Review case | Look for | Change when it improves the screen |
| --- | --- | --- |
| Ready-made palette repeated across unrelated projects | Very dark surfaces and vivid accents appear despite a different brand, product, or audience. | Derive the surfaces, text, and focal color from this brief. A vivid green treatment can fit a real brand or intentional expressive direction. |
| One color has too many roles | The same accent signals a brand element, the current month, a progression button, and an attention status. Verify whether a reader can tell these roles apart at a glance. | Give emphasis to the most important measure or action. Use clear text, contrast, and distinct state treatments. Keep brand color where it adds character. |
| Color obscures comparison or state | Bars showing the same measure use several equally salient colors, or a warning can only be identified by color. | Keep consistent bar treatment for comparable values, highlight the selected series deliberately, and pair key state colors with labels, markers, or another visible cue. |

Judge the proposed palette on hierarchy, brand fit, legibility, and the user's task. Use [WCAG use of color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) and [Government Analysis Function guidance for chart colors](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-colours-in-charts/) for non-color cues and selective highlights.

## Inspect the parts users interact with

Use the following as practical review cases. They are derived from usability and accessibility guidance in the sources below. Contra's model percentages do not apply to these cases.

| Case | How to reproduce and what to change |
| --- | --- |
| Several controls look equally primary | At the original entry point, identify the next action. If several filled buttons, banners, or fixed bars compete, preserve the intended primary action and reduce the visual weight of optional actions. Keep genuine choices similarly visible. |
| A decorative element looks clickable | Compare controls with nearby badges, cards, and icons. Try keyboard and pointer navigation in a safe preview. Give real controls a clear affordance or remove the false affordance from static content. |
| Tiny, low-contrast text carries essential terms | Inspect the actual text and rendered background, including gradients and image overlays. Measure contrast and test zoom and reflow. Put price, availability, limits, and warnings where users make the decision. |
| A sticky bar, modal, or animation hides progress | Follow the task at narrow widths and with keyboard navigation. Check whether sticky controls cover the current input or focus, and whether motion delays reading or blocks interaction. Adjust placement and let content remain usable. |
| The form loses work or gives an unusable error | In a safe test state, try invalid input, loading, and recovery. Check that the error identifies the affected field, explains the repair, and retains input where appropriate. |
| The action overpromises or omits a commitment | Trace the button through its next screen and confirmation. Check whether a price, fee, renewal, availability limit, or consent is clear before the action. Report the observed label and resulting state. |
| A page promises content that is missing | Follow the visible links and controls. Check for placeholder text, unusable tabs, sample data presented as real, or missing success and empty states. Finish the flow or remove the unsupported promise. |

### Worked example

A booking page repeats “Available dates” above its own heading, adds `01` and `02` to unrelated sections, and labels date selection “Reserve”. At 375 px, a fixed-width row also clips the control. Prioritize the clipping and misleading label. Then remove the duplicated heading and ornamental indices where they contribute no information. Keep numbering if the interface genuinely guides users through sequential booking steps. Record the label, observed status, viewport, and whether verification came from a browser, code, or simulation.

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

The scale below supports detailed launch or usability checks. For visual finish, user friction, and design diversity on a 0–5 scale, use [Evaluate design results](evaluation-protocol.md#score-only-when-requested).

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
