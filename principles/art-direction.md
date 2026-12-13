# Art direction and interaction

Use when choosing a visual direction, creating or evaluating assets, composing a page or building an interaction. For a small change, apply only the relevant sections.

**Outcome.** A visitor should know what the offer is, feel how the sections belong together and reach the primary action on their device.

## Choose a direction

Before composing a new page, establish these decisions from the brief, the supplied assets and a few relevant references. Reuse decisions the project has already made.

| Decision | What to establish |
| --- | --- |
| Visitor | What brought them here, what they need and what might stop them |
| Action | The next step and the evidence that will give them confidence to take it |
| Art direction | One recognizable idea grounded in the subject, a type hierarchy, a spacing rhythm and a deliberate use of color |
| Assets | The role of each important image or graphic, its source and the crop needed on a phone |
| Motion | What carries attention across each boundary and where the visitor needs stillness |

### Show the direction before investing in it

1. For each new concept, show reference images before substantial design or asset work. Start with the user's examples. Find missing examples, credit sources and point to the specific detail each image illustrates. If images cannot be shown, explain the gap and ask for a reference or a way to share a preview.
2. Look for patterns across different styles. Compare focal point, scale, spacing, contrast, imagery and movement. Separate what you see from what you think the user likes. Ask about any interpretation that would materially change the result.
3. Translate the shared idea into an original composition for this audience. Even when asked to copy, explain what works, suggest improvements and offer a distinctive interpretation. For a vague brief, show contrasting options, recommend one and explain the tradeoff.

A stark furniture catalog and a colorful festival poster might both give one oversized subject the entire stage. Test that hierarchy with the client's own subject before borrowing either palette.

## Compose with a purpose

- Give each section a job. Combine sections that make the same point. Change the composition when the visitor’s task changes.
- Preserve familiar controls, typography and spacing. Repeating a card grid for unrelated content requires a reason.
- Write the key copy before judging the layout. Use specific services, places, outcomes and evidence the client can substantiate. Never invent testimonials, results, awards or availability.
- A label that says “Choose a date” rarely needs a paragraph explaining the calendar. Keep help that prevents a mistake or clarifies a consequence.
- Reject generic AI imagery, recycled filler, blinking decoration and gradients that do nothing for hierarchy or readability. A status indicator must communicate a real state.

### Diagnose a weak composition

Use design theory to form a hypothesis, then check the rendered result with real content.

