# Testing and visual review

## Choose the smallest check that proves the change

Automatic verification covers the work performed. Ask before a broader review. Offer its scope, time including fixes and retesting, and likely benefit. If declined, report the checks you completed and gaps that remain.

| Change | Default evidence |
| --- | --- |
| Text or icon | Inspect the affected state and tightest relevant width. Confirm meaning, accessible label and destination. |
| Component | Exercise states, keyboard and touch. Inspect representative consumers around the layout breakpoint. |
| Page or flow | Walk the primary journey on phone and desktop. Verify links, back navigation, feedback, failure and retry. |
| Data or permission | Test valid, invalid and unauthorized paths against isolated fixtures. Inspect persistence and duplicate handling. |
| Shared dependency | Run affected consumer tests and builds. Compare behavior and bundle cost where relevant. |

Choose unit tests for branching rules, integration tests for boundaries and end-to-end tests for critical outcomes. Reproduce a defect before fixing it where practical. Add a regression test at the narrowest useful level. Use project scripts and synthetic data. Never send real submissions as a test.

## Inspect the rendered design

1. Compare the first viewport with the accepted direction and the visitor’s goal. Identify the first thing you see and the next action. Read the real copy aloud.
2. Inspect the whole page, then zoom into joins, baselines, crops, borders and tap targets. Look for clipped glyphs, touching elements, inconsistent gutters, repeated artwork and unintentional horizontal scroll.
3. Resize through breakpoints. Try long names, wrapped headlines, empty results, slow media, keyboard focus, open menus and the mobile keyboard. Check sticky elements against the last control.
4. Follow links, anchors and primary actions to their actual destinations. Inspect browser errors and failed requests. Observe animated transitions in motion, including reverse, interruption and reduced motion.
5. Correct confirmed issues in scope. Repeat the failing case and check adjacent states. A screenshot supports a visual finding. It cannot establish that a link works.

## When a broader review is approved

At a milestone or release, make separate passes for the visitor’s outcome, visual craft, accessibility, functional recovery, privacy, performance and maintainability. Start each pass from the acceptance criteria. Keep an independent reviewer’s observations separate if one is available.

Prioritize blocked journeys, data loss and exposure first. Then address confusing interactions, broken layouts and polish. Each finding should give the route, state, viewport, steps, expected result, observed result, impact and evidence.

> At 390 CSS pixels with the keyboard open, the sticky action covers the email error. The visitor cannot see how to recover. Reserve space or release the sticky action while editing, then repeat with the last field focused.

Finish with fixed issues, remaining risks, checks actually run and checks unavailable. Keep screenshots private. For exceptional feedback follow [learning from feedback](agent-behavior.md#learning-from-feedback).
