---
name: doorlichten
description: De werkwijze voor het nalopen van een stuk software: afbakenen wat je onderzoekt, een plan voorleggen, het zelf doorlopen in de draaiende applicatie, elke bevinding meten voor je 'm gelooft, klein repareren en een eindrapport opleveren. Zoekt drie dingen per veld en per menu: misbruikpaden, vergissingen van gewone gebruikers, en wat makkelijker kan. Gebruik dit als iemand vraagt een stuk app "goed na te lopen", "door te lichten" of "te testen", als een tester ergens tegenaan liep, of voor een stroom die bijna naar buiten gaat. Werkt op elk onderdeel; wát er nagelopen wordt komt altijd van de opdrachtgever.
---

# Doorlichten

Een manier van werken, geen vaste checklist. De stappen zijn altijd hetzelfde; **het onderwerp
komt elke keer van de opdrachtgever**. Aanmelden, betalen, uitnodigen, zoeken, een beheerpaneel:
de methode verandert niet, het jachtterrein wel.

```
afbakenen  ->  plan voorleggen  ->  uitvoeren  ->  controleren  ->  fixen  ->  rapport
```

## Het idee in één zin

Een scherm dat er goed uitziet is nog geen scherm dat werkt: je loopt de stroom zelf door in de
draaiende applicatie, stelt bij elk veld dezelfde drie vragen, en **meet** elke bevinding tegen de
database of de API voordat je iets repareert.

Waarom dat laatste er zo hard in staat. In één doorlichting leverde alleen-lezen twee
tegenovergestelde fouten op:

- Ik dacht dat e-mailvelden hun spaties niet weghaalden en dat een geplakt adres dus zou
  stuklopen. **Niet waar**: bij `type="email"` trimt de browser dat zelf.
- Ik zag níét dat een schermvullende melding nooit registreerde dat hij getoond was, want die
  regel las als correcte code. **Wel waar**, en alleen zichtbaar in de database.

Code lezen geeft dus net zo vaak een vals alarm als een gemiste fout, en allebei kosten ze een
middag.

## De drie vragen

Stel ze bij **elk veld, elk menu-item, elke knop** binnen de afbakening. Niet één keer per scherm.

1. **Hoe kan dit misbruikt worden?** Denk aan de realistische aanvaller, niet de filmversie: een
   even onbeheerde ontgrendelde telefoon, iemand die een URL raadt, iemand die een limiet
   leegtrekt, iemand die een functie als wapen gebruikt tegen een ander.
2. **Hoe vergist een gewone gebruiker zich hier?** Plakken met een spatie, dubbel tikken, een
   verlopen link, terugkomen op een half ingevuld formulier, de verkeerde categorie kiezen, een
   woord intikken dat de server weigert.
3. **Hoe kan het makkelijker?** Kan het veld zelf repareren wat de gebruiker fout doet? Zegt de
   foutmelding wat je nú moet doen? Is de knop vanzelfsprekend zonder uitleg ernaast?

Vuistregel: **wordt iets via tekst uitgelegd, dan is dat omdat het niet anders kan.** Een
uitleg-zin is een bekentenis dat de vorm het zelf niet vertelt. Vorm en beweging horen het werk te
doen.

---

# 1. Afbakenen

**Begin hier, altijd, en nooit zonder antwoord.** Deze skill kiest z'n eigen onderwerp niet.

Weet je niet wat er nagelopen moet worden, **vraag het** voor je werk maakt. Eén vraag volstaat:
welk deel van de applicatie, en is er een aanleiding (een tester die vastliep, een release, een
onderbuikgevoel)? Die aanleiding stuurt waar je scherp kijkt.

Zet daarna zelf de grenzen en schrijf ze op:

- **Welke stromen** vallen eronder, van eerste scherm tot laatste bevestiging.
- **Alle ingangen**, niet alleen de bekende. Zoek in de code op de component die het scherm opent:
  vaak blijkt hij vanaf twee of drie plekken te komen. Wat je niet vindt, loop je niet na.
- **Beide kanten van de tafel** als die er zijn: de gebruiker én de beheerder, de uitnodiger én de
  uitgenodigde. Eén kant nalopen mist per definitie de helft.
- **Wat er buiten valt**, expliciet.
- **Wat je niet gaat doen op echte data.** Zie "Regels voor testen op live data".

Is de afbakening groot, knip 'm dan in stukken en zeg welk stuk je eerst doet. Een halve
doorlichting die af is, is meer waard dan een hele die halverwege strandt.

