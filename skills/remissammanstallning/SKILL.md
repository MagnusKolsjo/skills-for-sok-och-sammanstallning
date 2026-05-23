---
name: remissammanstallning
description: Skapar en formell remissammanställning för ett remitterat betänkande, en SOU, en Ds eller en lagrådsremiss. Detta är ett tungt orkestreringsskill som anropar flera MCP-servrar och kan ta lång tid att slutföra (10–60 minuter beroende på dokumentets storlek). Trigga ENDAST när användaren explicit kör slash-kommandot /remissammanstallning eller skriver ett direkt och otvetydigt uppdrag som "skapa en remissammanställning för SOU 2022:10", "kör en remissammanställning för Ds 2023:15" eller "starta remissammanstallning för [dokument]". Trigga ALDRIG automatiskt på lösare formuleringar som "vad tyckte remissinstanserna", "vad sa remissinstanserna om X", "finns det synpunkter på Y" eller "vad är reaktionerna på Z" — sådana frågor besvaras direkt med `gov_search_remissvar` eller `gov_search_in_document` utan att starta detta tidskrävande jobb. När du är osäker — fråga användaren om de verkligen vill köra hela skillet eller om de bara vill ha snabb information om enskilda synpunkter.
---

# Remissammanställning

Skillet hjälper användaren att producera en formell remissammanställning för ett remitterat dokument (SOU, Ds, betänkande, lagrådsremiss). Slutprodukten är en markdownfil som följer betänkandets disposition förslag för förslag och bedömning för bedömning, med remissinstansernas synpunkter parafraserade och grupperade under varje rubrik.

Detta är ett orkestreringsskill — det binder ihop riksdagens öppna data API (för huvuddokumentet) och regeringens remissdata via g0v.se (för remissvaren).

## Aktivering — slash-kommando, inte autotrigger

Skillet är **slash-aktiverat**. Användaren kör det med `/remissammanstallning` eller med en direkt och otvetydig formulering ("skapa en remissammanställning för SOU 2022:10"). Skillet får inte autotriggas på lösare formuleringar — det är ett tungt jobb som kan ta upp till en timme att slutföra, och en felaktig autotrigger kostar både tid och systemresurser.

Användaren får också en preliminär kontrollfråga innan jobbet faktiskt startar (se Steg 0 nedan).

## Vad skillet producerar

En markdownfil där **varje förslag och varje bedömning får ett eget H2-avsnitt** med strukturen:

```markdown
## Avsnitt X.Y.Z — [Rubrik från betänkandet] — [Rutyp]

[Parafraserad återgivning av exakt denna rutas innehåll — inte ordagrant citat,
inte sammanslagen med andra rutor.]

### Remissinstansernas synpunkter

[Parafraserade synpunkter på exakt denna ruta — strukturerade enligt
parafrasering.md. Inga synpunkter på andra rutor får blandas in här.]
```

**Detta är en hård regel:** en ruta = ett H2-avsnitt = ett synpunktsblock. Om ett avsnitt i betänkandet innehåller både en förslags-ruta och en bedömnings-ruta, blir de **två separata H2-avsnitt** i sammanställningen, var och en med sin egen synpunktssektion. Sammanställningsfunktionen får aldrig fler än en ruta att bearbeta åt gången.

Markdownfilen sparas i den valda projektmappen. På användarens begäran kan skillet sedan generera ett Word-dokument från markdownen via docx-skillet.

## Arbetsflöde

Följande ordning är viktig att följa eftersom varje steg är beroende av föregående. Avbryt och fråga användaren vid varje beslutspunkt — en remissammanställning är ett tidskrävande dokument att producera och misstag i tidiga steg ger fel slutprodukt.

### Steg 0 — Bekräfta att användaren verkligen vill starta skillet

Innan något anrop görs: bekräfta för användaren att hen vill starta hela processen. Detta är särskilt viktigt om skillet utlöstes via en otydlig formulering snarare än `/remissammanstallning`. Förklara kort vad som händer:

> "Jag startar en fullständig remissammanställning för [dokument]. Detta hämtar betänkandet, alla remissvar, identifierar varje förslag och bedömning, och sammanställer synpunkterna per ruta. Det tar mellan 10 och 60 minuter beroende på dokumentets storlek. Vill du fortsätta?"

Vid bekräftelse: gå vidare till Steg 1.
Vid avböjande eller om användaren bara ville ha en snabb sökning: föreslå `gov_search_remissvar` direkt istället och avsluta skillet.

### Steg 1 — Identifiera huvuddokumentet

