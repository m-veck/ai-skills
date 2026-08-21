# ai-skills

Herbruikbare werkwijzen voor AI-agents. Eén map per skill, met een instructiebestand voor de agent
en een leesbestand voor mensen.

> [!WARNING]
> **Deze repo is publiek.** Alles wat hier binnenkomt is voor iedereen te lezen, blijft in de
> geschiedenis staan ook nadat je het verwijdert, en wordt door zoekmachines en scrapers opgepikt.
> Hier horen alleen **werkwijzen** in. Geen sleutels, geen wachtwoorden, geen `.env`, geen
> klantgegevens, geen projectcode, geen database-id's, geen interne URL's, geen namen van mensen.
> Twijfel je? Dan hoort het er niet in.

## De mappenregel

Een `SKILL.md` staat **nooit** los in de wortel en nooit één map diep. Er zitten altijd minstens
twee mappen boven: eerst het **domein**, dan het **onderwerp**, dan pas de skill zelf.

```
<domein>/<onderwerp>/<skill>/SKILL.md
                            /README.md
```

Zo ziet dat er in de praktijk uit:

```
ai-skills/
├── README.md              <- dit bestand
├── CLAUDE.md              <- de regels, voor de agent
└── productiviteit/
    └── testen/
        └── doorlichten/
            ├── SKILL.md   <- voor de agent
            └── README.md  <- voor mensen, met diagram
```

Domein en onderwerp zijn gewone woorden, kleine letters, streepjes in plaats van spaties. Bestaat
het domein of het onderwerp nog niet, maak het dan aan. Bestaat er al iets dat er dicht tegenaan
zit, gebruik dat: twee mappen die hetzelfde betekenen zijn erger dan één map die niet perfect past.

## Twee bestanden per skill

| Bestand | Voor wie | Wat erin staat |
|---|---|---|
| `SKILL.md` | de agent | De volledige werkwijze. Frontmatter met `name` en `description`. Mag lang zijn. |
| `README.md` | mensen | Wat het doet en hoe het loopt, met een mermaid-diagram. Zo kort mogelijk. |

Die README is er zodat je op GitHub in twintig seconden ziet wat een skill doet, zonder de
instructies voor de agent te hoeven lezen.

## Een skill gebruiken

Kopieer de map naar de skills-map van je project of van je gebruiker:

```
<project>/.claude/skills/<skill>/SKILL.md      # alleen dit project
~/.claude/skills/<skill>/SKILL.md              # overal op deze machine
```

De `README.md` hoef je daar niet bij: die is voor deze repo, niet voor de agent. Claude Code leest
de skills bij het opstarten in, dus herstart na het toevoegen.

## Skills

| Skill | Waarvoor |
|---|---|
| [productiviteit/testen/doorlichten](productiviteit/testen/doorlichten/) | Een stuk app veld voor veld nalopen op misbruikpaden, vergissingen en gemak, en repareren wat er niet klopt. |
