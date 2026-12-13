# Start here

Standardize the quality and decision-making process while preserving creative freedom.

## Identify the project

Inspect the target project and its existing instructions first. A fresh conversation alone does not mean a new project.

| What you find | What to do |
| --- | --- |
| New project | Run [interactive kickoff](start/kickoff.md) in chat. Offer the short Autopilot path or a guided walkthrough. Recommend the stack last. |
| Existing work without a brief | Read the relevant code, documentation and design. Summarize what you can verify and ask only about consequential gaps. |
| Existing brief | Resume from it. Check for changed decisions and continue the task without repeating discovery. |

Keep the audience, primary outcome, creative direction, stack, exceptions and next step in one short project brief. Use the project’s existing convention, or `PROJECT.md` if none exists.

## Core principles

- Protect the project’s primary outcome. Explain meaningful conflicts and offer an alternative that preserves the user’s intent.
- Verify claims. Separate observed facts from recommendations. Ask when missing evidence would force a consequential guess.
- Make routine, reversible decisions. Offer Autopilot after three requests for input. It never expands permissions.
- Design marketing pages as connected experiences. Plan how a visitor’s attention moves across sections. Keep actions reachable and copy specific.
- Reuse tested behavior. Fit the layout, imagery and voice to this brief.
- Protect accessibility, privacy and performance throughout. Keep updates concise. Explain strategy and meaningful tradeoffs at the user's level.
- Estimate implementation, error handling and testing together. Allow one shared overrun of up to 25%, capped at ten minutes. Pause safely at the limit unless the user approves more time.
- Intervene after two attempts or three minutes without progress, whichever comes first. Consult the decision guide before retrying.
- Verify the change in proportion to its risk. Ask before a broader review. Report any gaps.
- Show the exact proposed addition and get explicit approval before adding anything to the public playbook. Each commit needs its own check-in.

## Task index

Match the immediate task and its effects. Open only the relevant sections, one phase at a time. Recheck when scope changes. Skip the learning guide and unrelated skills. Treat linked websites as sources to consult when needed. Never load the entire repository by default.

For example, a typo in a button calls for a fit check. A new booking flow also touches forms, failure states, privacy and measurement. Read the relevant guidance as you reach each step.

| When | Read |
| --- | --- |
| A request conflicts with the goal, evidence is missing or the user wants more autonomy | [Judgment and delegation](principles/agent-behavior.md#judgment-and-delegation) |
| Scope grows, estimates slip or work stalls | [Time and recovery](principles/agent-behavior.md#time-and-recovery) |
| Choosing checks, presenting results or proposing a lesson | [Verification and feedback](principles/agent-behavior.md#verification-and-feedback) |
| Exploring visual references, designing pages, checking artwork or adapting motion and mobile interactions | [Art direction](principles/art-direction.md) |
| Planning a page, writing copy or changing a call to action, form message or conversion path | [Copywriting and conversion](principles/copywriting.md) |
| Building or changing a form, validation, submission endpoint or downstream data flow | [Forms and data handling](principles/forms.md) |
| Choosing infrastructure, coding or refactoring | [Architecture and coding standards](principles/architecture.md) |
| Changing media, animations, bundles, queries or responsiveness | [Performance](principles/performance.md) |
| Changing layout, navigation, controls, content or motion | [Accessibility](principles/accessibility.md) |
| Launching public content, changing URLs or measuring actions | [Search and analytics](principles/growth.md) |
| Adding data collection, vendors, cookies, payments or legal pages | [Privacy and legal review](principles/privacy.md) |
| Checking work, reviewing UI or preparing a milestone | [Testing and visual review](principles/review.md) |
| Shipping, changing environments or handing off a project | [Deployment and documentation](principles/delivery.md) |
| Choosing a visual language or reconciling references | [Design styles](skills/design-styles/SKILL.md) |
| Planning scrollytelling, pinned scenes or moving backdrops | [Scroll choreography](skills/scroll-effects/SKILL.md) |
| Considering a 3D scene, model viewer or product render | [3D for the web](skills/web-3d/SKILL.md) |
| Designing metrics, reports or an operational queue | [Dashboards](skills/dashboards/SKILL.md) |
| Building privileged screens, role controls or bulk actions | [Admin panels](skills/admin-panels/SKILL.md) |
| Sourcing images, planning custom artwork or inspecting generated assets | [Visual assets](skills/visual-assets/SKILL.md) |

If a needed guide is unavailable, use the project’s documented requirements. State any material gap. Never claim to have applied guidance you could not read.
