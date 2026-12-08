---
name: gestalt-design-workflow
description: "Design or improve web and app screens through visual direction, implementation, and rendered critique. Use for new sites, landing pages, web apps, visual polish, UI redesigns, design briefs, and audits. Develop a distinct visual direction from the product and use benchmark patterns during review. Trigger explicitly when asked to use the Gestalt design workflow."
license: MIT
---

# Gestalt Design Workflow

Use The Creativity Company's public explore-then-direct approach as the starting point for a portable design workflow for coding agents. The phases, templates, and checks below are this skill's implementation. For evidence and source attribution, read [Sources](references/sources.md).

## 1. Establish the brief

- Identify the page or flow, intended audience, primary user action, content and assets available, and functional constraints. For existing products, inspect the relevant screens, component primitives, design tokens, and actual user flow. Preserve the product's established conventions and behavior where the brief calls for it.
- When asked to make an existing screen look better, identify the visual problem and what should carry the product's identity. When implementation is requested, make the chosen changes in the project. A review-only request calls for findings and proposed changes.
- Treat absent business claims, metrics, testimonials, and logos as unavailable. Work with supplied content or clearly identified sample data when the user requests a demo.
- Resolve reversible gaps with stated assumptions. Ask only when the missing input materially changes the requested outcome or authority to act.

## 2. Explore design directions

- Read [Visual direction and finish](references/visual-direction.md) for new builds, redesigns, and visual polish. Explore two or three viable directions for a new page or substantial redesign. Give each a different composition or reading order, a visual focus, a typography and asset treatment, and a reason it suits the audience.
- For a localized design change, compare two targeted approaches when they materially change the result. Keep the existing direction for routine fixes and user-specified changes. In an audit, reserve concepts for issues where a targeted fix leaves the core problem unresolved.
- Use the supplied brand, content, assets, and real workflows as constraints. Use references to inform composition and usability and develop an original design. See [Handoff and review](references/handoff-and-review.md) for the direction-card format.

## 3. Decide

- Compare options on clarity, brand fit, distinctiveness appropriate to the product, and feasibility. Choose the direction that best communicates the offer through its composition, type, content, and assets. Use the benchmark when reviewing the chosen design.
- Name the chosen direction and its decisive tradeoff. When the user asked for implementation, choose within scope and continue. When the user asked only for options, an audit, or a chance to approve the direction, stop at the corresponding deliverable.

## 4. Direct implementation

- Write a compact brief using [Handoff and review](references/handoff-and-review.md). Specify the visible composition change, main visual focus, type hierarchy, image or product treatment, rhythm across sections, responsive behavior, and acceptance checks. Preserve useful detail and craft. When removing a repeated device that gave structure or contrast, give that role to a specific layout, heading, image, or typographic decision.
- Execute the brief in the current agent session unless the user has authorized delegation. When another implementer is involved, pass the same brief and checks. Keep the direction stable unless testing reveals a concrete conflict with the user's goals.
- Reuse existing components and styling where they serve the direction. Make essential interactions work with the project's real state and data. Use existing project conventions for focus, errors, loading, and empty states.

## 5. Review the rendered result

- For builds or visual improvements, use a running preview when available. Compare the initial and revised screen at the same narrow and wide widths, or compare a new build against its chosen direction. Check whether the focal point, hierarchy, brand character, and composition match the brief. If the screen merely lost elements or still looks generic, revise the composition, type, or assets within scope and recheck. Exercise the primary flow and test clipping, overflow, keyboard access, and affected states.
- For audits, reproduce the reported viewport and state first. For clipping or overflow, identify the first affected element and its nearest constraining ancestor. Anchor the most consequential issues in a route, component, selector, or viewport. Give concise evidence and a repair. Honor a review-only scope.
- During launch review, follow the primary action through each visible step and compare its label with what actually happens. Use a safe test state for actions that submit real data or create a commitment. If an action cannot be exercised safely, mark its outcome unverified.
- Compare the visual weight of the primary action and its essential information with surrounding cards, borders, badges, and labels. Flag decoration when it competes with the main task. Keep elements that clarify category, sequence, affordance, or grouping. See [the launch checklist](references/handoff-and-review.md#launch-review) for evidence and examples.
- Apply [Benchmark-based design review](references/benchmark-review.md) during launch reviews and broad audits. Address task blockers, misleading outcomes, and accessibility barriers ahead of stylistic repetition. Score versions on the reference's common criteria only when the user requests a scored comparison. Report unverified criteria.
- Fix issues within scope and recheck affected states. Report what was implemented, the evidence collected, and any checks the environment could not run. No external model or special installation is required for this workflow.
