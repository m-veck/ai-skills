# CLAUDE.md - regels voor deze repo

Deze repo bevat **alleen herbruikbare werkwijzen voor AI-agents**. Niets anders.

## 1. Deze repo is publiek. Lees dit voor je iets toevoegt.

Alles wat je hier commit is voor iedereen leesbaar, staat binnen enkele minuten in caches en
scrapers, en **blijft in de git-geschiedenis staan ook nadat het verwijderd is**. Een fout hier is
niet terug te draaien door het bestand weg te halen.

**Nooit in deze repo, ook niet in een voorbeeld, ook niet "even tijdelijk":**

- sleutels, tokens, wachtwoorden, connection strings, `.env`-bestanden
- id's van echte projecten, databases, buckets of organisaties
- interne of niet-publieke URL's, dashboards, ticketnummers
- klantgegevens, gebruikersgegevens, echte e-mailadressen, echte namen van mensen
- code uit een project, schema's, migraties, logs, database-dumps
- screenshots met daarop persoonsgegevens of niet-publieke schermen
- bedrijfsgevoelige afspraken, prijzen, contracten, roadmaps

Heb je een voorbeeld nodig, verzin dan een neutraal voorbeeld. Twijfel je of iets erin mag, dan
mag het er niet in: vraag het eerst.

Vind je iets dat er niet hoort en is het al gepusht, meld het dan meteen. Het bestand weghalen is
niet genoeg; die sleutel moet ingetrokken worden.

## 2. Elke skill werkt buiten het project waar hij vandaan komt

Een skill die alleen werkt in één repo hoort in die repo, niet hier. Schrijf de werkwijze op zo
dat iemand anders er iets aan heeft:

- Beschrijf **wat** een stap doet, niet welk commando dat in jouw project heet. Dus "draai de
  typecheck en de tests van het project", niet een letterlijk script uit één `package.json`.
- Noem geen bestandspaden uit een specifiek project.
- Concrete voorbeelden mogen wél, en maken een skill juist bruikbaar. Haal alleen weg wat het
  project of de persoon aanwijst.
- Gereedschap noemen (Postgres, Playwright, een MCP-server) mag, met de voorwaarde erbij:
  "als het project X gebruikt".

## 3. Mappenstructuur: minstens twee mappen boven een skill

```
<domein>/<onderwerp>/<skill>/SKILL.md
```

Een `SKILL.md` in de wortel of één map diep is fout. Domein en onderwerp zijn kleine letters met
streepjes. Bestaat er al een map die er dicht tegenaan zit, gebruik die dan: twee mappen die
hetzelfde betekenen zijn erger dan één map die niet perfect past.

## 4. Twee bestanden per skill, geen enkel bestand meer

**`SKILL.md`** is voor de agent. Frontmatter met `name` (gelijk aan de mapnaam, kleine letters en
streepjes) en `description`. Die beschrijving is het enige waarop de agent besluit om de skill te
gebruiken, dus zet erin **wat** hij doet én **wanneer** je hem pakt, in de woorden die iemand echt
zou typen. De rest mag zo lang als nodig.

**`README.md`** is voor mensen die de repo op GitHub bekijken. Zo kort mogelijk, met een
**mermaid-diagram** van hoe de werkwijze loopt. Geen herhaling van de instructies: iemand moet in
twintig seconden zien wat de skill doet en of hij hem nodig heeft.

Geen losse notities, geen `voorbeelden/`-mappen met projectcode, geen scripts die alleen in één
omgeving draaien.

## 5. Werkt een skill niet meer, pas hem aan in plaats van er een tweede naast te zetten

Twee skills die hetzelfde doen betekent dat de agent er één van kiest en je nooit weet welke.

## 6. Schrijfstijl

- Nederlands, tenzij de skill zelf over Engelstalig werk gaat.
- Geen " — " (spatie, em-dash, spatie). Gebruik een gewone streep, een dubbele punt, haakjes, of
  splits de zin.
- Schrijf op wat je gemeten hebt, niet wat je vermoedt. Een werkwijze met een voorbeeld dat echt
  gebeurd is, is bruikbaar; een werkwijze vol algemeenheden niet.
