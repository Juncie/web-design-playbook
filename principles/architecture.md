# Architecture and coding standards

## Choose the stack last

Read the project brief and inspect existing code first. Check publishing frequency, editor needs, signed-in workflows, integrations, traffic, data residency, offline use, team skills and operating costs. Recommend one approach. Explain the constraint behind each departure and its ongoing cost. Keep existing working architecture unless the task justifies migration.

For new projects, start the recommendation here.

| Decision | Default | Reconsider when |
| --- | --- | --- |
| Web application | [TanStack Start with React](https://tanstack.com/start/latest/docs/framework/react/overview) | An existing Next.js app, essential SDK or hosting constraint favors another framework |
| Workspace | [Turborepo](https://turborepo.com/docs/crafting-your-repository/structuring-a-repository) with apps and shared packages | A small standalone deliverable has no shared code or second app planned |
| Persistent data | [Drizzle ORM and Supabase Postgres](https://supabase.com/docs/guides/database/drizzle) | A static site has no durable application data or a client already owns the system of record |
| Hosting | [Vercel](https://vercel.com/docs/deployments/environments) | Long-running jobs, private networking, regional constraints or measured cost require another service |

Surface missing integrations from the workflow. A venue taking deposits needs a reliable reservation and payment handoff. Check whether the existing booking provider already covers both before proposing a custom database. Verify current SDK, runtime and pricing assumptions with primary sources. Ask before creating paid resources.

## Keep boundaries clear

- Trace the closest working route through UI, validation, server, persistence and tests. Search for a shared solution and its callers before writing another helper.
- Keep route-specific code with the feature. Extract a shared module when consumers share behavior and should change together. Leave unrelated components separate even if they look alike today.
- In a monorepo, keep deployables under `apps/` and genuine shared contracts, UI or database code under `packages/`. Define public exports. Keep database clients, secrets and privileged operations out of browser bundles.
- Prefer strict types, explicit inputs and parsed external data. Use one owner for each piece of state. Represent loading, empty, stale, error and recovery deliberately. Avoid duplicated caches and speculative abstractions.
- Scope reads and writes to the caller and tenant. For exposed Supabase tables, verify [row level security](https://supabase.com/docs/guides/database/postgres/row-level-security) and policies. Check the actual database role used by Drizzle. Privileged connections can bypass policies.
- Commit reviewable migrations with compatibility and recovery steps. Keep previews away from live data. Avoid schema changes as a side effect of starting the app.

## Reuse visual decisions

| Repetition you find | Preferred home |
| --- | --- |
| Shared color, spacing, type scale or easing | Semantic tokens in the existing theme or CSS custom properties |
| A repeated interaction with focus, disabled and loading states | An accessible component with a small typed API |
| Layout that changes with available space | Grid, flexbox, logical properties and container queries where supported |
| A one-off arrangement | Local CSS or a short utility list close to the markup |

With Tailwind, inspect theme tokens and existing variants before adding arbitrary values. Consolidate repeated combinations that express the same design decision. Avoid a component with a boolean for every page. Use CSS for layout before reaching for resize listeners.

## Finish the change

Use the existing package manager, lockfile and scripts. Run affected type, lint, test and production build checks. When changing a shared package, include its consumers. Inspect the diff for duplicated code, unreachable branches, dead styles, unrelated formatting and new dependencies. Record why any new dependency earns its cost.
