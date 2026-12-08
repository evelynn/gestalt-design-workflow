# Visual direction and finish

Use this guide for new screens, redesigns, and visual refinement. Aim for a screen the intended audience can read, use, and recognize as belonging to the product. Assess the rendered aesthetic on the full requested surface. Run launch checks in [Benchmark-based design review](benchmark-review.md) when relevant.

## Start with the product

- Describe the audience, the decision the screen serves, and the character the product should communicate. Inspect supplied assets, brand tokens, real content, and the existing screen if available. Write down the visual feature worth preserving and the most consequential visual weakness.
- Choose a focal point that carries product information. A real product view, a well-composed brand photograph, a readable data visualization, or a typographic composition anchored in the offer can each work. Use supplied or permitted assets and show actual product content where representative. When no suitable asset exists, use the content and available design tools to build a coherent composition.
- Draw references from context when available. Describe the useful property in concrete terms, such as a strong type scale, a disciplined crop, or an asymmetric grid. Create an original design with its own content and proportions.

## Choose the kind of improvement that fits the screen

| What you observe | Design response |
| --- | --- |
| Flat, generic, or interchangeable with another product | Find the piece of content or imagery that tells this product's story. Give it a defined role in the layout. Use typography, a crop, a product view, or a data treatment that makes the screen recognizable. |
| Visually busy and hard to scan | Reassign emphasis by task. Keep useful depth, status, controls, imagery, and branding. Use grouping or spacing where it gives readers a clearer route through the information. |
| Clean but empty or unfinished | Recover useful content and detail. Refine line breaks, align edges, integrate assets, and finish controls and states. Add only elements justified by the brief. |
| Dense but appropriate for the task | Improve scan paths, ordering, and state feedback. Maintain visible data and comparison structure. Let the most important state stand out through proportion, type, or color. |
| Visually expressive and already coherent | Keep the existing character. Refine the weakest section or state and support smaller widths without neutralizing the design. |

## Specify visible choices

| Decision | Record in the design brief |
| --- | --- |
| Composition | Focal point, first-screen arrangement, primary and secondary reading order, image or content proportions, and mobile rearrangement |
| Typography | Display, body, and supporting roles, line length, leading, hierarchy, and how long titles wrap |
| Assets | The image, product view, graphic, or text composition to use, including crop, scale, alignment, and reason for its placement |
| Color and surfaces | Palette roles for surfaces, text, brand, selected data, categories, and status, with contrast and non-color cues where needed. |
| Rhythm and finish | Section pacing, alternating density where it fits, alignment, spacing, and typography or image details that create continuity |
| Interaction | The main action and its placement, accessible feedback, and any transitions that help explain a change in state |

Plan a concrete improvement for each material weakness. A catalog can gain craft from stronger product crops and clearer comparison rows while keeping its cards. A dashboard can improve through readable density and aligned numbers. A landing page may benefit from a compelling first-screen image or product view. Match the treatment to the actual task. Avoid swapping one common recipe for another by checking the new screen against the same product story, not a favored palette or layout.

## Color roles

Start from the brand, subject, and what people need to compare. Inspect which colors cover the largest areas and which accents recur. A saturated brand-led site can use expressive color confidently. A data-heavy report can make useful comparisons with quieter surfaces and a vivid focal mark. Choose by context.

| Role | Design decision |
| --- | --- |
| Base surfaces, text, and dividers | Set enough contrast to read the hierarchy. Choose neutral or branded surfaces based on the brief and where attention should sit. |
| Brand and editorial atmosphere | Give color to a recognizable logo, image, section, or brand treatment. Check whether large saturated areas pull focus away from the task. |
| Data comparison | Use a consistent fill and scale for marks that encode the same measure. Use a distinguishable treatment for the selected period or series. Keep labels and values available independently of color. |
| Semantic state | Reserve status treatment for a real state such as success, warning, or error. Pair the color with words, an icon, or another visible cue. Keep action and status roles distinguishable. |

