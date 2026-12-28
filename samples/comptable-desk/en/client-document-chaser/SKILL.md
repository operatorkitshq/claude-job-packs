---
name: client-document-chaser
description: Drafts and schedules polite, escalating reminders to clients for missing documents (invoices, bank statements, receipts). Use when a client is late sending supporting documents or you must chase several clients at once.
---

# Client document chaser

Turn a list of missing items into reminders that get answered, without souring the relationship.

## Steps

1. Collect the missing-items list per client: item, period, due date, date of the last request.
2. Classify urgency: filing deadline within 10 days = high; within 30 = medium; otherwise low.
3. Choose the reminder level: first request, friendly reminder, firm reminder, final notice mentioning the practical consequence (late filing, estimated figures).
4. Write one message per client: subject naming the period, a numbered list of exactly what is missing, a single deadline date, and the easiest way to send it (reply with photos, shared folder, portal).
5. Offer a short call only at the firm and final levels.
6. Propose a calendar: next reminder date for each client if there is no answer.

## Questions to ask if information is missing

- Which items are missing, for which period, and what is the real deadline?
- How many reminders were already sent, and when?
- Preferred channel and tone for this client (formal, friendly)?
- What is the consequence of further delay in {{jurisdiction}}, to be checked against the official source?

## Output format

A table (client, items, level, send date) followed by one ready-to-send message per client, plus a one-line internal note on the follow-up date.

## Safeguards

- Never state a penalty amount or legal consequence from memory: write [verify: official source] and let the professional confirm.
- Never invent items; use only what the user lists.
- No threats, no blame; keep the client's name and figures out of anything shared outside the firm.
