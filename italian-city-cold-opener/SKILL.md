---
name: italian-city-cold-opener
description: Use when generating personalized cold email openers based on an Italian city. Triggers when the user has a CSV with a city column and wants a natural "Ho notato che siete a [città]" opening line that references something specific and local.
---

# Italian City Cold Opener

## Overview

Generate a personalized one-liner opening for cold emails based on the recipient's city. The phrase references something concrete and specific about that city (local wine, festival, landmark, food) rather than being generic. Maintains a consistent structure that feels like a genuine personal memory.

## Structure

```
"Ho notato che [avete sede a / lavorate da / siete a] [città], ci sono [passato / stato per X] e mi era piaciut* molto [cosa specifica]"
```

Rules:
- No em dash (—), no period after the city name
- One sentence, no sub-clauses
- `piaciuto` for masculine nouns (vino, centro, mercato) / `piaciuta` for feminine (città, piazza, vista, atmosfera)
- No commas inside the phrase (CSV-safe)
- Vary the opener verb: `avete sede a` / `lavorate da` / `siete a`

## Two-Tier System

| Tier | Cities | Approach |
|------|--------|----------|
| **Big cities** | Milano, Roma, Torino, Napoli, Firenze, Bologna, Venezia, Verona, Bergamo, Brescia, Padova, Genova, Trieste, Treviso, Bolzano | Emotional memory of the city's energy/atmosphere — 3 variants rotating |
| **Small cities** | All others | Reference a specific local fact: wine DOC, festival, landmark, typical product — 2 variants rotating |

## Small City Research Pattern

When writing for a new small city, search for:
- Local DOC/DOCG wine or food product
- Most famous festival or historical event
- One specific landmark not known nationally

Example search: `[città] vino tipico sagra prodotto locale cosa è famosa`

Then write: `ci sono passato e mi era piaciut* molto [the specific thing]`

**Good:** `ci sono passato e mi era piaciuto molto assaggiare il torrone direttamente lì`
**Bad:** `ci sono passato e mi era piaciuta molto la città` (too generic)

## CSV Integration

```python
import csv, random

varianti_citta = {
    "Milano": [
        "Ho notato che avete sede a Milano, ci sono stato per una fiera e mi era piaciuta molto l'energia che aveva già alle sette di mattina",
        "Ho notato che lavorate da Milano, ci sono passato per lavoro e mi era piaciuto molto girare per Brera con del tempo libero",
        "Ho notato che siete a Milano, ci sono stato a febbraio e mi era piaciuta molto quella sensazione di città che non si ferma mai",
    ],
    # ... other cities
}

varianti_generiche = [
    "Ho notato che lavorate da {città}, ci sono passato tempo fa e mi era piaciuta molto la città",
    "Ho notato che avete sede a {città}, ci sono stato e mi era piaciuta molto l'atmosfera che aveva",
    # ...
]

random.seed(42)  # fixed seed = same variant per lead across runs
last_testo = None

for row in rows[1:]:
    city = row[city_col]
    pool = varianti_citta.get(city, varianti_generiche)
    available = [v for v in pool if v != last_testo]  # no consecutive repeat
    testo = random.choice(available).replace("{città}", city)
    last_testo = testo
```

## Cities Covered (66)

Big cities: Milano, Roma, Torino, Napoli, Firenze, Bologna, Venezia, Verona, Bergamo, Brescia, Padova, Genova, Trieste, Treviso, Bolzano

Small cities with specific phrases: Asti (Palio + spumante), Arezzo (Fiera Antiquaria + orafi), Ancona (cattedrale sul promontorio + brodetto), Bari (orecchiette + San Nicola), Barletta (Colosso + Disfida), Benevento (Strega + Arco di Traiano), Bordighera (Riviera + palme), Borgo A Mozzano (Ponte del Diavolo), Cagliari (Castello + fenicotteri), Castiglione delle Stiviere (Croce Rossa + Solferino), Catania (Etna + pescheria), Cento (Guercino + carnevale), Cherasco (chiocciole + borghi), Cisternino (fornelli pronti + Valle d'Itria), Cittadella (mura medievali), Collecchio (Food Valley), Como (lago + seta), Conegliano (Prosecco Superiore DOCG), Cremona (liuterie + torrone), Darfo Boario Terme (terme + incisioni rupestri UNESCO), Faenza (maiolica), Fara Gera d'Adda (Parco Adda Nord), Feltre (Palio + Dolomiti), Fiorano Modenese (pista Ferrari), Foligno (Giostra della Quintana), Garda (lago + Bardolino), Greve In Chianti (Chianti DOC), Grezzana (Valpolicella + Amarone), Iseo (Monte Isola + Franciacorta), Lecce (barocco leccese), Marostica (partita a scacchi), Modena (aceto balsamico + Motor Valley), Mondovì (mongolfiere), Montepulciano (Vino Nobile DOCG), Monza (Autodromo + Villa Reale), Morbegno (bresaola + Valtellina), Ostuni (città bianca + Valle d'Itria), Parma (prosciutto + eleganza), Piacenza (Coppa Piacentina + piazza Cavalli), Pisa (lungarno + università), Polignano A Mare (falesie + grotte), Ravenna (mosaici UNESCO), Reggio Emilia (Parmigiano + tricolore), Rimini (fuori stagione + Arco di Augusto), Sanremo (mercato fiori + festival), Siena (Palio + piazza del Campo), Senigallia (spiaggia di velluto), Trento (Castello del Buonconsiglio + Trento DOC), Varese (Sacro Monte + laghi), Vicenza (Villa Rotonda + Palladio), Vigevano (piazza Ducale + Leonardo)

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using em dash or period after city | Remove both — one flowing sentence only |
| Generic ending for small city | Research one specific local fact first |
| Same variant for consecutive leads | Filter out `last_testo` before random.choice |
| Wrong gender agreement | Check the noun: piazza/città/vista = piaciuta / vino/centro/mercato = piaciuto |