# 2. Plan voorleggen

Eerst oriënteren, dan pas een plan. Oriënteren is:

- Kijk wat er **net veranderd** is in de geschiedenis. Daar zit vers werk en dus verse fouten.
  Werkt er iemand anders in hetzelfde bestand, dan zie je dat hier ook.
- De schermen en componenten van de afgebakende stroom lezen.
- De functies eronder ophalen **uit de draaiende omgeving**, niet uit de migratie- of
  configuratiebestanden in de repo. Wat in de repo staat is wat er ooit gedraaid is; wat live
  staat is wat er gebeurt. Voor Postgres:
  `SELECT pg_get_functiondef(p.oid) FROM pg_proc p WHERE p.proname = '...'`.
  Noteer per functie de limieten en de fouten die hij kan gooien: dat is je testlijst.

Leg dan in een handvol regels de route voor: welke schermen, in welke volgorde, welke foute paden,
en wanneer je gaat repareren. **Het plan is om te laten zien, niet om op te wachten.** De
opdrachtgever wil zien waar je heen gaat, niet dat je stilstaat tot hij ja zegt. Zit er één
beslissing in die de uitkomst echt verandert, stel dan díé vraag en ga ondertussen door met de rest.

# 3. Uitvoeren

Doorlopen in een echte browser. Kan de agent er zelf een aansturen (bijvoorbeeld via een
Playwright-MCP), gebruik dat dan: zelf klikken levert dingen op die uit geen enkele codeleesronde
komen.

Loop de gelukkige route één keer en besteed daarna het meeste tijd aan de **foute** routes:

- lege velden, te korte invoer, te lange invoer
- geplakte tekst met spaties ervoor, erachter en er middenin
- een waarde die de client goedkeurt maar de server weigert (een gereserveerde naam, een verlopen
  code)
- twee keer dezelfde actie, snel achter elkaar
- terugkomen op een scherm dat je halverwege verliet
- een URL rechtstreeks intikken zonder de route ernaartoe te lopen

Dat laatste levert vaak de mooiste vondsten. In één doorlichting bleek de pagina om een wachtwoord
opnieuw in te stellen het formulier al te tonen zodra er een sessie was, dus zonder herstelmail:
een achterdeur langs de controle die het instellingenscherm wél deed.

Houd tijdens het lopen een **bevindingenlog** bij: soort, wat er misgaat, status. Je gaat er meer
vinden dan je kunt onthouden.

# 4. Controleren

Voor je iets een bug noemt: laat zien dát het zo is.

- **Kijk in de database of de API, niet naar het scherm.** Een geslaagde actie in beeld met een
  lege kolom eronder is precies het geval dat je zoekt.
- **Reproduceer de tak apart.** Denk je dat een functie op een verkeerde terugval landt, draai dan
  beide takken los en laat het verschil zien.
- **Vals alarm is een uitkomst, geen mislukking.** Corrigeer je log en laat de correctie staan. Het
  bewijst dat de rest gemeten is en niet aangenomen.

# 5. Fixen

De opdracht is bijna altijd "wat er is moet goed werken", niet "bouw het opnieuw".

- Repareer op de plek waar het misgaat. Geen nieuwe abstractielaag omdat het toevallig uitkomt.
- Zit de fout in een server-functie, dan **ook** daar repareren en niet alleen in het scherm: de
  server is de grens, het scherm is een van de clients. Zet 'm op allebei dicht als de UI de fout
  kan voorkomen, dan hoeft niemand tegen de foutmelding aan te lopen.
- Wat je aan de draaiende omgeving verandert, leg je **ook** vast als migratie of configuratie in
  de repo. Anders lopen repo en werkelijkheid uiteen en is de volgende die het uitrolt de klos.
- Schrijf in de comment **wat er misging en hoe je het mat**, niet alleen wat de code doet. Dat is
  wat iemand later nodig heeft om de reparatie niet terug te draaien.
- Kom je iets tegen dat een echt besluit vraagt (een ontwerpkeuze, een afweging tussen misbruik en
  gemak), repareer dat dan niet stiekem: schrijf de opties uit en laat de opdrachtgever kiezen.

# 6. Rapport

- **Poorten:** draai de typecheck, de tests en de andere controles die het project kent, en meld de
  uitkomst met cijfers.
- **Testdata opruimen** en laten zien dát het opgeruimd is (tel de rijen).
- **Vastleggen** waar het project dat bijhoudt: een logboek, een changelog, een issue.
- **Open besluiten** met de opties uitgeschreven, zodat de opdrachtgever kan kiezen in plaats van
  opnieuw te moeten uitzoeken.
