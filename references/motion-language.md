# Purposeful motion language

## Define roles

Assign every animation one role:

- **Orient:** Explain where the user is or how content is organized.
- **Reveal:** Establish hierarchy and reading order.
- **Explain:** Demonstrate a process, relationship, or transformation.
- **Navigate:** Move between chapters, media, routes, or spatial positions.
- **Respond:** Confirm hover, focus, selection, drag, play, or submission.
- **Atmosphere:** Sustain the brand's pace without demanding attention.

Remove motion that has no role.

## Use a motion budget

### Serious

- One composed entrance sequence.
- One primary scroll narrative or media transformation.
- Restrained hover/focus feedback.
- Optional slow ambient media motion.

Favor fades with distance, masks, clip reveals, grid-line construction, image scale, and measured typographic transitions. Avoid bounce and playful overshoot unless the brand explicitly supports them.

### Balanced

- One entrance sequence with a short stagger.
- Section reveals or one pinned composition.
- Optional marquee or gentle background drift.
- Clear interactive feedback.

Use warm pacing and moderate contrast between rest and movement.

### Playful

- A high-character entrance.
- One persistent brand behavior, such as a marquee, rotating label, or product orbit.
- Expressive image/card hover states.
- One interactive composition such as tabs, a builder, or draggable gallery.

Keep the conversion path stable. Do not make every object float, wobble, or chase the cursor.

### Experimental modifier

Allow motion to become the navigation model: spatial pan, time scrub, draggable field, cinematic sequence, or audiovisual canvas. Provide clear orientation, a conventional fallback, and a way to pause or exit.

## Timing and easing

- Micro feedback: 120–220 ms.
- Control or card transition: 220–450 ms.
- Content reveal: 500–900 ms.
- Hero choreography: 700–1400 ms total.
- Stagger: 35–90 ms between related items.
- Ambient loop: 12–30 seconds, low amplitude.

Use ease-out for entrances, ease-in-out for spatial travel, and linear motion only for continuous marquees or timelines. Favor custom cubic-bezier curves, `power3.out`, or `expo.out` over default browser easing. Use overshoot only in playful mode.

## Implementation selection

- Use CSS transitions and keyframes for hover, focus, simple reveals, marquees, and ambient loops.
- Use GSAP for sequenced entrances, pinned chapters, coordinated media transforms, draggable interfaces, and complex scroll choreography.
- Use a component animation library when route or component state transitions dominate.
- Use canvas or WebGL only when the experience truly depends on spatial, procedural, or high-density visual behavior.

Animate `transform`, `opacity`, `filter`, and clip/mask properties where practical. Avoid repeated layout reads, large paint areas, and animation of layout properties on scroll.

## Loader policy

Use a branded loader only when real assets or an immersive scene need time to initialize. Keep it informative, tie its visual language to the site, and transition into the first composition. Do not add a fake loader to a fast brochure site.

## Scroll policy

Do not hijack ordinary scrolling. Use pinning sparingly and keep the next section discoverable. Smooth-scroll libraries must preserve anchors, keyboard navigation, browser history, and usable touch behavior.

Never make essential content readable only at one precise scroll position.

## Section handoffs

When the narrative benefits from continuity, choreograph the end of one section and the beginning of the next as one handoff. Use shared media, a continuing line or grid, a color-field takeover, a typographic carry, a mask reveal, or one pinned object that changes role across the boundary.

Choose the handoff before animating either section. The outgoing content should finish its job as the incoming content becomes legible; do not stack unrelated entrance and exit effects. Keep the DOM and reading order conventional, limit overlap to the visual layer, and ensure anchors still land on an understandable section state.

Use a clean cut when the topic, task, trust level, or conversion action changes sharply. Blending is a narrative tool, not a requirement for every boundary.

## Media policy

- Autoplay video muted and `playsinline`; expose controls when sound or playback matters.
- Start audio only after user intent and provide pause plus volume control.
- Use poster images and responsive media sizes.
- Pause or reduce offscreen media work.
- Treat media crops and transitions as part of the composition, not background filler.

## Reduced motion

Implement `prefers-reduced-motion: reduce` as a complete alternate choreography:

- Remove smooth scrolling, parallax, scramble, cursor trails, and continuous loops.
- Replace pinned sequences with normal document flow.
- Show all content immediately or with a short opacity change.
- Keep state changes and focus feedback visible.
- Preserve video and audio controls.

## Motion QA

Verify:

- Initial content appears even when animation initialization fails.
- Reloading mid-page does not leave content hidden.
- Back/forward navigation restores a sensible state.
- Keyboard and touch users can reach every interaction.
- Scroll remains responsive and no section traps the user.
- Frame rate stays stable on representative mobile hardware.
- Motion does not shift layout unexpectedly.
- All continuous movement stops or simplifies under reduced motion.
