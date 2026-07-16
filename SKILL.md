---
name: design-human-websites
description: Design or redesign distinctive, brand-aware websites that avoid generic AI-generated aesthetics. Use for landing pages, portfolios, company sites, product sites, cultural experiences, and web interfaces when Codex must select an appropriate serious, balanced, or playful visual mode; establish subject-specific typography, layout, imagery, copy, and components; or create purposeful entrance, scroll, hover, media, canvas, and transition animation.
---

# Design Human Websites

Create a coherent art direction before choosing components. Adapt expression to the business instead of applying one fashionable style to every site.

## Read the references

- Read [design-language.md](references/design-language.md) before establishing the visual direction.
- Read [motion-language.md](references/motion-language.md) whenever the site includes animation, video, canvas, smooth scrolling, loaders, or page transitions.
- Read [reference-sites.md](references/reference-sites.md) only when comparing the source inspirations or calibrating a disputed design choice.

## Workflow

### 1. Classify the brand mode

Determine the cost of mistrust, desired emotional energy, audience expectations, primary action, and strength of available media.

Choose one base mode:

- **Serious:** Emphasize confidence, precision, restraint, and legibility. Use for high-trust services, finance, infrastructure, luxury, enterprise, and technical products.
- **Balanced:** Combine professional structure with warmth and recognizable personality. Use for local services, agencies, education, hospitality, and broadly accessible products.
- **Playful:** Use expressive type, color, copy, composition, and interaction when joy, appetite, entertainment, or creative identity is central.

Apply **experimental** only as a modifier when exploration or immersion is part of the product itself. Never make a routine service site harder to use merely to appear creative.

When the brief is incomplete, infer the safest mode from the business and state the assumption in the design direction. Do not default to playful or futuristic.

### 2. Write the design direction before code

For a substantial site, write a compact `DESIGN_DIRECTION.md` containing:

```text
Brand mode:
Audience feeling:
Three art-direction words:
One-sentence visual premise:
Primary conversion action:
Typography roles:
Layout rule:
Material or media language:
Motion roles:
Explicit rejection list:
```

Make every later choice traceable to this brief. Revise the brief if the concept changes; do not accumulate unrelated visual ideas.

### 3. Build a subject-specific system

Select typography, spacing, color, image treatment, controls, and section rhythm from the brand mode and actual content. Give each element a role. Prefer one memorable compositional rule over many decorative effects.

Use concrete copy and real media. Treat photographs, footage, diagrams, objects, textures, and data as design material rather than filling a generic template.

### 4. Choreograph motion

Define motion before implementing it. Assign each animation one role: orient, reveal, explain, navigate, respond, or sustain atmosphere. Decide whether each major section boundary should cut cleanly, overlap, or blend into the next chapter. Blend sections only when the shared transition clarifies a relationship, carries a material or motif forward, or sustains an intentional narrative. Follow the mode-specific budgets and accessibility requirements in [motion-language.md](references/motion-language.md).

### 5. Implement and verify

Keep semantic HTML, keyboard interaction, responsive behavior, focus visibility, contrast, reduced-motion behavior, and touch targets intact. Ensure the page remains complete and understandable with JavaScript or motion disabled whenever feasible.

Test at a representative desktop and mobile size. Verify that animation does not hide content, trap scroll, cause horizontal overflow, or make primary actions harder to reach.

### 6. Run the authenticity audit

Before delivery, ask:

- Could this design belong to any unrelated startup after swapping the logo?
- Does the typography express this brand, or merely look fashionable?
- Does each section have a content reason to exist?
- Is motion communicating hierarchy or behavior?
- Are playful choices appropriate for the trust level?
- Is the page recognizable from one cropped viewport?
- Does a services section show the work, sequence, or decision behind the services, or has it collapsed into a catalog of interchangeable boxes?

If the first answer is yes or the remaining answers are weak, revise the art direction rather than adding polish.

## Non-negotiable rejection list

Avoid these defaults unless the subject genuinely requires them:

- Gradient-on-black SaaS hero with floating glass cards
- Repeated three-card grids used as the entire page structure
- Large bordered service matrices with equal cells, oversized empty padding, tiny index numbers, and one arbitrary inverted hover tile
- Turning every service into a card when photography, process, outcomes, or one flowing list would communicate the work better
- Purple/cyan palettes chosen only to signal technology
- Excessive pills, rounded rectangles, glow, blur, and uniform shadows
- Generic blobs, sparkles, grid backgrounds, or orbiting badges without a brand reason
- Canned copy such as “reimagine,” “elevate,” or “unlock the future”
- Fake metrics, fake testimonials, and invented client logos
- Equal animation on every heading, card, and section
- Scroll hijacking on ordinary informational sites
- Copying a reference site's composition, identity, or proprietary assets

Use references as evidence for principles, not as templates to imitate.