| Symptom | Principle | Try and verify |
| --- | --- | --- |
| An error appears to belong to the next field | [Proximity](https://lawsofux.com/law-of-proximity/) | Tighten the gap within the field group and increase the gap between fields. |
| Every item has a border and the page feels crowded | [Common region](https://lawsofux.com/law-of-common-region/) | Group a related set with one shared surface. Check whether alignment alone is enough for the items inside. |
| A frequent control is hard to reach | [Fitts’s law](https://lawsofux.com/fittss-law/) | Increase the hit area or shorten the travel. Check for accidental activation of adjacent controls. |
| Visitors must weigh several unfamiliar choices at once | [Hick’s law](https://lawsofux.com/hicks-law/) | Group choices by the decision being made. Keep common tasks direct and preserve expert shortcuts. |
| Everything looks equally urgent | [Isolation effect](https://lawsofux.com/von-restorff-effect/) | Reserve a distinctive treatment for the priority and review the page at thumbnail size. |

## Create and inspect assets

Prefer authentic client work, real photography and purpose-built graphics. Where new artwork is needed, recommend a source or method and ask whether to use a design tool or generate it, unless already decided. Start with Figma as the preferred tool, support alternatives such as Illustrator, Photoshop or Canva and help with setup. Check usage rights and record sources in the project.

**Test the hardest detail first.** Before producing a series, show one representative sample in the layout at its intended size. For a figure using a tool, can someone tell what the person is doing and where their hand meets the handle? Resolve the pose or simplify the scene before repeating it.

Inspect every selected asset on its own and in the rendered layout. Apply all relevant checks.

| Asset | What to inspect |
| --- | --- |
| Photography | Does the subject tell the right story? Compare lighting, color temperature, tonal range and mood across the set. Check the focal point after cropping and adding overlays. |
| Vector art | Zoom in for stray points, unintended spikes, abrupt stroke ends, gaps and awkward edges that barely touch. At display size, check the silhouette, line weight and intended meaning. Preserve deliberate stylization. |
| People and props | Trace the gesture from shoulder to hand to object. Check faces, proportions, weight, contact with the ground and which shapes pass in front of others. |
| Generated imagery | Inspect the entire image, including backgrounds, for distorted geometry, repeated fragments, implausible shadows, garbled text, incorrect marks and misleading details. Never present synthetic work as evidence of a real client result. |

Repair, replace or omit a failed asset and inspect the result again. Flag anything you could not visually verify.

## Connect sections with motion

Plan motion at the sketch stage for marketing pages. For each transition, describe **what remains visible, what changes as the visitor scrolls and where the eye lands**. A shift in scale, a moving frame or a continuing line can do the work.

### Example for an architecture studio

| Moment | What the visitor sees |
| --- | --- |
| Arrival | A drawing fills the hero. One window opening frames a glimpse of the finished room. |
| Scroll | The opening expands with scroll progress. The drawing recedes as the photograph takes over. |
| Arrival in the gallery | The edges settle onto the gallery grid. The same photograph becomes the first project image. Its caption stays still to read. |
| Smaller screen | Keep the framing idea and shorten the travel. Let the caption flow under the photograph. |
| Reduced motion | Show the drawing and finished photograph in reading order with descriptive captions. |

An emergency repair page needs a different rhythm. Keep the phone action reachable from the first frame. A service-area line might extend into a map as the visitor scrolls. Leave the contact details still.

### Interaction rules

- Give related movements consistent timing, direction and easing. Define how an element leaves or reverses before adding its entrance. Avoid sudden jumps when data arrives.
- Preserve normal scrolling and immediate access to navigation. A visitor can scroll quickly, reverse direction or jump straight to a section. Every destination must still make sense.
- Use stillness for reading. Avoid replaying the same reveal on every heading. A section can stay still while its alignment or imagery continues the previous composition.
- For a moving backdrop, keep the reading area stable. Watch a full loop on desktop and phone. Check the seam and the brightest and busiest frames behind the navigation, headline and action. Give visitors a way to pause continuous motion.
- If an effect causes visible delays or unstable scrolling, inspect the cost and simplify it. Preserve the visual relationship even if the technique changes.

### Art-direct the alternatives

Respect [reduced motion preferences](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html). Compose a deliberate still or a simpler sequence. Keep the message and actions available even if animation fails.

- **Reduced motion.** Inspect the actual result at display size. A frozen 3D scene can catch motion blur, a loading texture or an awkward angle. Try a sharp, fully rendered view chosen for its composition.
- **Small screens.** Recompose around the subject, reading order and thumb reach. Check narrow screens with motion both enabled and reduced. A tighter crop or fewer moving layers may preserve the idea.

If either version still looks weak, show the problem, recommend a specific alternative and ask whether the user wants a separately designed version. Explain the extra effort. Keep a clear, usable fallback while awaiting a decision.

## Design for the hand

- Test the most frequent action with either thumb. Consider device edges, browser controls, the open keyboard and where a hand might cover the result.
- Use a sticky action only when it helps the task. Check that it never covers the last field, focused control or final content.
- Make interactive states legible on touch and keyboard. Include focus, pressed, pending, success, failure and recovery where relevant. Keep the response to input immediate.
- Prefer a subtle fade mask for a clipped, nonessential preview with an obvious way to see the full text. Let critical labels, prices, errors and warnings wrap. A fade must never conceal a required choice.
- Use official provider controls or approved assets. Follow provider rules for marks, spacing and labels. For [Sign in with Google](https://developers.google.com/identity/branding-guidelines), prefer the provider-rendered button. Never redraw an integration logo.

## Verify the change

Choose checks proportionate to the risk. For a new marketing page, inspect representative desktop and phone layouts. Check the main action, real copy, image crops, spacing and reachable controls. For scroll changes, try slow, fast and reverse scrolling, direct navigation and reduced motion.

If two unrelated projects could swap their names and photographs without changing the experience, identify what the brief should change about the composition.

Report what you tested and any gaps. Follow [verification and feedback](agent-behavior.md#verification-and-feedback) before expanding the review or proposing a public example.
