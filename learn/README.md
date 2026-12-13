# Web design field guide

A vocabulary for describing what you see, why it works and what to ask for next. Start with a feeling in the left column, then follow the term to a concrete example.

This is a reference for people. For practical explanations of grouping, reach, choice and emphasis, see [Design theory in practice](theory.md).

## Find the words

| What you want to say | Useful term |
| --- | --- |
| “I want the page to tell a story as I move through it.” | [Scrollytelling](#scrollytelling) |
| “These sections should feel like one continuous scene.” | [Visual continuity](#visual-continuity) |
| “The photo should start moving just as the headline settles.” | [Scroll choreography](#scroll-choreography) |
| “Design the page around how it moves.” | [Motion-driven art direction](#motion-driven-art-direction) |
| “That hand and the prop almost touch, and it looks wrong.” | [Visual tangent](#visual-tangent) |
| “Can I tell what the figure is doing from its outline?” | [Silhouette test](#silhouette-test) |
| “I want to scrub backward through the movement.” | [Scroll-driven animation](#scroll-driven-animation) |
| “Play the transition once the image comes into view.” | [Scroll-triggered animation](#scroll-triggered-animation) |
| “Keep the drawing in view while the explanation changes.” | [Sticky positioning](#sticky-positioning) |
| “Use the same image to connect the two layouts.” | [Shared element transition](#shared-element-transition) |
| “Reveal the room through the shape of a window.” | [Masking and clipping](#masking-and-clipping) |
| “Let the text soften at the edge instead of ending in dots.” | [Fade mask](#fade-mask) |
| “The end of that movement feels mechanical.” | [Easing](#easing) |
| “Make the background feel farther away.” | [Parallax](#parallax) |
| “Let neighboring rows of work glide in opposite directions.” | [Counter-moving marquees](#counter-moving-marquees) |
| “Pick a sharp, intentional still for the animated scene.” | [Poster frame](#poster-frame) |
| “Let me reach that action while holding my phone.” | [Thumb reach](#thumb-reach) |
| “Keep the idea but make the movement optional.” | [Reduced motion](#reduced-motion) |

## One scene, three ways to describe it

A visitor starts with a floor plan. A window in the drawing expands to reveal the finished room. The same photograph settles into the project gallery, and the caption becomes readable.

| Lens | The question it answers | In this scene |
| --- | --- | --- |
| Story | What does the visitor learn? | A design on paper became a real space. |
| Choreography | What happens when? | The window grows, the drawing recedes, the frame settles, then the caption appears. |
| Art direction | What makes it feel like this studio? | The window proportions, fine drafting lines and quiet pacing recur throughout the page. |

“Scroll choreography” and “motion-driven art direction” are useful creative descriptions. Different designers may use other names for them. Pair the phrase with the behavior you want.

## Story and composition

### Scrollytelling

Scrolling advances an explanation or narrative. Each step adds meaning. A renovation story might reveal the original site, the structural change and the finished room from the same viewpoint.

**Try saying** “Let visitors discover what changed in the renovation as they scroll. Hold the viewpoint steady so they can compare the three stages.”

[See how The Pudding combines text and a sticky graphic](https://pudding.cool/process/scrollytelling-sticky/).

### Visual continuity

A recognizable shape, alignment, material or image gives the eye something to follow as the composition changes. You can create continuity even on a still page.

**Try saying** “Continue the roofline from the hero photograph into the diagonal edge of the project grid.”

### Scroll choreography

The sequence, overlap and timing of movements linked to scrolling. Imagine directing the visitor’s attention from one element to the next. Decide what stays still, too.

**Try saying** “Keep the floor plan still until the window starts to open. Let the drawing fade as the photograph expands. Hold the frame still while the caption is read.”

### Motion-driven art direction

Choosing imagery, typography, layout and pacing together because movement is central to the concept. This affects what assets you commission before a developer animates anything.

**Try saying** “Choose a plan and a photograph with matching window proportions. Build the gallery grid around that shape so the transition has somewhere to land.”

### Visual tangent

When two contours just touch or nearly meet, it can be hard to tell which object is in front. A deliberate overlap or a clear gap can make the relationship easier to read.

**Try saying** “Move the handle into the palm and let the fingers overlap it. Leave daylight between the elbow and the torso.”

### Silhouette test

Imagine filling the figure and its props with one solid color. See whether you can still read the action at the size it will appear on the page. A confusing outline is a reason to revisit the pose before polishing small details.

**Try saying** “Show me the pose in silhouette at phone size. I want to recognize the action before I see the face or clothing.”

## How the movement works

### Scroll-driven animation

Scroll position controls animation progress. In a simple example, scrolling halfway through the scene opens the window halfway. Scrolling back closes it.

**Try saying** “Tie the reveal directly to the scroll position. Stop when I stop and reverse when I scroll up.”

[Explore scroll timelines on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations).

### Scroll-triggered animation

Crossing a point starts an animation with its own duration. It can finish while the visitor holds still.

**Try saying** “When the caption enters view, reveal it once in a short transition. Let it finish even if I stop scrolling.”

### Sticky positioning

An element scrolls normally until it reaches a chosen edge, then stays there within the limits of its container. The surrounding content can keep moving.

**Try saying** “Keep the site plan visible while the three annotations scroll beside it. Release it when the next chapter begins.”

### Shared element transition

One recognizable element changes position, size or framing between two views. Seeing the same object helps visitors understand where they landed.

**Try saying** “When a project opens, carry its thumbnail into the detail page and expand it into the hero image.”

### Masking and clipping

A clip defines a visible boundary. A mask can also reveal an element gradually through partial transparency. A crisp circular opening and a softly feathered edge call for different treatments.

**Try saying** “Reveal the image through the arch. Keep the edge crisp until the photograph fills the frame.”

[Compare masks and their transparency on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/mask-image).

### Fade mask

A transparency fade at an edge suggests that more content continues beyond the visible area. It works well on a horizontally scrolling row or an expandable preview. Keep the full text available. Prices, required choices and errors deserve enough space to read.

**Try saying** “Fade the last line of the excerpt into the background and give me a visible way to expand it.”

### Easing

How speed changes during a movement. A panel that moves quickly at first and decelerates as it settles can feel responsive and controlled.

**Try saying** “Start moving as soon as I tap. Ease out gently into the final position and remove the bounce.”

### Parallax

Layers move at different rates, creating an impression of depth. A near branch might travel farther across the scene than a distant hillside.

**Try saying** “Keep the text still and let the distant landscape drift slightly behind the foreground.”

### Counter-moving marquees

A marquee is a continuously moving strip of content. To describe opposing rows, specify direction, speed and what should stand still. If the movement follows the visitor’s scroll, say that explicitly.

**Try saying** “Alternate the direction of each portfolio row. Keep the headline and action still, and check that I can read them even when the brightest project passes behind them.”

### Poster frame

A still image chosen to represent a moving scene. The strongest composition might come from a separate render with different lighting, framing or focus.

**Try saying** “Choose a crisp three-quarter view that shows how the parts fit together. Use it for reduced motion and check the crop on a phone.”

## Comfort and interaction

### Thumb reach

How easily someone can reach a control while holding a phone. The comfortable area changes with grip, screen size and which hand is holding the device.

**Try saying** “Keep the main action easy to reach with either thumb. Check that the keyboard and sticky controls leave the last field visible.”

### Reduced motion

A version of the experience that removes or simplifies nonessential movement for people who prefer it. The story and its controls should still work.

**Try saying** “For reduced motion, place the drawing beside the completed room and retain both captions. Skip the zoom and parallax.”

[Read W3C’s guidance on animation from interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html).

## A quick way to study a reference

Pause mid-scroll. Does the motion stop with you? Reverse direction. Does the scene rewind? Look for the object that connects the two sections. Finally, describe what the movement helped you understand.

A reusable sentence for your next brief is **“Keep ___ visible while ___ changes. As I scroll, ___ should lead into ___. Once it settles, I should be able to ___.”**
