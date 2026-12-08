---
name: gestalt-design-workflow
description: "Explore distinct web or app design directions, select one based on the brief, then direct implementation through a concrete handoff and rendered review. Use for new websites, landing pages, web apps, substantial UI redesigns, web design direction, coding-agent design briefs, and design audits using benchmark-backed pattern and usability checks. Trigger explicitly when asked to use the Gestalt design workflow."
license: MIT
---

# Gestalt Design Workflow

Use The Creativity Company's public explore-then-direct approach as the starting point for a portable design workflow for coding agents. The phases, templates, and checks below are this skill's implementation. For evidence and source attribution, read [Sources](references/sources.md).

## 1. Establish the brief

- Identify the page or flow, intended audience, primary user action, content and assets available, and functional constraints. For existing products, inspect the relevant screens, component primitives, design tokens, and actual user flow. Preserve the product's established conventions and behavior where the brief calls for it.
- Treat absent business claims, metrics, testimonials, and logos as unavailable. Work with supplied content or clearly identified sample data when the user requests a demo.
- Resolve reversible gaps with stated assumptions. Ask only when the missing input materially changes the requested outcome or authority to act.

## 2. Explore design directions

- For a new page or substantial redesign, outline two or three viable directions before implementation. Give each a different content hierarchy, composition, or interaction sequence. State what the user sees first, how they reach the primary action, the visual treatment, and the main tradeoff.
- For a localized design change, compare two targeted approaches when they materially change the result. Keep the existing direction for routine fixes and user-specified changes. In an audit, reserve concepts for issues where a targeted fix leaves the core problem unresolved.
- Use the supplied brand, content, assets, and real workflows as constraints. Use references to inform composition and usability and develop an original design. See [Handoff and review](references/handoff-and-review.md) for the direction-card format.

## 3. Decide

- Compare options against the brief, especially the clarity of the user path, suitability to the brand and audience, feasibility, accessibility, and responsive behavior. Use [Benchmark-based design review](references/benchmark-review.md) to inspect repeated visual choices and weigh their effect on the task.
- Name the chosen direction and its decisive tradeoff. When the user asked for implementation, choose within scope and continue. When the user asked only for options, an audit, or a chance to approve the direction, stop at the corresponding deliverable.

## 4. Direct implementation

- Write a compact brief for the coding pass using [Handoff and review](references/handoff-and-review.md). Pin down content order, visual hierarchy, components and their states, assets, styling, responsive changes, accessibility, and acceptance checks.
- Execute the brief in the current agent session unless the user has authorized delegation. When another implementer is involved, pass the same brief and checks. Keep the direction stable unless testing reveals a concrete conflict with the user's goals.
- Reuse existing components and styling where they serve the direction. Make essential interactions work with the project's real state and data. Use existing project conventions for focus, errors, loading, and empty states.

## 5. Review the rendered result

- For builds, use a running preview when available. Inspect a narrow and wide viewport and exercise the primary flow. Check text clipping, overflow, visual hierarchy, keyboard access, and any interaction or state affected by the change.
- For audits, reproduce the reported viewport and state first. For clipping or overflow, identify the first affected element and its nearest constraining ancestor. Anchor the most consequential issues in a route, component, selector, or viewport. Give concise evidence and a repair. Honor a review-only scope.
- During launch review, follow the primary action through each visible step and compare its label with what actually happens. Use a safe test state for actions that submit real data or create a commitment. If an action cannot be exercised safely, mark its outcome unverified.
- Compare the visual weight of the primary action and its essential information with surrounding cards, borders, badges, and labels. Flag decoration when it competes with the main task. Keep elements that clarify category, sequence, affordance, or grouping. See [the launch checklist](references/handoff-and-review.md#launch-review) for evidence and examples.
- Apply [Benchmark-based design review](references/benchmark-review.md) during launch reviews and broad audits. Address task blockers, misleading outcomes, and accessibility barriers ahead of stylistic repetition. Score versions on the reference's common criteria only when the user requests a scored comparison. Report unverified criteria.
- Fix issues within scope and recheck affected states. Report what was implemented, the evidence collected, and any checks the environment could not run. No external model or special installation is required for this workflow.
