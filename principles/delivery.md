# Deployment and documentation

## Keep the project independent

Use the existing documentation layout. Update the smallest relevant file when setup, behavior, deployment or a significant decision changes. A new developer should be able to run and maintain the project without this playbook.

- **README** — prerequisites, runtime, package manager, install, local services, seed data, build and test commands verified against the checkout.
- **Environment example** — required variable names, purpose, scope and where authorized developers obtain values. Keep live values out of source, screenshots and chat.
- **Project brief** — audience, goal, design decisions, constraints, integrations, exceptions, evidence and next work. Link to a short decision record for expensive choices, including what would justify revisiting them.
- **Operations** — deployment owner, monitoring, backups, migration sequence, rollback limits and incident contact process.

## Preview the actual release

1. Identify the intended project, branch, revision, deployment target and authorization. Distinguish preview and production. A merge or push can trigger a deployment. Check the connected workflow before acting.
2. Check runtime, lockfile, build root, workspace dependencies and [environment scopes](https://vercel.com/docs/deployments/environments). Use isolated data, sandbox payment credentials and test notification destinations. Keep preview access appropriate to its contents.
3. Run the applicable [verification checks](review.md). On the preview, test deep links, redirects, assets, primary journeys, recovery, metadata and consent. Confirm that client bundles contain no private configuration.
4. Identify the previous working revision and recovery owner. For stored data changes, confirm backups, restoration capability, migration compatibility and a forward recovery path. Rolling back application code alone may leave changed data behind.

## Release and observe

Confirm release authorization and target before promotion. Use the tested artifact where supported. Verify domain, TLS, environment-specific configuration, indexing policy and core journeys with safe checks. Watch errors, latency and business events against the baseline. Keep production data out of test evidence.

If the primary path breaks, stop further rollout, inform the owner and use the authorized recovery plan. Preserve diagnostic evidence without personal data. Recheck the affected path after recovery.

Leave a short handoff with the revision, environment, URL, verified behavior, open risks, monitoring owner and recovery point. Distinguish a successful build from a verified live release.
