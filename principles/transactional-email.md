# Transactional email

A customer can keep a booking even if the confirmation email fails. Someone waiting for a password reset link may be locked out. Decide what the person can finish without the message and how they’ll recover if it never arrives.

## Write for each side of the request

The person at the keyboard and the person who owns the inbox may be different. Read the email on its own. Would someone who never visited the site understand why it arrived and what to do?

### Example from a fictional repair shop

| Where | Copy |
| --- | --- |
| Request screen | If this address has a shop account, we’ll email a password reset link. |
| Subject | Reset your Maple Street Repairs password |
| Preview | The link expires in 20 minutes. |
| Message | We received a request to reset your Maple Street Repairs password. The link expires in 20 minutes. If you didn’t request this, you can ignore this email. The request alone won’t change your password. |
| Email action | Choose a new password |
| Destination | Choose a new password · Save password |
| Expired link | This link has expired. Request a new link. |
| After saving | Your password has changed. Sign in with your new password. |

Match the time to the actual expiry. If a change already happened, give anyone who didn’t authorize it a trusted recovery route. Keep private details out of subjects, previews and lock screen notifications.

## Protect the recipient

- Keep public [reset responses](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) consistent in wording, status and timing whether the account exists or not. Send recovery links only to a verified address on the account. Limit requests and resends by source and destination.
- Build absolute HTTPS links from the approved domain for the environment. Bind single-use tokens to the intended account and action. Check expiry and permissions on the server. Keep [GET requests safe](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.1) so an automatic link preview can’t consume a token or change an account.
- If mail is missing, let people correct a typo or request another message. Explain which link still works. Offer help if they’ve lost access to the inbox.

## Make the message recognizable

Use a familiar sender name, an [authenticated domain](https://support.google.com/a/answer/81126?hl=en) and a monitored reply address or clear support route. Carry the brand into a simple HTML layout with live text and one prominent action when needed. Give the plain text version the same instructions, deadline and destination. Keep the sender and action recognizable with images off. Keep promotions separate.

## Handle delivery failures

Keep a confirmed booking visible with its reference. [Retry only the email](forms.md#make-retries-safe) on temporary failures, with a limit and the same idempotency key. Check the provider’s records after a timeout to avoid duplicate messages. A deliberate resend is a new request. Log opaque IDs, attempts and outcomes. Exclude addresses, message bodies, codes and private links from logs and analytics.

## Verify before handoff

| Check | Evidence |
| --- | --- |
| Isolated tests | Capture synthetic messages locally. Check the recipient, both versions, locale and links. Exercise a resend, a used or expired link, a timeout and a permanent rejection. Reopen the confirmation page and check that it sends no duplicate. |
| Real delivery | With authorization, send through the configured provider to a controlled test inbox. Check the sender, reply route and folder. Follow the link on another device and finish the task. |
| Real clients | On a small phone and desktop, check dark mode, blocked images, text enlargement and tap targets. Test long translations and right-to-left reading order where supported. |

Report the furthest step you verified. The app can acknowledge a request before the email job runs. The provider can accept a message and later report a bounce. A [delivery event](https://postmarkapp.com/support/article/1267-why-didn-t-this-recipient-receive-my-message) means the receiving server accepted the message. It could still land in spam. Check inbox placement directly and confirm completion in the app.