Användaren har angett en beteckning som "SOU 2022:10", "Ds 2023:15" eller en titel. Använd `rd_search` för att lokalisera dokumentet:

```
rd_search(query="<titel eller centrala termer>", doktyp="sou"|"ds"|"bet")
```

Bekräfta för användaren att rätt dokument hittats — visa titel, beteckning och år. Spara `dok_id` för senare anrop.

Om användaren angett ett dokument som ligger före 1867 finns det inte i riksdagens API. Säg det till användaren och fråga om de menade ett annat dokument.

### Steg 2 — Hitta motsvarande remiss på regeringen.se

Remissen finns på regeringen.se och är indexerad via g0v.se. Sök med `gov_search`:

```
gov_search(query="<titel eller beteckning>", typ="remiss")
```

Matcha på titel — remissen heter normalt "Remiss av betänkandet [titel] (SOU XXXX:Y)" eller motsvarande. Om flera träffar hittas, välj den vars titel innehåller exakt beteckning.

Om ingen remiss hittas: meddela användaren att remissen inte är tillgänglig via g0v.se. Det kan bero på att den är för gammal (g0v.se täcker huvudsakligen dokument från ca 2015 och framåt — verifiera mot arbetsström 9 om du är osäker), eller att betänkandet inte har remitterats. Avbryt skillet i så fall.

Spara `remiss_url` för senare anrop.

### Steg 3 — Kontrollera cachestatus för remissvar

Anropa `gov_list_remissinstanser(remiss_url)` för att få en lista över alla remissinstanser och deras cachestatus.

Visa användaren:

- Antal remissinstanser totalt
- Antal med cachat fulltext-svar
- Antal som saknar cachat svar

### Steg 4 — Hämta remissmissivet (inbjudningslistan)

Remissmissivet är det följebrev som regeringen skickar ut tillsammans med betänkandet och som listar alla inbjudna remissinstanser. Enligt arbetsström 9:s regler är missivet alltid cachat lokalt — det är `attachments[0]` i remissposten på g0v.se. Listan av instanser i missivet är auktoritativ för vem som ska ha svarat och behövs senare för att identifiera vilka som inte inkommit med något svar.

1. Anropa `gov_get_document(remiss_url)` för att se hela remissposten inklusive bilagorna i `attachments`-fältet
2. Plocka URL:en till `attachments[0]` (missivet) — namnet börjar typiskt med "Remissmissiv" eller "Missiv" eller har formuläret "Remiss av betänkandet [titel]"
3. Anropa `gov_get_document(<missiv_url>)` — eftersom missivet är cachat returneras fulltexten direkt
4. Spara missivets fulltext för senare bruk

Om missivet undantagsvis inte är cachat (avvikelse från regeln): meddela användaren att inbjudningslistan inte kan etableras. Skillet kan fortfarande slutföras, men avsnittet om instanser som inte inkommit med svar måste utelämnas eller markeras som ofullständigt.

### Steg 5 — Vid behov: ladda ned saknade remissvar

Om någon instans saknar cachat svar: **stoppa skillet** och fråga användaren om de vill ladda ned de saknade svaren. En ofullständig sammanställning som ser komplett ut är värre än en pausad körning.

Formulera frågan så här:

> "Av X remissinstanser saknar Y stycken cachade remissvar. Nedladdningen tar några minuter. Vill du att jag laddar ned dem nu?"

Vid bekräftelse: anropa `gov_hamta_remissvar(remiss_url)`. Verifiera därefter med ett nytt `gov_list_remissinstanser`-anrop att alla nu är cachade.

Vid avböjande: avbryt skillet med besked om att en komplett sammanställning kräver alla remissvar.

### Steg 6 — Hämta huvuddokumentet och hantera nedladdningstid

Stora SOU:er och betänkanden (500+ sidor, 7+ MB HTML) tar lång tid att hämta och indexera när de inte redan finns i lokala cachen. När `rd_get_document` anropas för första gången händer:

- Dokumentet hämtas från riksdagens API
- HTML stripas till ren text
- Texten delas i överlappande chunks (~800 tecken, 200 teckens överlapp)
- Chunks embeddas med svensk sentence-BERT-modell
- Allt lagras i lokal PostgreSQL med pgvector

Tidsåtgång: 30 sekunder för korta dokument, upp till 5–10 minuter för stora utredningar. Andra gången skillet körs på samma dokument är hämtningen omedelbar (cache-hit).

**Informera användaren innan anropet:**

> "Hämtar och indexerar [dokumentbeteckning]. För ett stort betänkande kan detta ta upp till 10 minuter. Jag återkommer när det är klart."

Anropa sedan `rd_get_document(dok_id)`.

