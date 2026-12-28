# Claude Job Packs: free sample skills

Ready-made Claude skills for professionals, in English and French. This repository holds **one free skill from each pack** so you can try the method before buying.

**Full packs, pricing and details:** https://operatorkitshq.github.io/claude-job-packs/ · [Version française](https://operatorkitshq.github.io/claude-job-packs/fr/)

| Pack | For | Free sample here | Full pack |
|---|---|---|---|
| **Accountant Desk** | Accountants | [`client-document-chaser`](samples/comptable-desk/en/client-document-chaser/SKILL.md) | [49 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-accountants/) |
| **Property Agent Desk** | Real estate agents | [`listing-writer`](samples/immo-desk/en/listing-writer/SKILL.md) | [39 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-real-estate-agents/) |
| **Counsel Desk** | Lawyers, in-house counsel | [`fact-chronology`](samples/juriste-desk/en/fact-chronology/SKILL.md) | [59 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-lawyers/) |
| **Merchant Desk** | Online stores | [`review-responder`](samples/ecommerce-desk/en/review-responder/SKILL.md) | [39 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-online-stores/) |
| **Banker Desk** | Bank and credit-union staff | [`client-meeting-prep`](samples/bank-desk/en/client-meeting-prep/SKILL.md) | [59 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-bankers/) |
| **IT Ops Desk** | IT teams, MSPs | [`incident-postmortem`](samples/it-desk/en/incident-postmortem/SKILL.md) | [49 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-it-teams/) |
| **Engineer Desk** | Engineering teams | [`meeting-minutes-actions`](samples/engineer-desk/en/meeting-minutes-actions/SKILL.md) | [49 €, 10 skills](https://operatorkitshq.github.io/claude-job-packs/claude-for-engineers/) |

## Install a free sample

**Claude app (claude.ai, desktop):** Settings → Capabilities → Skills → *Upload skill*, then pick the zip from `samples/<pack>/<lang>/`.

**Claude Code:**
```
git clone https://github.com/operatorkitshq/claude-job-packs
cp -R claude-job-packs/samples/<pack>/en/<skill> ~/.claude/skills/
```

Then just ask Claude in plain words: it picks the skill by itself.

## What every skill does
- asks for what is missing in one message,
- follows the steps a professional would, in a fixed output format,
- never invents figures, references or legal points, and flags what you must check.

*Drafting aid, not professional advice: you review and decide. Independent product, not affiliated with Anthropic. Samples are MIT licensed; full packs are sold under their own licence.*
