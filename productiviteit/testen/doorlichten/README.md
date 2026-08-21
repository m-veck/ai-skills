# Doorlichten

Een stuk app veld voor veld nalopen in de draaiende applicatie, en repareren wat er niet klopt.

**Jij zegt wát er nagelopen wordt.** De werkwijze blijft hetzelfde, of het nu aanmelden, betalen of
een beheerpaneel is.

## Drie vragen, bij elk veld en elke knop

| | |
|---|---|
| **Misbruik** | Hoe komt iemand hier binnen die dat niet hoort? |
| **Vergissing** | Waar loopt een gewone gebruiker vast zonder te snappen waarom? |
| **Gemak** | Kan het veld zelf oplossen wat de gebruiker fout doet? |

## Hoe het loopt

```mermaid
flowchart TD
    S(["Jij: loop dit eens goed na"])
    A["1 · Afbakenen<br/>welke stromen en ingangen"]
    P["2 · Plan voorleggen"]
    B["3 · Uitvoeren<br/>echte browser, vooral de fóúte routes"]
    C{"Iets raars?"}
    D["4 · Controleren<br/>meten in de database"]
    R["5 · Fixen<br/>klein houden"]
    E["6 · Rapport"]
    F(["Was / is / waarom"])

    S --> A --> P --> B --> C
    C -- "nee, alles gehad" --> E
    C -- "ja" --> D
    D -- "vals alarm" --> B
    D -- "echt" --> R
    R --> B
    E --> F

    style A fill:#e8e9f6,stroke:#454ba0,color:#1b1d40
    style D fill:#fde8dc,stroke:#c64e0e,color:#3a1a08
    style F fill:#e0f0ea,stroke:#0f6f55,color:#0b2a22
```

Stap 4 is waar het om draait. Code lezen geeft net zo vaak een vals alarm als een gemiste fout.
Uit één ronde, twee keer dezelfde les:

- "E-mailvelden trimmen hun spaties niet." **Niet waar**, de browser doet dat zelf.
- Een schermvullende melding legde nooit vast dat hij getoond was. Die regel las als correcte code.
  **Wel waar**, alleen zichtbaar in de database.

## Wat eruit komt

Reparaties met de reden erbij, vastgelegde wijzigingen aan de database, open besluiten met opties,
en een overzicht met per aanpassing **was / is / waarom**.

Er wordt op echte data getest, dus: backup vooraf, niets onomkeerbaars op echte accounts, testdata
weer opruimen.

De volledige werkwijze staat in [SKILL.md](SKILL.md). Dat is voor de agent; dit is voor jou.