**Timeout-hantering:** Om anropet returnerar MCP-felet `Request timed out`:

1. **Första timeout:** Vänta 2 minuter och försök igen. Dokumentet kan fortfarande indexeras i bakgrunden — andra anropet kan träffa cachen och returnera omedelbart.
2. **Andra timeout:** Vänta ytterligare 3 minuter och försök en tredje gång.
3. **Tredje timeout:** Rapportera till användaren att indexeringen tar längre tid än normalt. Fråga om de vill (a) vänta ytterligare och försöka igen, (b) avbryta och försöka senare när indexeringen har hunnit slutföras, eller (c) avbryta helt.

Under väntetiderna: säg till användaren att vänta är meningsfullt och att skillet inte är fast — indexeringen pågår.

Om dokumentet är OCR-flaggat (markeras med `status: "ocr"` i API-svaret): meddela användaren att rutidentifieringen kan bli mindre tillförlitlig på grund av OCR-fel. Föreslå att användaren ändå provar — många 1990- och 2000-tals-dokument har god OCR-kvalitet.

### Steg 7 — Identifiera rutor (förslag och bedömningar)

Detta är skillets centrala steg. Läs `references/identifiera-rutor.md` för fullständig metodik. Sammanfattning:

Sök i fulltexten efter rader som ensamma utgör någon av följande rubriker (inte mitt i löptext):

- "Utredningens förslag"
- "Utredningens bedömning"
- "Kommitténs förslag"
- "Kommitténs bedömning"
- "Förslag" (när det står ensamt som rubrik)
- "Bedömning" (när det står ensamt som rubrik)

För varje träff: hämta texten som följer (rutans innehåll, fram till nästa rubrik eller numrerade avsnittsstart) och hitta den närmaste föregående kapitel- eller avsnittsrubriken (oftast med format "X.Y Rubrik" eller "X.Y.Z Rubrik").

Producera en lista med poster på formatet:

```
{
  "rubrik": "4.2.1 En lag om valfrihet för Svensk e-legitimation",
  "avsnittsnummer": "4.2.1",
  "rutyp": "Utredningens förslag",
  "rutext": "...",
  "ordning": 7
}
```

`ordning` är dokumentordningen — sorteringen i slutprodukten följer denna.

**Varje ruta ska ha sitt eget poster-objekt** även om två rutor ligger under samma kapitelrubrik. Slå aldrig ihop två rutor till en post — då tappas separationen som krävs i Steg 11.

Visa användaren en kort lista över identifierade rutor (rubrik + rutyp + avsnittsnummer) och be om bekräftelse innan du går vidare. Användaren kan känna till ytterligare rutor eller veta att vissa identifierade poster är falska träffar.

### Steg 8 — Välj omfattning — OBLIGATORISK STOPP-PUNKT

**🛑 STOPP — denna fråga får aldrig hoppas över.** Innan något arbete med synpunkter (Steg 9) påbörjas måste användaren explicit ha valt omfattning. Att gå vidare till Steg 9 utan att ha ställt frågan och fått ett svar är ett fel — en heltäckande sammanställning av ett stort betänkande kan ta över en timme, och användaren har ofta bara intresse av en delmängd. Hoppa aldrig direkt från Steg 7 till Steg 9.

När rutorna är bekräftade, ge användaren valet att begränsa sammanställningen. Större betänkanden kan ha 30–60 rutor och en heltäckande sammanställning tar avsevärd tid att producera.

Formulera frågan så här (ordagrant — variera inte formuleringen):

> "[X] förslag och bedömningar identifierade. **Innan jag fortsätter behöver du välja omfattning:**
> 
> 1. **Sammanställa hela dokumentet** — alla [X] rutor (uppskattad tid: [Y minuter, baserat på ~1 min per ruta])
> 2. **Sammanställa specifika kapitel eller avsnitt** — ange t.ex. 'kapitel 4' eller 'avsnitt 3.7 till 3.9'
> 3. **Sammanställa enskilda rutor** — ange nummer från listan ovan
>
> Vänligen ange 1, 2 eller 3 — och vid 2 eller 3 vilka avsnitt/rutor som ska ingå."

**Vänta på användarens svar innan Steg 9 påbörjas.** Tolka inte tystnad eller en allmän bekräftelse ("kör på", "fortsätt") som val 1 — fråga om igen tills användaren explicit angett 1, 2 eller 3.

Vid val 2 eller 3: filtrera listan med rutor till de utvalda. Resterande steg arbetar bara med den filtrerade listan. Spara informationen om vilka rutor som ingår i slutdokumentets metadata (visas i rubriken).

