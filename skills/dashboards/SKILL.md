---
name: dashboards
description: Design operational or analytical dashboards around decisions, reliable metrics and drill-downs.
---

# Dashboards

## Decide what deserves attention

Ask who opens the view, how often, what decision it enables and what happens next. Sketch the first useful screen with representative synthetic data. For an operator, prioritize exceptions and the work queue. For an analyst, prioritize comparable trends and the ability to inspect underlying records.

For each metric record its source, unit, numerator and denominator if applicable, time zone, freshness, comparison period, exclusions and responsible owner. Label partial periods. Distinguish zero, unknown, delayed and restricted data.

> A support lead needs to see overdue requests and assign them. Start with the oldest unresolved requests, their owners and the age threshold. A lifetime ticket count can wait.

## Match the view to the decision

| Decision | Starting point | Check |
| --- | --- | --- |
| Has this changed? | Line chart with aligned intervals and explicit comparison | Missing dates, partial periods and boundary time zones |
| Where is attention needed? | Sorted bars or prioritized queue | Ties, long labels and a visible reason for priority |
| Which record is affected? | Table with headers, search and relevant filters | Stable ordering, pagination and return to the same row |
| What explains a number? | Drill-down preserving the metric's filter scope | Totals reconcile with the underlying permitted records |

Keep filters and scope visible. State whether filters affect one panel or the whole page. Preserve appropriate state on back navigation. Avoid leaking sensitive filters in URLs. Handle concurrent changes without resetting a user's place.

## Make evidence usable

Use consistent units and scales. Start quantitative bars at zero. Avoid implying certainty when the data is sparse. Convey status with labels as well as color. Provide [chart summaries and equivalent values](https://www.w3.org/WAI/tutorials/images/complex/). Use a semantic table for reading. Choose an [interactive grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) only when cell navigation or editing warrants the keyboard contract.

On a phone, prioritize the decision and critical columns. Keep secondary detail reachable. Test loading, genuine empty, no matching filters, delayed, partial failure, restricted access, a single row and a large result. Check keyboard access, refresh during interaction and a failed retry.

Return a metric definition, a worked example from summary to record, any discrepancy and the next action available to the user.