### Match color to the work

| Screen purpose | What color should help users do | Possible treatment |
| --- | --- | --- |
| Executive report or analytics | Find the main result, compare equivalent values, and spot the selected period. | Give the main result a readable hierarchy. Use one consistent treatment for comparable data, a distinct selection cue, and genuinely different colors for separate categories when needed. |
| Operations dashboard or admin tool | Scan dense rows, detect exceptions, and distinguish current selection from system state. | Keep repeated rows calm and reserve prominent status treatments for real states. Pair status with labels and use a different cue for row selection. Useful density can stay visible. |
| Forms, booking, billing, or checkout | Identify the next step, distinguish an error from a commitment, and read terms before acting. | Give the primary action a stable treatment. Use field-level feedback and readable labels for errors, totals, consent, and confirmations. |
| Marketing, portfolio, or campaign | Recognize the subject or brand and understand the offer. | Build around supplied brand colors, a product image, or an editorial image treatment. Strong color can carry the story when it supports the composition and content. |
| Documentation, public information, or long-form reading | Read comfortably, find links, and recognize notices or updates. | Use clear text contrast and recognizable link styles. Use color for useful navigation, examples, or notices with visible labels. |

Treat these as decision examples. Choose from the actual brand, visual assets, key reading or interaction task, and viewing conditions. Test the alternative at the same site width and page state. Compare how much space the largest colored surface takes, whether the eye still finds the important content, and whether action, selection, and status read distinctly.

For a corporate report, a useful comparison is whether the main value still stands out when chart history is subdued and only the selected period has an accent. Where several business bars show one measure, use a common fill and let the labeled lengths convey the comparison. If brand green is required, place it intentionally and keep warnings and selection distinguishable.

At review, look at the full page first. If a dark backdrop and a high-chroma accent recur in the hero, navigation, chart, and statuses, name the specific collision and keep or reassign the color based on function. Changing the hue alone leaves the same hierarchy. Confirm the important labels and controls in the rendered state, then check applicable text or non-text contrast and non-color cues. See [palette observations](benchmark-review.md#palette-defaults-and-role-collisions) for evidence and review cases.

## Compare and refine

Use [Evaluate design results](evaluation-protocol.md) for matched comparisons or a multi-brief review. Compare composition and purpose alongside palette or typography. Use an independent review when asked to validate a high score and an eligible reviewer is available.

1. For an existing screen, record the baseline before changing it when a preview is available. Compare the baseline and revision at the same viewport and state. For a new screen, compare the rendered result to the chosen design brief.
2. Compare the visual result against the brief. Identify what draws attention first, what feels specific to the product, and what improved through color, typography, imagery, layout, or detail. Check the screen below the first fold or the equivalent downstream state, on desktop and mobile.
3. Check for regressions: lost brand character, reduced useful information, weaker grouping, worse image crops, or a new repetitive visual treatment. Compare whether the prior screen handled each of those better. Retain the useful parts and refine the weakest visible area. Keep controls, focus, and the main flow intact.
4. Report the concrete visible difference and the evidence, such as the changed focal point, improved crop, or stronger scan path. Mark visual verification unavailable when no rendering is possible. Describe a preference as design judgment until supported by feedback from the intended audience.

## Example

A neighborhood ceramics studio has one strong studio photograph, class details, and a working booking route. One direction puts the studio photo alongside an editorial headline and uses a narrow facts column for duration and materials. Another opens with the class schedule and uses the photograph between class information and studio details. Choose based on what the audience needs to decide. For hesitant first-time visitors, the photo-led direction can show the space, feature a clear class title and early date link, and place factual details directly below on mobile. Use spacing and alignment to group the information, keeping the photo treatment, typography, and useful class facts. Review the crop and booking path at both widths.

For a dense admin screen, improve alignment and grouping while preserving the existing information and working controls. A pronounced editorial hero may be inappropriate. Use the main workflow, such as comparing records or resolving a queue, to determine the focal point and amount of information shown.