### Steg 9 — Hämta synpunkter per ruta — en åt gången

**För varje ruta i den filtrerade listan, en åt gången:** använd rutans rubrik och innehåll för att formulera en sökfråga och anropa:

```
gov_search_remissvar(remiss_url=<remiss_url>, query=<sökfråga>, top_k=20)
```

Sökfrågan ska vara en konkret formulering av vad förslaget eller bedömningen handlar om — använd några nyckeltermer från rutans rubrik och första meningar. Exempel: för rutan "4.2.1 En lag om valfrihet för Svensk e-legitimation" kan sökfrågan vara "lag om valfrihet e-legitimation valfrihetssystem".

Resultatet är en lista med relevanta utdrag per remissinstans för **denna specifika ruta**. För instanser som har många träffar för en given ruta — använd `top_k=20` eller iterera med `remissinstans=<namn>` för att få fler utdrag från en specifik instans.

**Varje rutas synpunkter sparas separat.** Slå aldrig ihop synpunkter från flera rutor till en gemensam lista — det förstör spårbarheten mellan ruta och remissvar.

### Steg 10 — Parafrasera och bunta — per ruta

Läs `references/parafrasering.md` för fullständig vägledning. Sammanfattning:

- Återge synpunkterna med egna ord, inte ordagrant. Endast korta nyckelfraser kan citeras med citattecken.
- Bunta instanser som tycker samma sak: "Domstolsverket, SCB och Länsstyrelsen i Västra Götalands län tillstyrker förslaget."
- Strukturera per ruta i ordningen: tillstyrkare → kritiker → instanser som vill ha kompletterande utredning → särskilda kommentarer.
- Ange instanserna med fullt namn (inte förkortning), om inte hela namnet är ovanligt långt och förkortningen är allmänt känd (t.ex. SKR, MSB).

**Parafrasera en ruta i taget.** När du arbetar med Ruta N — fokusera helt på dess innehåll. Synpunkter från Ruta N–1 och Ruta N+1 är irrelevanta för Ruta N även om de råkar handla om närliggande sakområden. Hellre upprepa en instans ställningstagande på två platser än att slå ihop två rutor till en sammanfattning.

### Steg 11 — Identifiera icke-substantiella remissvar

En del remissinstanser svarar utan att ta egen ställning — de instämmer i utredningens förslag, har inga invändningar, anser att förslagen inte berör deras verksamhet, eller lämnar inget yttrande av annan anledning. Dessa svar ska inte parafraseras under varje rutas synpunktsavsnitt; de samlas i stället i sammanställningens avslutande "Övrigt"-avsnitt.

Klassa ett remissvar som icke-substantiellt om hela svaret kan sammanfattas av en av följande typer:

- **Tillstyrker utan tillägg:** "X instämmer med utredningens förslag", "X tillstyrker förslaget", "X har inga invändningar mot förslagen i betänkandet"
- **Berörs inte:** "Utredningens förslag berör inte X:s verksamhet", "X avstår från att yttra sig då förslagen inte ligger inom myndighetens ansvarsområde"
- **Avstår uttryckligen:** "X lämnar inga synpunkter på utredningens förslag", "X har inget att anföra"

Operativt: när du för första gången hämtar en instans synpunkter (steg 9) och sökresultaten antingen är tomma eller bara består av sådana standardformuleringar — markera instansen som icke-substantiell. Om du är osäker, gör ett extra anrop:

```
gov_search_remissvar(remiss_url=<remiss_url>, query="invändning kritik förslag", remissinstans=<namn>, top_k=5)
```

Om även denna sökning bara returnerar standardformuleringar är instansen icke-substantiell. Om något konkret ställningstagande hittas — då är svaret substantiellt och hör hemma under respektive ruta.

### Steg 12 — Identifiera instanser som inte svarat alls

Använd missivets fulltext (hämtad i steg 4) för att etablera vilka instanser regeringen bjudit in att svara. Listan av faktiskt inkomna svar finns i `gov_list_remissinstanser`-svaret från steg 3.

För att producera "ej inkommit"-listan:

1. Extrahera alla instansnamn ur missivets fulltext. Missivet är typiskt strukturerat som löptext med en bulletpunktslista eller numrerad lista, men kan också vara helt fri prosa. Om automatisk extraktion är osäker — visa missivet för användaren och be om bekräftelse.
2. Normalisera namnen mot listan från `gov_list_remissinstanser`. Variantformer som "Sveriges Kommuner och Landsting" / "SKL" / "SKR" och "Datainspektionen" / "Integritetsskyddsmyndigheten" (som bytt namn) ska räknas som samma instans. Vid osäker matchning: visa både namnet i missivet och det i svarslistan för användaren och be om bekräftelse.
3. Differensen — instanser som finns i missivet men inte i svarslistan — utgör "ej inkommit"-listan.

