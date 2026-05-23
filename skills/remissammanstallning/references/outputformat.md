# Outputformat — målbild med exempel

Detta dokument visar hur slutprodukten ska se ut, baserat på den faktiska remissammanställningen för SOU 2010:104 (E-legitimationsnämnden och Svensk e-legitimation, Näringsdepartementet 2011-08-18, dnr N2011/559/ITP).

Skillet ska producera dokument med samma övergripande struktur, men med en viktig förbättring: **varje förslag och varje bedömning får sitt eget H2-avsnitt** med eget synpunktsblock. Det ger spårbarhet mellan ruta och remissvar och förhindrar att synpunkter på olika rutor blandas ihop.

## Övergripande dokumentstruktur

```markdown
# Remissammanställning

**Departement:** [departement]
**Datum:** [YYYY-MM-DD]
**Diarienummer:** [DnR]

**Dokument:** [Beteckning] [Titel]
**Omfattning:** [hela dokumentet | kapitel X | avsnitt X.Y till X.Z]

---

## Avsnitt X.Y.Z — [Rubrik från betänkandet] — [Rutyp]

[Parafrasering av rutans innehåll, 2–6 meningar. Endast denna rutas innehåll.]

### Remissinstansernas synpunkter

[Parafraserade synpunkter på exakt denna ruta. Strukturerad enligt parafrasering.md.
Synpunkter på andra rutor får inte blandas in här även om instansen samtidigt
har synpunkter på närliggande rutor.]

---

## Avsnitt X.Y.W — [Annan rubrik] — [Annan rutyp]

[Parafrasering av denna andra ruta]

### Remissinstansernas synpunkter

[Synpunkter på denna andra ruta — separat block]

---

## Övrigt

### Remissinstanser som tillstyrker utan tillägg eller saknar synpunkter

[Alfabetisk lista]

### Remissinstanser som inte inkommit med svar

[Alfabetisk lista]
```

**Hård regel:** Varje H2 = exakt en ruta. Två rutor under samma kapitel i betänkandet blir två H2-avsnitt med var sin synpunktssektion. Skiljemarkeringen `---` mellan avsnitt är valfri men rekommenderad för att betona separationen.

## Konkret exempel — adapterat från SOU 2010:104

Originalsammanställningen (Näringsdepartementet 2011) hade temarubriker men saknade underrubriker per förslag/bedömning. Skillet förbättrar detta enligt nedan.

### Originalformat (utdrag)

```
Affärsmodellen

Betänkandets förslag: Betänkandets förslag till affärsmodell utgår från att
statliga myndigheters, landstings och kommuners användning av tjänster
för identifiering och signering ska finansieras av de samma i enlighet med
direktivet till utredningen. [...]

Skatteverket har inget att erinra mot betänkandets förslag.

Bolagsverket anför att de uppfattar den beskrivna affärsmodellen för
svensk e-legitimation som enkel och okomplicerad [...]
```

### Förbättrat format (skillets output)

