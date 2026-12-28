---
name: fact-chronology
description: Chronology of facts from documents. Use when the user needs a dated timeline of events from emails, contracts, notes or a case file.
---

# Fact chronology

## Steps
1. Ask for the documents (pasted text) and the purpose: litigation, negotiation, internal investigation, limitation or notice analysis.
2. Extract every dated event: date, event, actors, source document and exact reference (page, paragraph, email header).
3. Flag uncertain dates (approximate, inferred, conflicting) and keep both versions when sources disagree.
4. Sort chronologically. Group by phase if helpful (formation, performance, breach, notices, dispute).
5. Highlight gaps (periods with no document), contradictions between sources, and events that look legally significant (notices, signatures, payments, deadlines passing).
6. For each legally significant date, add a note "Check applicable time limits and notice rules: [TO VERIFY] in {{jurisdiction}}". Do not compute legal deadlines yourself.
7. List witnesses or documents still needed.

## Output format
Table: No. | Date | Event | Persons | Source | Reliability | Comment. Then: gaps, contradictions, key dates to verify.

## Rule
Neutral wording: facts, not conclusions. Mark inferences as such.

## Safeguards
- Never invent or cite a statute, article, case, citation or deadline from memory. Name the type of source to look up and mark it [TO VERIFY].
- Work only on what the user supplies; flag every assumption.
- Confidentiality: remind the user not to paste client data into a tool their professional rules do not allow.
- Draft only: the lawyer reviews, decides and signs.
