# Project kickoff

Run this as a conversation in the current chat. Read the brief, supplied files and existing answers first. Skip settled decisions. Ask one short question at a time or group tightly related choices. Wait for the answer before asking the next dependent question. Avoid pasting the questionnaire into chat.

## Opening

When the user has given no brief, start here.

> What are we building, who is it for and what should someone be able to do? A sentence is enough. Choose **Autopilot** for my recommended defaults or **Guided** to decide together.

If the goal is already clear, summarize it in a sentence and start at the first consequential gap. Offer Autopilot as the short path. A user can switch modes at any time. Use the scope they gave it. After three requests for input, offer it if still helpful.

- **Guided** — recommend a choice first, explain the tradeoff in plain language and invite a custom answer. Adapt the depth to the user's experience.
- **Autopilot** — collect the minimum facts needed to avoid guessing about the audience, offer or constraints. Propose one coherent direction. Decide reversible details, label assumptions and ask only about consequential uncertainty or required permissions.

## Work through the decisions in order

| Stage | Find out | Example recommendation |
| --- | --- | --- |
| Outcome | Audience, entry point, problem, next action, success measure | “For urgent calls, I’d put the phone action in the first view. We can measure completed calls if the provider supports that.” |
| Scope | Critical journey, pages, return visits, roles, languages and exclusions | “Start with booking and rescheduling. A customer account adds friction unless people need ongoing access.” |
| Voice and evidence | How the brand sounds, real proof, objections and prohibited claims | “Use a calm, direct voice. Show a real repair and describe what the estimate covers.” |
| Visual direction | References, shared patterns, disliked conventions, tone, movement and preferred tools | “Both references use one oversized subject. I’d test that with your product and quieter supporting type.” |
| Assets and content | Available work, usage rights, missing graphics, copy owner and update frequency | “Prototype the hardest illustration in Figma before commissioning the whole set.” |
| Constraints | Deadline, budget, accessibility, devices, privacy, search, analytics, existing systems and handoff | “Keep the current booking service if it supports the whole visit. Confirm who owns reminders and cancellations.” |
| Stack, last | Mandatory tools, integrations the journey implies, compatibility and operating cost | “Your booking provider already stores appointments. I’d keep it as the source of truth and avoid a second calendar.” |

Show [visual references](../principles/art-direction.md#show-the-direction-before-investing-in-it) before substantial creative work. When the user struggles to describe a style, compare two specific images and ask which detail to keep. Respect constraints supplied early, even while deferring the [stack recommendation](../principles/architecture.md#choose-the-stack-last).

## Close the walkthrough

Return a short brief using the [project template](project-template.md). Separate decisions, provisional assumptions and blockers. Offer the smallest useful next step with an estimate that includes errors and tests. If the user requested planning only, stop at the brief. If implementation is authorized, continue within scope.

Save only project decisions in the target project's existing documentation when edits are authorized. Never overwrite an existing brief or commit private discovery notes to the playbook. On resuming, check what changed and continue from the recorded next step.
