---
name: whatsapp-campaign
description: Run consent-based WhatsApp campaign sessions with contact synchronization, reply and opt-out checks, rate limits, status updates, and reporting. Use when preparing or sending a campaign batch.
---

# WhatsApp Campaign

Read the project's campaign instructions for its contact schema, sending script, configured business hours, and rate limits. Confirm the contact source and consent status before preparing a send.

## New message template

1. Save the draft in the project's template store. Generate natural variants that preserve the offer while changing phrasing, greeting, and punctuation. Use a name placeholder only when the project supports it; provide a clean fallback for missing names. Avoid gender assumptions, invisible characters, and more than one link.
2. Show the variants to the user. Mark them approved only after explicit approval.
3. Send one test message to a number the user designates. Verify rendering and link behavior before any customer send.
4. Obtain explicit approval for the final template, recipients, and send window before sending to customers.

## Daily session

1. Read the sending report, remaining daily allowance, and any stop flag. If stopped, request a new instruction before proceeding.
2. Check local business hours, synchronize contact status, and process replies and opt-outs before choosing recipients.
3. Send only eligible contacts in a batch within the configured limit. Keep the project's delays and warm-up limits. Track each attempted send and its result.
4. On platform warnings, repeated failures, or an unusual rate of invalid numbers, stop and inspect the latest logs or screenshots. Report the issue; do not retry automatically. On a recoverable sheet-sync error, reconcile the state before resuming.
5. Report sent, skipped, failed, reply, and opt-out counts. Preserve the send state for the next session.

## Guardrails

- Never resend to contacts marked sent, uncertain-send, or opted out. Do not erase state to force a retry.
- Never raise limits or reduce delays without user approval. Stop promptly when the user asks.
- Honor opt-outs immediately and follow applicable messaging and consent rules.
- Turkish-market note: where applicable, check İYS consent and withdrawal records before sending; treat "HAYIR" as an opt-out.
