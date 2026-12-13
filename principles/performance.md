# Performance

## Measure the experience that matters

Choose a representative journey such as finding a product, opening its gallery and reaching checkout. For a small change, measure the affected step. Record route, device or emulation, build mode, network, cache state and what changed. Compare repeated runs of the same production build scenario before and after. Call out variability and missing evidence.

Use [Core Web Vitals](https://web.dev/articles/vitals) as field targets at the 75th percentile, evaluated separately for mobile and desktop.

| Signal | Good target | First places to look |
| --- | --- | --- |
| Largest Contentful Paint | ≤ 2.5 s | Response time, hero discovery, image dimensions, render blockers |
| Interaction to Next Paint | ≤ 200 ms | Long tasks, hydration, handlers and unnecessary rendering |
| Cumulative Layout Shift | ≤ 0.1 | Unreserved space, late fonts, banners and media |

A lab run can expose a regression. Label it as a lab result. When field data is unavailable, explain how to check after release. Add project-specific budgets for the expensive parts, such as initial script bytes or time to usable search, based on the baseline and audience.

## Investigate by symptom

- **Slow first view.** Check the network waterfall. Make the primary image discoverable early, size it for its rendered slot, reserve its dimensions and avoid lazy-loading it. Defer below-fold galleries and third-party embeds. Subset fonts when permitted.
- **Sluggish actions.** Profile the actual tap or keystroke. Reduce shipped JavaScript, split optional tools, avoid repeated data transformations and cancel obsolete requests. Keep immediate input feedback.
- **Uneven scrolling.** Inspect a performance trace during entry, reverse scroll and exit. Check layout reads mixed with writes, oversized layers, filters and continuous rendering offscreen. Simplify the measured bottleneck while keeping the visual idea.
- **Slow data.** Count requests and queries. Check waterfalls, repeated per-row queries, oversized payloads and missing pagination. Examine representative query plans before adding indexes. Define cache ownership, expiry and invalidation. Keep personalized results isolated.
- **Heavy integrations.** Identify the feature owner and measurable benefit of each script. Load optional vendors only when permitted and needed. Test an unavailable provider.

## Protect the design intent

When a requested change threatens a budget, show the measured delta or label the estimate. Offer the least disruptive alternative, such as a sharp still while an interactive model loads on demand. Check mobile and reduced motion independently. Report the original and revised result, any tradeoff and the remaining risk.
