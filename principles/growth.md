# Search and analytics

## Connect intent to evidence

Choose one decision per page. Record the query or question, the reason this page deserves to answer it, the evidence on hand, the visitor's next step and how to recognize success. Use existing search data, customer interviews and sales language when available. Label inferred keywords as hypotheses. Never invent volume, demand or rank.

A repair shop might target “can a split chair seat be repaired?” with a documented repair and a way to submit a photo. A general services page can link to that example without repeating it.

## Publish discoverable pages

- Follow [Google's SEO guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide). Give each useful page a descriptive title, primary heading, summary, stable URL and crawlable links. Inspect the rendered page, status code, canonical URL and index directives.
- Keep sitemaps aligned with canonical public URLs. Map moved pages to relevant replacements with permanent redirects. Test internal links and missing pages. Keep preview environments private and check production for accidental indexing blocks.
- Add supported structured data only for visible, verified facts. Validate output and preview social cards. Keep private content behind access controls.
- For [local search](https://support.google.com/business/answer/7091?hl=en), verify service areas, contact details, hours and actual locations against owner records. Recommend profile corrections. Confirm authorization before editing listings. Give location pages unique local evidence.
- For [AI search](https://developers.google.com/search/docs/appearance/ai-features), answer real questions plainly with original examples, dates and attributable sources. Make key facts accessible as text. Treat experimental tactics as hypotheses. Avoid promises about inclusion or citations.

## Measure the outcome

Plan events before adding a vendor. Reuse the installed integration and apply the project's privacy decisions. Define the trigger, allowed properties, owner and decision each event informs.

| Example event | Fire when | Common mistake |
| --- | --- | --- |
| `quote_started` | First meaningful interaction with the request | Counting page views as starts |
| `quote_failed` | An attempt ends in a known failure category | Logging field values or provider errors |
| `quote_received` | The agreed system confirms receipt once | Firing on button click or refresh |
| `lead_qualified` | A permitted business process confirms fit | Treating every request as qualified |

Use stable event names and a small property allowlist. Keep identifiers, contact details, free text and sensitive query strings out of analytics. Inspect automatic collection too. Check the [analytics provider's data rules](https://support.google.com/analytics/answer/6366371?hl=en).

Test a successful journey, cancellation, failure, retry, refresh and applicable consent states in a debug environment. Inspect network payloads and the receiving system. Measure completed journeys against eligible starts using consistent units and time windows. Record exclusions, consent gaps and sample limitations. Compare against a baseline before claiming improvement.