- **Een overzicht** voor de opdrachtgever: per aanpassing **was / is / waarom**, met echte
  schermafdrukken waar ze iets toevoegen. Geen schermafdrukken met foto's van mensen erop.
- **Zeg wat je niet getest hebt.** "Geverifieerd door de code te lezen" is een geldige uitkomst,
  zolang je 'm zo opschrijft.

---

## De jachtlijst

Dit zijn **lenzen, geen af te vinken lijst.** Ze zeggen waar je op let, niet wat je nakijkt: dat
laatste bepaalt de afbakening. De voorbeelden zijn echt gebeurd, want een categorie zonder
voorbeeld is te vaag om iets mee te vinden.

**Stille no-ops.** Code die eruitziet alsof hij iets doet en niets doet. Klassieker: een
query-bouwer die het verzoek pas verstuurt als iemand het antwoord opvraagt. `void bouwer.doeIets()`
is dan een lege huls zonder foutmelding. Zoek op fire-and-forget-patronen.

**Teksten die niet meer waar zijn.** Een zin die vorige maand klopte en nu misleidt is erger dan
geen zin. Zoek op "moet nog", "nog niet", "binnenkort", "voorlopig" en controleer per stuk of het
nog zo is. Een beheerder die leest dat een actie stil blijft, kiest anders.

**Beloftes die het systeem niet nakomt.** Belooft een scherm een mail, een termijn of een
terugkoppeling? Zoek de code die dat verstuurt. Bestaat die niet, dan moet de tekst weg of het ding
gebouwd worden. Niet laten staan.

**Uitgezette knoppen zonder reden.** Een grijze knop moet zelf zeggen waarom hij grijs is. Een
`title`-tooltip telt niet: die bestaat niet op een telefoon.

**Rauwe databasewaarden in de UI.** Statussen, foutcodes, enum-sleutels. Vertaal ze, maar laat een
**onbekende** waarde altijd ongewijzigd doorkomen: liever een rare tekst dan een verzonnen
verklaring, want anders zoek je in de verkeerde hoek.

**Fouten die genegeerd worden.** Een resultaat uitpakken zonder het foutveld eruit te halen. Vraag
je af wat er gebeurt als die aanroep faalt. In één geval betekende het dat een netwerkhapering een
bestaande gebruiker een verplichte eerste-keer-poort gaf, waarna hij zichzelf hernoemde.

**Client-check en server-check die uiteenlopen.** Keurt de client iets goed dat de server weigert,
dan krijg je een groen vinkje gevolgd door een rode fout: een doodlopende weg op precies de invoer
die mensen als eerste proberen.

**Onzichtbare tekens.** Spaties, zero-width, hoofdletters. Combineer met een maximumlengte en je
krijgt een foutmelding die niet te volgen is: "exact 8 tekens" terwijl de gebruiker er 8 typte en
er 7 ziet staan, omdat een geplakte spatie het laatste teken eruit duwde.

**Wie ziet dit eigenlijk?** Loop de zichtbaarheid na van elk veld dat je toevoegt of leest: staat
er een intern id in iets dat de gebruiker kan opvragen? Kolomrechten en autorisatie zijn het echte
slot, niet de UI.

## Gereedschap dat zich terugverdient

### Browser

- **De tekstinhoud van het scherm uitlezen is veel goedkoper dan een volledige snapshot** en
  genoeg voor het meeste:
  `() => [...document.querySelectorAll('[role=dialog]')].pop()?.innerText`
- **Knoppenstaat in één keer uitlezen:**
  `() => [...el.querySelectorAll('button')].map(b => ({t: b.textContent.trim(), uit: b.disabled}))`
- **Menu's van component-bibliotheken hebben een echte klik nodig.** `element.click()` vanuit een
  evaluate opent ze vaak niet; gebruik de klik-actie van je browser-gereedschap met een selector.
- **Typen teken voor teken respecteert `maxLength`, een waarde invullen niet.** Dat verschil ís de
  test: alleen de trage variant laat zien wat er gebeurt als een gebruiker echt plakt.
- **In een dev-server zijn de app-modules importeerbaar in de pagina.** Daarmee roep je elke functie
  aan als de ingelogde gebruiker, met de echte sessie:
  ```js
  const mod = await import('/src/pad/naar/client.ts');
  const { data, error } = await mod.client.rpc('naam', { ... });
  ```
