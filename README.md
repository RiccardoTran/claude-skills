# Claude Skills — RiccardoTran

A collection of personal skills for [Claude Code](https://claude.ai/code) that extend Claude's capabilities for sales, research, and outreach workflows.

## Installation

```bash
/plugin marketplace add RiccardoTran/claude-skills
```

---

## Skills

### `prospect-research-brief`

Researches a person and company to produce a structured client brief ready for cold email personalization.

**Triggers automatically when you say things like:**
- "Cerca informazioni su [Nome] di [Azienda] per una mail a freddo"
- "Cosa sai di [Azienda]?"
- "Preparami un brief su questo prospect"

**What it produces:**

```
## Company — Profilo azienda
Chi sono / Numeri / Espansione recente

## Person — Chi è
Ruolo confermato / Note su ambiguità

## Spunti per la mail a freddo
Hook 1 / Hook 2 / Hook 3
```

**How it works:**

Runs 3–4 parallel web searches across signal types (identity, financials, news/M&A, product), then filters down to the 2–3 most actionable hooks — not a data dump, but intelligence you can use in the first line of an email.

**Hook quality standard:**

| Good hook | Bad hook |
|-----------|----------|
| "Ho visto che avete acquisito Mozzo Prefabbricati puntando ai 60M entro il 2026" | "Ho visto che siete leader nel settore" |
| References a named event, number, or decision | Generic compliment |
| Recent (last 12–24 months) | Static company description |

---

## Contributing

Found a bug or want to improve a skill? Open an issue or PR.

## License

MIT
