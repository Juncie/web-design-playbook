---
name: scroll-effects
description: Design and test scroll-linked transitions, connected sections and continuous marquees.
---

# Scroll choreography

## Storyboard the boundary

Show the user the entry, midpoint and exit as three frames with the same content. Identify what the viewer learns, what stays anchored, what moves and where attention lands. Choose a visual connection grounded in the subject.

| Intent | Technique | Test |
| --- | --- | --- |
| Compare before and after | Align landmarks and move a mask between two views | Reversing restores alignment. Both views are understandable separately. |
| Carry a product into its details | Match the object’s position and scale to the next layout | Resize midway. Check the handoff without a flash, duplicate or jump. |
| Explain a process | Keep a diagram sticky while short steps change the highlighted part | Step order is meaningful without pinning. Check short landscape screens. |
| Demonstrate breadth behind a quiet headline | Counter-moving rows of real work | Run a full cycle. Check the brightest tile, loop seam and pause control. |

## Choose what controls time

- If stopping and reversing scroll should control the animation, map progress to a scroll or view timeline. Use [CSS scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations) where supported. Provide a complete normal-flow baseline.
- If entering view simply starts a timed transition, use a visibility trigger. Define whether it can replay. Avoid applying the same reveal to every section.
- If an effect runs continuously, design its rest state and pause behavior. A marquee can run independently of scrolling. Avoid duplicate focus targets when wrapping a decorative track.
- Use an existing animation library for genuinely coordinated sequences when it earns its cost. Remove listeners and timelines on unmount. Avoid taking over wheel, touch or keyboard scrolling.

## Example handoff

A textile maker opens with a macro weave. The edge of a thread continues down the page as the fabric scales into a finished jacket. The thread settles under a size selector and stops. On a narrow phone, use a shorter crop transition. With reduced motion, place the two views in sequence with the same thread connecting them.

## Verify continuity

Test slow, fast and reverse scroll, refresh midway, deep links, keyboard navigation, font loading, resize and touch interruption. Check reduced motion and disabled animation. Ensure no text waits on a script to become readable. Profile a representative phone and simplify the measured bottleneck.

Return the transition plan, a short capture when available, phone and reduced-motion evidence and any remaining gaps. A still frame alone cannot demonstrate timing.
