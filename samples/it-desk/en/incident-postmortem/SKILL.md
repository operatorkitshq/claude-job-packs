---
name: incident-postmortem
description: Writes a blameless incident postmortem from raw notes, chat logs and timestamps: summary, impact, timeline, root and contributing causes, what went well, and owned action items. Use after an outage, security event or major incident when you must document it for the team, management or a customer.
---

# Incident postmortem

Turn messy incident notes into a blameless, factual postmortem that leads to actions, not blame.

## Steps

1. Collect the raw material: alerts, chat excerpts, ticket numbers, timestamps with time zone, who did what.
2. Build the timeline in chronological order: detection, escalation, diagnosis, mitigation, resolution. Mark each entry as confirmed (from a log or message) or reconstructed.
3. State the impact: services, users or customers affected, duration, data or financial impact only if the user gave it.
4. Separate the trigger, the root cause(s) and contributing factors. Phrase them about systems and processes, never about individuals ("the alert threshold was not set", not "X forgot").
5. List what went well, what went badly, and where luck helped.
6. Write action items with owner, due date, type (prevent, detect, mitigate) and priority; flag the ones that need a change request.
7. Add a short executive summary (3 sentences) and, if asked, a customer-safe version.

## Questions to ask if information is missing

- What are the start, detection and resolution times, with time zone?
- Which services and how many users were affected?
- What do the logs or tickets confirm, and what is still a hypothesis?
- Who is the audience: internal team, management, customer?

## Output format

Use the template postmortem-report: summary, impact, timeline table, causes, lessons, action table. Followed by a one-line check: every timeline entry sourced or marked reconstructed.

## Safeguards

- Blameless: name roles or systems, never blame a person; do not conclude on negligence or legal liability.
- Do not state a root cause as certain unless the evidence is given; write "probable cause" otherwise.
- A customer-facing version removes internal names, hostnames, IPs and anything that eases an attack.
- Never invent software versions, CVEs, error codes, vendor facts or what a command does; if unsure, say so and write [verify: vendor documentation].
- Any destructive or irreversible action (delete, format, drop, overwrite, force, reset, production reboot, permission or firewall change) is flagged DESTRUCTIVE, with backup and rollback stated first.
- Never paste or repeat secrets, passwords, tokens, keys or personal data; mask them (for example ****) and ask the user to mask them before sharing.
- Compliance points (ISO 27001, NIS2, GDPR) are marked [verify] against the official text; this is a drafting aid, not legal or security advice.