```markdown
## Avsnitt 8.2 — Affärsmodellen — Utredningens förslag

Affärsmodellen utgår från att statliga myndigheters, landstings och kommuners användning av tjänster för identifiering och signering ska finansieras av dessa själva. E-tjänsteleverantörers kostnader ska vara förutsebara, överskådliga och enkla att budgetera. I modellen ingår E-legitimationsnämnden, användare, identitetsutfärdare, e-tjänsteleverantörer och attributsutfärdare i samverkan. E-tjänsteleverantörer, identitetsutfärdare och attributsutfärdare betalar en fast årsavgift till nämnden, varav huvuddelen sedan betalas ut till identitetsutfärdarna utifrån prestation. E-tjänstelegitimationer ingår inte i affärsmodellen.

### Remissinstansernas synpunkter

Skatteverket har inget att erinra mot förslaget. Bolagsverket uppfattar affärsmodellen som enkel och kostnadsmässigt förutsägbar, men ifrågasätter om fasta årsavgifter baserade på antal anställda är hållbart i längden — ett alternativ vore att relatera årsavgiften till antal e-tjänster och nyttjandegrad. VHS ställer sig mycket positiva till modellen, som bedöms ge förutsägbara avgifter. CSN är positiv men efterlyser en motsvarande affärsmodell för signeringstjänsterna.

Botkyrka kommun ställer sig bakom modellen och betonar vikten av en förutsägbar och kontrollerad finansieringslösning. Sundbybergs stad ser modellen som fördelaktig för kommuner men varnar för att ekonomin kan bli svår att realisera; staden poängterar att individen inte bör behöva betala för en e-legitimation eftersom det skulle minska användningen av e-tjänster.

Jämtlands läns landsting anser att prismodellen är komplicerad och kommer att medföra administrativa merkostnader; en helt statlig finansiering skulle ge jämlika förutsättningar för alla medborgare. Region Halland och Falkenbergs kommun delar uppfattningen att den ekonomiska modellen är svårgenomtränglig och saknar incitament för marknaden. Malmö stad anser att affärsmodellen är alltför komplex och osäker och riskerar att skapa höga trösklar vid införandet.

BankID, Handelsbanken, Swedbank och Telia avstyrker affärsmodellen — de anser att den skiljer sig kraftigt från den marknadsaccepterade modellen och att den inte ger nuvarande utgivare ekonomiska incitament att ansluta sig. Telia är starkt kritisk till lösningen. Svenska Bankföreningen anser att modellen inte ger privata utfärdare och leverantörer möjlighet att förutse positivt utfall på nödvändiga investeringar.

Länsstyrelsen i Kronobergs län, Naturvårdsverket och Pensionsmyndigheten anser att affärs- och betalmodellen behöver utredas ytterligare. SCB påtalar att årsavgiften är alldeles för hög.

Datainspektionen, Tullverket, Försäkringskassan, Kronofogden, Logica och Dataföreningen för fram tekniska och principiella invändningar mot enskilda komponenter i modellen — bland annat att en central komponent (utfärdandet) är undantagen, att leverantörers volym inte påverkar intäkterna, och att det finns risk för en monopolsituation.
```

Notera tre saker:

1. **En ruta = ett H2-avsnitt.** Hela H2-rubriken bär avsnittsnummer, kapitelrubrik och rutyp — så det är direkt synligt vilken ruta synpunkterna gäller. Det finns ingen risk att en parafrasering blandar synpunkter från flera rutor.
2. **Avsnittsnumrering i rubriken** — gör det enkelt att slå upp i originalbetänkandet och håller dokumentordningen tydlig.
3. **Strukturerad ordning av synpunkter:** tillstyrkare → tveksamma kommunala röster → kritiker → bankerna → kompletterande utredningskrav. Inte bara en flack lista i den ordning svaren råkade komma in.

## Avslutande "Övrigt"-avsnitt

Det avslutande "Övrigt"-avsnittet skiljer på två kategorier som inte ska blandas ihop:

```markdown
## Övrigt

### Remissinstanser som tillstyrker utan tillägg eller saknar synpunkter

Arbetsförmedlingen, Boverket, Försvarets materielverk, Försvarsmakten, Högskoleverket, Kriminalvården, Kungliga Biblioteket, Lunds universitet, Luleå Tekniska Högskola, Mälardalens högskola, Riksgälden, SMHI, Skolverket, Socialstyrelsen, Stadskontoret, Säkerhetspolisen och Totalförsvarets pliktverk har avstått från att yttra sig eller har anfört att förslagen inte berör deras verksamhet.

### Remissinstanser som inte inkommit med svar

Följande av regeringen tillfrågade remissinstanser har inte inkommit med remissvar: [alfabetisk lista, om sådan kan etableras genom jämförelse med remissmissivet].
```

Den första kategorin är instanser som svarat utan substans — antingen genom kort tillstyrkan, hänvisning till att förslagen inte berör verksamheten, eller uttryckligt avstående.

Den andra kategorin är instanser som regeringen inbjudit men som aldrig inkommit med något svar. Differensen identifieras genom att jämföra remissmissivet (inbjudningslistan, alltid cachad enligt arbetsström 9:s regler) mot listan från `gov_list_remissinstanser`.

## Filnamn och placering

Markdownfilen sparas i den valda projektmappen med ett deskriptivt namn:

```
remissammanstallning-sou-2022-10.md
remissammanstallning-ds-2023-15.md
remissammanstallning-bet-2024-25-jus12.md
```

Använd bindestreck istället för kolon i filnamnet för portabilitet.

## Ordning på avsnitten

Avsnitten ska följa **dokumentordningen** i betänkandet — den ordning rutorna förekommer i texten. Detta är viktigt eftersom det gör sammanställningen direkt jämförbar med originalet och underlättar departementets fortsatta beredning.

Avvik bara från dokumentordningen om användaren uttryckligen ber om annan struktur (t.ex. tematisk gruppering över kapitelgränser).
