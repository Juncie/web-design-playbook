# Forms and data handling

Follow a submission from the first field to its final destination. For a small edit, check the affected steps. For a new form, cover the full path, including failure and recovery.

## Define success before building

Identify what the person expects, which fields the business actually needs, who can access the data, where it goes and when to delete it. Use the project’s retention policy or flag a missing decision. Avoid collecting information “just in case.”

Name the event that earns a success message. For a quote request, that might be a saved inquiry the team can retrieve. If the only delivery channel is email, an unsent message sitting in browser memory is a failed submission.

## Check the first screen

Open the page as a returning customer. Can you reach **Sign in** without scrolling through a registration form? Place the link near the top, for example just below the single sign-on buttons. Check that keyboard users reach it before the first field and that signing in takes them back to their intended destination.

Read each line alongside the controls. Keep it if it helps someone choose, enter a value, understand a consequence or fix an error. Remove a tagline that delays the first action or a sentence that repeats an obvious choice. Check the result on the smallest supported screen in every supported reading direction.

## Give feedback at the right moment

| Moment | Expected behavior |
| --- | --- |
| First visit | Show persistent labels and useful examples. Use appropriate input types and autocomplete values. Leave untouched fields quiet. |
| Required fields | Pair a consistent visible marker with native required semantics. For “choose at least one,” mark the group and explain the minimum once. Mark conditional fields when they appear. Leave optional choices unmarked. |
| Complete selection | When a date or other complete selection clearly fails a rule, show the specific error beside that field immediately. An earlier blank field must never hide it. |
| Leaving a field | Validate on blur. For a composite control, wait until focus leaves the whole control. |
| Correcting a field | Recheck on input after an error appears. Clear it as soon as the value passes the relevant check. Ignore stale asynchronous results and avoid announcements on every keystroke. |
| Submitting | Validate all fields, including untouched ones. Associate each error with its input. Focus the first invalid field or a linked error summary for a long form. |
| Waiting | Show progress and prevent accidental repeat submissions. Keep the layout stable and announce meaningful status changes. |
| Failure | Explain the next action. Retain safe entries in the current form. Never expose internal errors or persist secrets for convenience. |
| Success | Confirm what happened and what comes next. Clear entries only after the promised action succeeds. |

