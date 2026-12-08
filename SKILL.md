---
name: gestalt-design-workflow
description: "Design, implement, or refine web and app screens for a polished visual result that fits the product and audience. Use for landing pages, brand and product UI, dashboards, redesigns, design direction, visual polish, and design critique or launch review. Turn a product-specific visual direction into working UI and refine it against the rendered screen."
license: MIT
---

# Gestalt Design Workflow

The goal is a visually compelling, coherent, and usable screen for the intended audience. Judge design quality by the brief, the product's character, and the rendered result. Treat visual density and simplicity as design choices. Use [Visual direction and finish](references/visual-direction.md) as the main design guide. Use benchmark pattern observations only as review prompts when relevant. See [Sources](references/sources.md).

## 1. Read the brief and the existing screen

- Establish the audience, the main task, the desired character, the available content and assets, and required behavior. Inspect existing product screens, brand tokens, and comparable states. Ask only when context is needed to proceed safely or to resolve a material ambiguity.
- For existing work, capture or inspect the baseline when possible. Name one thing that already works, one design weakness, and the visible change that would improve it. Preserve meaningful information, controls, brand features, and relevant density. Base factual content on the brief or actual product data.
- Follow the requested scope. Implement when asked to build, redesign, or improve. Deliver findings and proposed changes for review-only requests. Keep narrow fixes focused.

## 2. Develop and choose a visual direction

- For substantial work, explore two or three options that differ in composition, reading order, or interaction. Explain how each option serves this product. Decide what should attract the eye, how typography and imagery support it, and what the next section or state should communicate.
- Choose the direction for audience fit, visual character, craft, clarity, and feasibility. Assign distinct roles to large surfaces, brand color, data highlights, and status using [Color roles](references/visual-direction.md#color-roles). For refinement, decide whether the screen needs clearer organization, richer visual treatment, restraint, or a combination in specific areas. Allow product-appropriate richness, including photography, color, expressive type, or dense information.
- Ground the direction in the actual product, its content, or distinctive assets. For substantial designs, check the lead content, composition, density, imagery, and color roles using [Evaluate design results](references/evaluation-protocol.md). Explore a different structure if the concept would serve an unrelated product equally well with a brand-name swap. Across unrelated briefs, check for repeated choices when comparable results are available. Preserve useful conventions and follow the required device sizes.
- For substantial work, build a mockup before the full implementation. Render the most demanding representative screen or slide in each candidate direction with the real content and data, not placeholder text. Make the candidates differ in structure, not only in color. Inspect every rendered mockup yourself before showing it: judge it against the brief, [Evaluate design results](references/evaluation-protocol.md), and the [pattern and palette observations](references/benchmark-review.md), including whether it reads as AI-generated or unfinished. Fix what you find in the mockup, re-render, and repeat until no material issue remains. Then recommend one direction, or a combination, with the visible reasons, and show the user the rendered candidates side by side at the same viewport. The user confirms or overrides the recommendation. If the user still finds a mockup generic, AI-looking, or unfinished, revise the mockup before building anything else. Build the remaining screens only after approval. If you cannot render, hand the mockup to someone who can and wait for the screenshots. Skip this step for narrow fixes or when the user explicitly asks to build directly. See [Mockup review](references/handoff-and-review.md#mockup-review).

## 3. Implement the direction

- Use [Handoff and review](references/handoff-and-review.md) to set the composition, hierarchy, assets, responsive behavior, and acceptance checks. For substantial work, define a visible improvement expected in the final screen. For a multi-section page or flow, specify how the design continues beyond the first screen. Treat the approved mockup as the reference: carry its type scale, color roles, spacing, and component treatment into every screen through one shared set of tokens or styles, and compare the build with the mockup screenshot.
- Implement the brief in the current agent session. Use existing components and styling where they serve it. Keep required actions, data, and relevant loading, empty, error, and success states working. Preserve the selected direction through implementation and adapt it where tested constraints require.

## 4. Critique and refine the rendered screen

- When rendering is available, inspect the screen at matching desktop and mobile widths and in matching states. Compare a redesign with the baseline and a new build with the chosen concept. Inspect the full requested surface. Judge the focal point, hierarchy, alignment, typography, asset integration, density, and detail. Use deliberate before/after evidence.
- Identify the most important visible shortcoming and refine it within the request. For broad design improvements, evaluate the visual benefit of each removal and the page's overall character. A polished result may require improving imagery, composition, contrast, type, spacing, or components. Give any removed grouping or emphasis a clear replacement when the content still needs it.
- Test the primary flow and affected states, including keyboard access, feedback, clipping, and reflow. Trace what the user expects, then what actually happens. In the final report, name concrete visible changes and evidence. Use [the three-outcome review](references/evaluation-protocol.md#review-three-outcomes) for substantial work. Mark browser checks and user preference as unverified when unavailable.

## 5. Run launch or pattern checks as relevant

- For launch/readiness reviews or explicit pattern audits, use [Benchmark-based design review](references/benchmark-review.md). Record a pattern finding only when its use creates an observable problem here. Keep conventions that support meaning, brand, navigation, or comparison. Treat stylistic observations without a demonstrated issue as optional.
- During launch review, check whether repeated accents still distinguish data, status, and actions at the rendered sizes. Use readable labels or other redundant cues where color communicates meaning. Prioritize task blockers, misleading results, and accessibility barriers. Trace control labels to actual outcomes in a safe test state. For explicit comparisons, use [Evaluate design results](references/evaluation-protocol.md#score-only-when-requested) for overall design outcomes and the benchmark rubric for detailed launch checks. Record evidence and unverified items. Treat frequency and count as context for review.
