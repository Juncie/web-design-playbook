# Design theory in practice

Start with an observation. Use the principle to suggest a change, then test it. These are ways to reason about a design. None of them guarantees a sale.

## “Those two things look like they belong together.”

**Gestalt grouping** describes how visual relationships organize a scene. Two useful cues are [proximity](https://lawsofux.com/law-of-proximity/) and [common region](https://lawsofux.com/law-of-common-region/). Nearness suggests a relationship. A shared boundary can group items even across a wider gap.

Try hiding the card backgrounds. If the section falls apart, inspect alignment and the distance within each group versus the distance between groups. If the grouping survives, the borders may be unnecessary.

**Try saying** “Keep the description close to its heading. Give the next item more breathing room. Show me the section with the card borders removed.”

## “I keep tapping the wrong thing.”

[Fitts’s law](https://lawsofux.com/fittss-law/) relates target acquisition time to target size and travel distance. A small icon can have a generous interactive area. Check where the thumb starts and where it lands.

**Try saying** “Show me the actual tap areas around the plus and minus icons. Give them room to work one-handed without changing the icon size.”

## “I have to study this page before I can act.”

[Hick’s law](https://lawsofux.com/hicks-law/) helps explain the effort of deciding among alternatives. In a pricing comparison, three unfamiliar plan names may leave people stuck even when the page looks sparse.

Try labeling the plans with the situation each serves. Watch someone choose. Hiding necessary distinctions can add work.

**Try saying** “Let me compare plans by team size and the feature that changes the price. Keep the full details available.”

## “Every button is shouting.”

The [von Restorff effect](https://lawsofux.com/von-restorff-effect/) describes a memory advantage for an item that stands out among similar items. Use it as a prompt to check emphasis. Remembering the loudest element and understanding the right next step are different outcomes.

**Try saying** “Reserve the filled treatment for booking. Keep the other actions discoverable and check that someone can predict what booking does.”

## “Why did retrying create another record?”

**Idempotency** means repeating the same intended operation has the same effect as doing it once. Imagine the server saved an inquiry but the confirmation never reached the browser. A retry can recover that result while a genuinely new inquiry should still work.

**Try saying** “Simulate losing the response after saving. Retry the same request and show me the record count.” [See an implementation example](https://docs.stripe.com/api/idempotent_requests).

[Back to the web design field guide](README.md)