Prefer native controls, including selects, when they support the task. Test custom dropdowns with keyboard, touch and assistive technology. Check labels, focus, selection, dismissal and error feedback. See [W3C form notifications](https://www.w3.org/WAI/tutorials/forms/notifications/).

## Apply field defaults

### Names

When collecting names, use separate first and last name fields with `given-name` and `family-name` autocomplete. Preserve Unicode, spaces, apostrophes, hyphens and the user’s capitalization. Support [people with a single name](https://www.w3.org/International/questions/qa-personal-names) without inventing a surname.

### Dates and age limits

- Establish the business rule first. Collect a full birth date only when the product needs it. For age limits, agree on the reference time zone, cutoff birthday and leap-day behavior. Use the same calendar rules in the browser and on the server.
- Distinguish a blank field, an impossible date, a future birth date and a valid date that fails the age rule. Reject calendar overflow such as February 30. Some native date controls return an empty value for invalid input. Check the control’s validity on blur and submit before telling someone they left it blank.
- Let people finish typing a date. Validate a complete selection immediately and an unfinished entry when focus leaves the control. Keep the error associated with that field until corrected, even when another field changes. Preserve entered values.
- If the product requires an explicit age declaration, put an unchecked box next to the date. Validate both independently on the server. A tick cannot override an ineligible date, and a birth date alone cannot record an explicit declaration.

### Phone

- Default to US numbers. Format as `(000) 000-0000` while typing. Support paste, autofill, selection, deletion and editing in the middle without moving the caret unexpectedly.
- Accept a complete `+1` number or ten national digits in US mode. Reject extra or missing digits, unsupported text and obvious placeholders such as `(123) 456-7890`. Never silently truncate a paste. Handle extensions separately when needed.
- Use maintained [numbering plan metadata](https://github.com/google/libphonenumber/blob/master/FAQ.md) for the supported regions. Store a canonical E.164 number. For international audiences, adapt the mask and validation to the selected country.
- A plausible number can still be unreachable. Verify control when the workflow relies on it. Avoid blocking legitimate customers solely because their number has a memorable pattern.

### Email

- Validate syntax, trim surrounding whitespace and preserve the submitted local part, including plus tags. Keep provider-specific rewriting out of general forms.
- Check the domain server-side with a bounded DNS lookup. Reject confirmed nonexistent domains and explicit [null MX records](https://www.rfc-editor.org/rfc/rfc7505.html). When MX records are absent, check for the A or AAAA fallback before concluding there is no mail route.
- Treat a timeout as inconclusive. For a lead, preserve the inquiry with a pending check and retry. For account access, keep verification pending. Never describe a temporary lookup failure as a typo.
- DNS cannot establish mailbox ownership. Use a single-use, expiring confirmation link or code before relying on the address for identity. Follow [OWASP email verification guidance](https://cheatsheetseries.owasp.org/cheatsheets/Email_Validation_and_Verification_Cheat_Sheet.html).

## Protect the submission

1. **Validate on the server.** Default to [Zod](https://zod.dev/basics) in TypeScript. Reuse public field rules across client and server. Keep sensitive checks server-side. Bound payload and field sizes, allow only expected fields, check relationships between fields and use only parsed output. See [OWASP input validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html).
2. **Enforce permissions.** Check access to the action and affected records on every request. Derive identity, ownership and privileged values from trusted state. Apply [CSRF protection](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) to cookie-authenticated changes.
3. **Limit abuse before expensive work.** Use server-side limits shared across instances. Combine source limits with quotas appropriate to the action, account or destination. Document thresholds and recovery. Return [HTTP 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429) for throttled HTTP requests and a retry time when known.
4. **Layer spam protection.** For public forms, add a low-friction check such as repeated-message detection. Treat fast completion as a weak signal because autofill can be instant. Escalate to an accessible challenge only when justified, verify it server-side and provide a recovery path. See [OWASP bot management](https://cheatsheetseries.owasp.org/cheatsheets/Bot_Management_and_Anti-Automation_Cheat_Sheet.html).
5. **Protect stored and forwarded data.** Map fields explicitly, use parameterized queries and encode user content for its destination. Keep credentials server-side. Exclude raw submissions, secrets and personal field values from logs, URLs and analytics. Track outcomes with opaque request IDs.

## Make retries safe

For actions that create records, send messages or trigger payments, give each intended submission a unique key. Enforce uniqueness atomically on the server, scoped to the caller and action. Reuse the key for the same retry, reject conflicting payloads and start a new key for a new intent.

If the connection drops after a write, check the existing result before repeating work. Use the provider’s [idempotency support](https://docs.stripe.com/api/idempotent_requests) where available. If delivery is uncertain and the provider cannot deduplicate requests, reconcile the status before resending.

Track delivery separately from storage. If the team can retrieve a saved inquiry but the staff notification fails, confirm receipt to the visitor. Record the failure, retry only the notification with a bounded retry policy and alert the team through a working channel if retries fail.

For confirmations and staff alerts, follow the [transactional email](transactional-email.md) from the form to the recipient’s next action.

## Verify before handoff

Use synthetic data and sandbox destinations. For a new form, test each applicable row and record any gaps.

| Check | Evidence |
| --- | --- |
| Input | Keyboard and phone entry, paste, autofill, blur, correction, untouched submit and an accessible error path work. |
| Returning user | Reach sign-in before the first registration field on a narrow screen. Confirm the original destination survives the switch. |
| Date and age | With earlier fields blank, try today, tomorrow, an impossible day, a valid leap day, the cutoff birthday and one day too young. Correct the date without submitting. Test any required declaration both unchecked and checked, including after single sign-on. |
| Boundaries | Test a single name, a plus-tagged email, a nonexistent domain, a DNS timeout, a placeholder phone and an overlong paste. |
| Server | Automated tests reject invalid, oversized and unauthorized requests independently of the UI. Throttling and spam controls recover correctly. |
| Recovery | Test double submit, a timeout after saving and a downstream failure. Verify one intended record and no duplicate delivery. |
| Outcome | Confirm the expected destination received the correct fields. Inspect logs and analytics for unintended data. Verify the success message matches the result. |