- Er kan meestal maar één browser tegelijk in hetzelfde profiel. Blijft er een hangen, kijk dan
  naar losgeslagen browserprocessen voor je gaat zoeken naar een fout die er niet is.

### Database (Postgres)

- **Chirurgisch een lange functie aanpassen** zonder 'm over te typen. Anker vooraf controleren, en
  het blok slaat zichzelf over als het al gedraaid is:
  ```sql
  DO $mig$
  DECLARE def text; anker text := $a$...letterlijke tekst...$a$;
  BEGIN
    SELECT pg_get_functiondef(p.oid) INTO def FROM pg_proc p
     WHERE p.proname = 'x' AND p.pronamespace = 'public'::regnamespace;
    IF position('nieuw_kenmerk' in def) > 0 THEN RETURN; END IF;
    IF position(anker in def) = 0 THEN RAISE EXCEPTION 'anker mist'; END IF;
    def := replace(def, anker, $b$...vervanging...$b$);
    EXECUTE def;
  END $mig$;
  ```
  Gebruik geneste dollar-quotes (`$a$`, `$b$`) voor de teksten, anders verdrink je in verdubbelde
  quotes. **Let op de volgorde van je vervanging**: ik zette ooit een controle één regel vóór de
  toewijzing die hij las, waardoor hij élke aanroep zou weigeren. Lees de nieuwe definitie daarna
  terug uit de database.

- **Een functie testen als een echte gebruiker, zonder sporen achter te laten.** Doe alsof je die
  gebruiker bent, doe je test, en gooi aan het eind een exception zodat álles terugdraait terwijl
  je de uitslag toch te zien krijgt:
  ```sql
  DO $t$
  DECLARE uit text := '';
  BEGIN
    -- Zet de sessie-claims die je auth-laag leest. Bij Supabase:
    PERFORM set_config('request.jwt.claims',
                       '{"sub":"<user-uuid>","role":"authenticated"}', true);
    -- maak je testrij aan, roep de functie aan, lees het resultaat
    BEGIN
      PERFORM public.de_functie(...);
      uit := uit || 'A: geen fout | ';
    EXCEPTION WHEN OTHERS THEN uit := uit || 'A: ' || SQLERRM || ' | ';
    END;
    RAISE EXCEPTION 'UITSLAG >> %', uit;
  END $t$;
  ```
  Dit is het beste gereedschap in de lijst: je test het echte pad, met echte rechten, en er blijft
  niets staan. Controleer daarna alsnog even de tellingen.

- Test **alle** takken, ook de positieve: dat de fout komt, dát het normale geval nog werkt, en dat
  de variant ertussenin klopt. Alleen de foutmelding testen bewijst niet dat je de functie niet
  gesloopt hebt.

## Regels voor testen op live data

Als het een echte database met echte mensen erin is:

- **Backup vooraf, ongevraagd.** Faalt die, dan is dat een blocker: eerst dat oplossen.
- **Geen onomkeerbare acties op echte accounts.** Verwijderen, blokkeren en waarschuwen raken echte
  mensen en zijn zelden terug te draaien. Test die paden in een teruggedraaide transactie, of vraag
  het aan de opdrachtgever.
- **Let op de limieten van de functie zelf.** Snelheidslimieten en dagmaxima maken je testbudget
  eindig, dus bedenk vooraf welke echte acties je nodig hebt.
- **Testrijen die je met de hand invoegde, verwijder je ook met de hand.** Afhandelen via de UI
  laat ze voor altijd in de cijfers staan.

## Valkuilen van dit werk zelf

- **Je eigen reparatie is ook code.** Lees 'm terug uit de database of het bestand voor je "klaar"
  zegt. De ernstigste fout van één doorlichting was er een die ik zelf introduceerde.
- **Pas op met bestanden herschrijven via een script.** Op Windows zet Python bij het schrijven
  standaard `\n` om naar `\r\n`, waardoor het hele bestand van regeleinde wisselt: een wijziging
  van 40 regels werd zo een diff van 7405 regels, en de echte verandering was niet meer te zien.
  Geef `newline=''` mee, of gebruik gewoon de bewerk-gereedschappen.
- **Meld je correcties nuchter.** Een vals alarm dat je zelf opspoort is winst, geen
  gezichtsverlies.
- **Blijf bij de afbakening.** De verleiding om het onderliggende systeem te herontwerpen is groot
  als je de zwakke plek eenmaal ziet. Schrijf dat op als open besluit met opties, en repareer wat
  er staat.
