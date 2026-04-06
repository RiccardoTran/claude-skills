---
name: prospect-research-brief
description: Use when researching a person and/or company to prepare a cold email, sales brief, or outreach context. Triggers when the user provides a name, company, or LinkedIn URL and wants intelligence to personalize outreach.
---

# Prospect Research Brief

## Overview

Produce a structured client brief by running parallel web searches across multiple signal types (identity, financials, news, strategy), then synthesizing findings into actionable hooks for outreach. The goal is not to summarize everything found — it is to surface the 2–3 most relevant hooks that make a cold email feel informed and timely.

## When to Use

- User gives a person name + company name and wants to write a cold email
- User wants to research a prospect before a call or meeting
- User asks "what do I know about X?" in a sales/outreach context

**Not for:** academic research, due diligence, background checks.

## Research Process

Run these searches **in parallel** (not sequentially):

| Search | Goal |
|--------|------|
| `[Name] [Company]` | Confirm role, LinkedIn profile |
| `[Company] azienda settore` | Business registry, ATECO, revenue, headcount |
| `[Company] notizie acquisizioni crescita` | Recent news, M&A, strategy moves |
| `[Company] sito ufficiale prodotti servizi` | What they actually sell / do |

Use **at least 3 parallel searches** to build signal redundancy. If results are thin, add a 4th targeted search (e.g. awards, press releases, investor info).

## Brief Structure

Output the brief in this exact structure:

```
## [Company Name] — Profilo azienda

**Chi sono:** [sector, positioning, core business in 2–3 lines]
**Numeri:** [revenue, employees, founding year — from official sources]
**Espansione recente:** [acquisitions, new markets, growth signals — these are the main hooks]

---

## [Person Name] — Chi è

- **Ruolo:** [title, confirmed from LinkedIn or press]
- **Note:** [ambiguities, multiple profiles, family members with same name]

---

## Spunti per la mail a freddo

1. **[Hook label]**: "[Quote-ready sentence referencing a specific company event]"
2. **[Hook label]**: [Why this hook is relevant to the outreach]
3. **[Hook label]**: [Size/stage signal that contextualizes the offer]
```

## Hook Quality Rules

A good hook is:
- **Specific**: references a named event, date, number, or decision — not a generic compliment
- **Timely**: recent news (last 12–24 months) beats static facts
- **Bridgeable**: connects to what you're selling without stating it directly

A bad hook is:
- "Ho visto che siete un'azienda leader nel settore" (generic)
- "Complimenti per la crescita" (empty)
- Anything the prospect could have written themselves

## Sources Section

Always include a **Sources** section at the bottom with markdown links to all relevant pages consulted. This lets the user verify and follow up.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Running searches sequentially | Run 3–4 in parallel to save time |
| Listing all facts found | Surface only the 2–3 highest-leverage hooks |
| Using revenue data without source | Always cite ufficiocamerale, fatturatoitalia, or official reports |
| Ignoring news/M&A signals | These are the best hooks — always search for them explicitly |
| Missing role ambiguity | Flag if multiple LinkedIn profiles exist for the same name |

## Closing Move

End the brief with:

> "Dimmi qual è il tuo prodotto/servizio e posso aiutarti a scrivere la mail direttamente."

This converts research into drafting momentum.
