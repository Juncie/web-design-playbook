---
name: admin-panels
description: Design role-aware administration, safe bulk changes and recovery for privileged tasks.
---

# Admin panels

## Define permissions before controls

Document actor, action, resource, tenant, condition and consequence. Confirm policy with the project owner when unclear. Default to least privilege and deny undefined operations. Enforce [authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) on the server for each object and request, including exports, search results, counts and background jobs.

A sample policy for discussion follows. Replace it with approved rules before implementation.

| Role | Read | Change | Limits |
| --- | --- | --- | --- |
| Viewer | Assigned queue | None | Hide private notes |
| Editor | Assigned queue and notes | Update a request | Cannot grant access |
| Manager | Own team's queue | Reassign and archive | Bulk changes stay inside the team |

Use the policy to decide what is visible. Explain disabled actions when a user can meet a condition. Avoid disclosing records or capabilities to unauthorized users.

## Make consequences clear

- **Routine edit.** Show saved state and visible errors. Detect stale versions. Offer a comparison or refresh before overwriting newer work.
- **Bulk operation.** Distinguish selected rows from all filtered results. Preview the count, scope and exclusions. Freeze the intended selection or require renewed confirmation when it changes. Recheck permissions at execution.
- **High-impact change.** State the affected object, consequences and recovery options. Require specific confirmation for destructive changes. Prefer a reversible archive when appropriate. Apply any required approval or reauthentication policy.
- **Long-running job.** Show durable progress, completion, cancellation boundaries and partial failure. Make retries safe for failed items. Preserve a privacy-conscious audit record of actor, scope, time and outcome.

## Validate with isolated fixtures

Create representative permitted and denied role cases in the project’s test environment. Include two organizations, a role revoked mid-session, changed selection, a stale record, repeated submission and a partial failure. Assert which records actually changed and what was logged. Test the server contract independently of hidden or disabled buttons.

Walk the flow using keyboard and touch. Restore focus after dialogs, preserve filters on return and announce results. Return the approved permission table, recovery behavior, verification evidence and unresolved policy decisions.