Om missivets struktur är sådan att namnen inte säkert kan extraheras (mycket fri löptext utan tydlig avgränsning): rapportera detta för användaren och utelämna "ej inkommit"-listan från slutprodukten med en kort motivering.

### Steg 13 — Bygg slutdokumentet — en ruta per H2-avsnitt

Använd mallen i `assets/mall.md` som utgångspunkt. Strukturen är:

```markdown
# Remissammanställning

[Departement, datum, diarienummer — om kända]
[Dokumentbeteckning + titel]
[Omfattning — hela dokumentet, eller specificerade avsnitt]

## Avsnitt X.Y.Z — [Rubrik från betänkandet] — [Rutyp]

[Parafrasering av exakt denna ruta]

### Remissinstansernas synpunkter

[Parafraserade synpunkter på exakt denna ruta — buntade och strukturerade]

## Avsnitt X.Y.W — [Annan rubrik] — [Annan rutyp]

[Parafrasering av denna andra ruta]

### Remissinstansernas synpunkter

[Synpunkter på denna andra ruta — separat från ovanstående]

…

## Övrigt

### Remissinstanser som tillstyrker utan tillägg eller saknar synpunkter

[Alfabetisk lista]

### Remissinstanser som inte inkommit med svar

[Alfabetisk lista]
```

**Hård regel:** Varje H2-rubrik motsvarar **exakt en** ruta från betänkandet. Det finns aldrig två rutor under samma H2. Om kapitel 3.8 i betänkandet har både en förslags-ruta (3.8.3) och en bedömnings-ruta (3.8.4), blir det två H2-avsnitt — "Avsnitt 3.8.3 — [rubrik] — Utredningens förslag" och "Avsnitt 3.8.4 — [rubrik] — Utredningens bedömning" — var och en med sin egen synpunktssektion.

Båda listorna under "Övrigt" sorteras alfabetiskt och separeras med kommatecken. Vid mycket långa listor (mer än ca 30 instanser) använd punktlista istället för löptext.

Spara filen i den valda projektmappen med ett deskriptivt namn som inkluderar dokumentbeteckningen, t.ex. `remissammanstallning-sou-2022-10.md`. Om omfattningen är begränsad: lägg till "kap-X" eller "avsnitt-X-Y" i filnamnet.

### Steg 14 — Erbjud Word-version

När markdownfilen är sparad, fråga användaren om de vill att skillet konverterar den till en `.docx`. Vid bekräftelse: använd docx-skillet med markdownen som input.

## Begränsningar och felhantering

- **Pre-2015-dokument:** g0v.se täcker normalt inte äldre remissvar. Om remissen inte hittas, var tydlig med användaren att skillet inte kan slutföras utan tillgång till svaren.
- **OCR-dokument:** Äldre SOU:er har OCR-fel som kan försvåra rutidentifiering. Flagga detta för användaren och var öppen för manuella korrigeringar.
- **Atypiska dokument:** Vissa betänkanden har inte traditionella rutor utan istället avsnitt som inleds "Förslaget innebär..." eller liknande. I sådana fall: be användaren beskriva strukturen, eller använd avsnittsrubrikerna direkt.
- **MCP-timeout vid stora dokument:** Se Steg 6:s timeout-hantering. Tre försök med ökande väntetid är normalt; vid ihållande problem kan användaren välja att försöka senare.

## Anslutning till systempromptens protokoll

Skillet förutsätter att MCP-servrarna riksdag-oppna-data och gov-dokument är anslutna och fungerar. Om något verktyg saknas: meddela användaren att skillet inte kan köras utan dessa servrar och peka på arbetsström 3 respektive arbetsström 9 i projektdokumentationen.

Skillet följer systempromptens Protokoll 5 (källhänvisningar): instansnamn skrivs ut korrekt, dokumentbeteckningar (Prop. 2024/25:N, SOU YYYY:N osv.) extraheras från dokumentens `inledning`-fält enligt Protokoll 5:s regler.

## Referenser

- `references/identifiera-rutor.md` — fullständig metodik för att hitta förslag/bedömning i betänkandetext, inklusive kantfall
- `references/parafrasering.md` — regler för hur synpunkter ska återges, med exempel
- `references/outputformat.md` — målformatet med utdrag som referensexempel
- `assets/mall.md` — markdown-mall för slutprodukten
