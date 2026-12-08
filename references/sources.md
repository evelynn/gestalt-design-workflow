# Sources and attribution

Public material checked on 2026-12-09.

## Gestalt by The Creativity Company

- [Official Gestalt site](https://gestalt.stream/) presents exploration as central to its design approach and links access through an email request.
- [Ben South's launch announcement](https://x.com/bnj/status/2128237377483350340) describes working through a design, exploring possibilities, and directing coding models to implement the resulting direction. [Publicly readable copy](https://www.nitter.gq/bnj/status/2128237377483350340).
- The launch thread contains requests and outputs. The [Opendoor redesign replay](https://gestalt.stream/d/9c7e4c0c-13e5-5497-8b13-64f0ae87a1c0) and the [Allo poster-maker replay](https://gestalt.stream/d/7a7fc9e4-32d7-46a0-ace0-70f2a5adcb4e) document two different types of brief. The launch labels and replay links establish that they were shown. The replay UI is client-rendered, so the text review did not establish every scene, implementation detail, or visual characteristic.

## Benchmark research

- [Frontier Design methodology](https://contralabs.com/frontierdesign/methodology) describes briefing, designer exploration of three moodboard directions for human reference outputs, then build and feedback. It also describes its separate preference, rubric, and AI-pattern evaluation measures.
- [Frontier Design research article](https://contralabs.com/frontierdesign/blog) gives examples of frequently observed AI design patterns. Its published examples include redundant heading labels, selective italic emphasis, decorative section numbering, and ubiquitous cards. They serve as inspection prompts. Consider context and function before changing an element.
- [Frontier Design rubric](https://contralabs.com/frontierdesign/rubric) is the benchmark's execution-quality reference. Consult it for detailed reviews. This skill uses observable checks and does not reproduce the benchmark's scoring system.
- [DesignBench release record](https://designbench.com/releases/) documents the public announcement on December 2, 2026. [Rohtext launch coverage](https://rohtext.de/ki/gestalt-enttarnt-ben-south-enthullt-design-ki) corroborates the high-level division between design exploration and coding.

## Why the benchmark result matters for this workflow

[Frontier Design leaderboard](https://contralabs.com/frontierdesign/leaderboard) lists Gestalt first in blind professional-designer preference, at Elo 1,941 and 90% head-to-head win rate across 453 votes on the model. The panel recorded 5,454 blind votes by 50 designers across 33 briefs. GPT-6.2 Astra was second at 1,757 Elo.

The [35-criterion rubric](https://contralabs.com/frontierdesign/rubric) lists Gestalt at 83 and GPT-6.2 Astra at 87. Gestalt and DeepSeek V4 Pro both display 1 on the rounded AI-pattern detector while their overall preference ranks sit at opposite ends. Use real task fit and a same-brief preference comparison alongside visual and interaction checks. A pattern score alone cannot establish a better design.

The public announcement supports exploration and direction-setting before coding. The benchmark observes results and does not show which part of Gestalt's pipeline caused the preference lead. Contra separately documents moodboard exploration for its human reference designers. The design master in this skill applies those public ideas using readily inspectable design tokens and scope-specific standards.

## Design system references

- [Carbon Design System typography](https://www.carbondesignsystem.com/building-blocks/foundations/typography/type-sets) defines type roles as combinations of size, weight and line height and provides different sets for different contexts.
- [U.S. Web Design System design tokens](https://designsystem.digital.gov/design-tokens/) documents palettes, typography, spacing and component application through reusable tokens. Its [spacing scale](https://designsystem.digital.gov/design-tokens/spacing-units/) groups common gaps into reusable values.

## Related design skills

- [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) contributed the approach of deriving visual identity from the actual subject, audience, and brief.
- [OpenAI Frontend App Builder](https://github.com/openai/plugins/blob/main/plugins/build-web-apps/skills/frontend-app-builder/SKILL.md) informed the checks for a complete visual surface and comparison of the implemented screen with a chosen visual concept.
- [Impeccable](https://impeccable.style/docs/) informed the choice of targeted refinement based on the particular issue, including typography, hierarchy, color, layout, visual emphasis, and polish.

The workflow and its wording are maintained here and run without those tools installed.

## Color and data visualization

- [Recolor, The Colors of the Web 2026](https://recolor.page/research/colors-of-the-web-2026/) — color prevalence in the server-delivered CSS of a sample of highly linked homepages. Treat this as descriptive sample data.
- [UK Government Analysis Function, Data visualisation: colours](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-colours-in-charts/) — highlight selected marks and keep comparison and labels legible.
- [IBM Carbon, Data visualization color palettes](https://www.carbondesignsystem.com/building-blocks/data-visualization/color-palettes) — select a palette suited to discrete categories, ordered values, or other data relationships.
- [W3C, Understanding use of color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) — use a visible cue alongside color where color communicates information.

## User impact and review scoring

[Benchmark-based design review](benchmark-review.md) documents its source snapshot and citations for visual complexity, usability, accessibility, and deceptive patterns. Its optional comparison score evaluates observed screen issues on the same criteria across versions.

## Scope of this implementation

Gestalt's public contribution here is the explore-then-direct approach. The comparison criteria, two-to-three option default, handoff format, and rendered verification steps are authoring decisions for this portable skill. The benchmark contributes evaluation ideas and examples. Neither source establishes a required option count or a fixed list of forbidden elements for the Gestalt model. The implementation has no dependency on Gestalt model access, API credentials, or internal prompts.
