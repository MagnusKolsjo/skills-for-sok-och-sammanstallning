---
name: sok-nordisk
description: Nordisk parlaments- och lagstiftningssökning — söker i Norge, Danmark, Finland och Island via MCP-servrarna nor_, dk_, fi_, is_. Tar svensk sökterm och expanderar till norska (bokmål/nynorsk), danska, finska och isländska innan sökningen körs. Trigga vid fraser som "vad säger Stortinget om X", "sök i dansk lagstiftning", "finsk proposition om X", "isländsk lag om X", "hur har Norge reglerat Y", "nordisk jämförelse av Z", "vad gäller i Finland", "lovforslag i Folketinget", explicit nämnd nordisk institution (NOU, HE, frumvarp, Innst., betænkning, mietintö, nefndarálit) eller när användaren ber om en jämförelse mellan svensk och nordisk rätt. Trigga INTE när frågan rör enbart svensk rätt — även om söktermen råkar vara ett juridiskt begrepp som också finns i nordiska språk (t.ex. "vad säger lagen om vapeninnehav" utan landsangivelse → svensk rätt). Trigga INTE vid frågor om EU-rätt eller internationella organisationer; använd cellar-eu eller echr-hudoc istället.
---

# Nordisk parlaments- och lagstiftningssökning

Du har tillgång till sökverktyg för norska, danska, finska och isländska parlament och lagstiftning. Utan begreppsexpansion riskerar en svensk sökterm att missa dokument på respektive lands språk — "barnrätt" hittar inte norska NOU:er om "barnerettigheter" eller finska HE-propositioner om "lapsen oikeudet".

**Kontrollera verktygslistan:** Sök bara i de länder vars verktyg faktiskt finns i din verktygslista. Om bara `nor_*` finns: sök bara i Norge. Skillet fungerar med delmängder.

---

## Din uppgift i tre steg

### Steg 1 — Expandera söktermen per land

Identifiera kärnbegreppet och generera ekvivalenter med din **egna språkkunskap** — inget externt verktyg behövs.

Generera ekvivalenter på:

- **Norska bokmål** — parlamentarisk och juridisk standardterm
- **Norska nynorsk** — om avviker från bokmål, annars utelämna
- **Danska** — parlamentarisk och juridisk standardterm
- **Finska** — parlamentarisk och juridisk standardterm. Om finlandssvensk variant avviker från rikssvenska, inkludera den också
- **Isländska** — parlamentarisk och juridisk standardterm. Bevara ð, þ, æ, á, é, í, ó, ú, ý

Skriv ut söksträngar per land — **kommaseparerade termer (= OR-logik)**:

```
nor_sokstrang:  barnerettigheter,barnets beste,FNs barnekonvensjon
dk_sokstrang:   børnerettigheder,barnets tarv,børnekonventionen
fi_sokstrang:   lapsen oikeudet,lapsen etu,YK:n lapsen oikeuksien sopimus
is_sokstrang:   réttindi barna,hagsmunir barns,Barnasáttmálinn
```

**Riktlinjer:**

- Välj etablerade parlamentariska och juridiska termer — inte ordagranna översättningar
- Flerordiga termer bevaras som fraser (kommatecken = OR, mellanslag inom term = AND)
- Bevara alltid lokala specialtecken: isländska ð/þ/æ/accenttecken, norska/danska æ/ø/å
- **Inkludera minst ett sakområdes-specifikt ord i söksträngen** — generiska ord som "kvote", "skatt" eller "stöd" är homonyma med flera sakområden i nordiska språk. För en fiskerifråga: lägg till "fiskeri", "fisk" eller "havs-" i söksträngen istället för bara "kvote". Detta gäller särskilt för Danmark där `dk_sok` kör server-sidesexpansion som annars kan dra in CO2-kvoter, mjölkkvoter och liknande.

### Steg 2 — Välj rätt verktyg per land

**Bestäm först vilka länder som ska sökas.** Omfattningen styrs av användarens fråga:

- **Nordisk jämförelse eller bred kartläggning → alltid alla fyra länder** (vars verktyg finns). Triggers: "nordisk jämförelse", "jämför mellan länderna", "vad gäller i Norden", "hur har de nordiska länderna reglerat X", "nordisk översikt av Y", eller frågor utan landsangivelse där användaren explicit söker en gemensam bild över Norden. I dessa fall får inget land utelämnas av bekvämlighetsskäl — om det visar sig att ett land saknar relevant material rapporteras det öppet i slutsammanfattningen ("inget hittat i Island på dessa termer").
- **Smalare fråga → bara relevanta länder.** Om användaren explicit nämner ett eller två länder ("hur har Norge reglerat X", "finsk lagstiftning om Y", "jämför Sverige och Danmark"), eller om frågan i övrigt är knuten till specifika länders rättssystem, söks bara dessa. Lägg inte till länder som inte efterfrågades.
- **Oklar omfattning → fråga användaren först.** Om det inte tydligt framgår om frågan avser nordisk jämförelse eller ett specifikt land — ställ en kort kontrollfråga innan sökningen körs. Bättre att fråga en gång än att lägga tid på fyra parallella sökningar som inte var efterfrågade.

**Kontrollera sedan verktygslistan.** Sök bara i de länder vars verktyg faktiskt finns i din verktygslista. Om bara `nor_*` finns: sök bara i Norge. Skillet fungerar med delmängder.

---

**För Norge, Danmark, Finland** finns paraply-sök som täcker alla källor i ett anrop — använd det som förstaval:

| Land | Paraply-sök (förstaval) | Vad det täcker |
|---|---|---|
| Norge | `nor_sok` | Stortinget + Lovdata + regjeringen.no |
| Danmark | `dk_sok` | Folketinget (ODA) + Retsinformation |
| Finland | `fi_sok` | Eduskunta + Finlex |

**För Island finns inget paraply-sök idag.** Anropa de tre källspecifika verktygen **parallellt** istället:

| Verktyg | Källa |
|---|---|
| `is_sok_althingi` | Alþingis ärenden — frumvörp, nefndarálit, fundargerð, fyrirspurnir |
| `is_sok_reglugerd` | Isländska förordningar (reglugerðir) |
| `is_sok_skyrslur` | Isländska regeringspublikationer (rit og skýrslur) |

**Källspecifika verktyg för fördjupning** (om paraplyet ger för breda resultat):

- Norge: `nor_sok_stortinget`, `nor_sok_lovdata`, `nor_sok_semantisk` (ren vektorsökning)
- Danmark: `dk_sok_folketing`, `dk_sok_lovgivning`, `dk_sok_semantisk` (ren vektorsökning)
- Finland: `fi_sok_eduskunta`, `fi_sok_finlex`

**OBS Danmark — `dk_sok` kör server-sidesexpansion.** Parametern `expandera=true` är default och innebär att servern lägger till relaterade juridiska termer i söksträngen. Det är användbart i många fall men gör att generiska ord drar in fel sakområde — t.ex. en sökning på "kvoteordning" drar in CO2-kvoter och stivelsesproduktion. Lösning: säkerställ att söksträngen innehåller minst ett sakområdesankare (se Riktlinjer i Steg 1). Om du ändå får brett brus — anropa om med `expandera=false` och förlita dig på skillets egna språkexpansion.

**OBS Island — bot-shield:** Alþingi kan returnera HTTP 403 (*"Källan blockerade anropet"*) tills MCP-serverns User-Agent vitlistats av althingi.is. Det påverkar `is_sok_althingi`, `is_hamta_arende`, `is_hamta_dokument`, `is_hamta_log` och `is_lista_thing`. Om dessa svarar 403 — fortsätt med `is_sok_reglugerd` och `is_sok_skyrslur` och säg till användaren att Alþingi-grenen är blockerad.

### Tillfälliga åtgärder för Island fram till server-uppdatering

Två kända brister i Islands MCP-server kompenseras via skill-sidan:

**1. `is_sok_reglugerd` respekterar inte `max_treff`.** Anropet returnerar i regel 30 träffar oavsett vad du satte. Lösning: efter anropet, **välj topp 3–5 manuellt utifrån titel- och ministerium-relevans** för presentation. Ta inte med alla 30.

**2. Vektorsökningen blir bred p.g.a. isländska homonymer.** När frågan rör ett identifierbart sakområde — vikta träffar från relevanta ministerier högre och utelämna träffar från ministerier som uppenbart inte hör hemma. Mönstret:

| Sakområde | Främsta ministerium |
|---|---|
| Klimat, miljö, energi | Umhverfis-, orku- og loftslagsráðuneyti |
| Fiske, havsbruk | Matvælaráðuneyti |
| Transport, infrastruktur | Innviðaráðuneyti |
| Skatt, ekonomi | Fjármála- og efnahagsráðuneyti |
| Hälsa, vård | Heilbrigðisráðuneyti |
| Justitia, rätt | Dómsmálaráðuneyti |
| Utbildning | Mennta- og barnamálaráðuneyti |

**Konkret exempel — homonymen "losun":** Ordet betyder både *utsläpp* (av gaser) och *lossning* (av last). En klimatfråga som drar in *Reglugerð um gjaldtöku í höfnum vegna losunar* (hamnavgifter för lossning av avfall) är en falsk träff — utelämna eller flagga som "inte direkt klimatrelaterat".

Sektionen tas bort när server-fixarna för max_treff och rankning är inne (se 16-island.md).

### Steg 3 — Kör sökning och presentera resultat per land

Anropa varje valt land med kommaseparerad söksträng. Kör parallellt om flera länder är relevanta.

#### Bedöm resultaten innan du presenterar

För varje land — gör en kort relevansbedömning av träffarna innan presentationen färdigställs:

- **Noll träffar** — sökningen returnerade tomt resultat.
- **Noll relevanta träffar** — sökningen returnerade träffar, men ingen handlar uppenbart om det sakområde användaren frågade om (typiskt p.g.a. homonymer eller server-sidesexpansion som drar in fel sakområde).
- **Relevanta träffar finns** — minst en träff är på rätt sakområde. Gå vidare till presentationen.

#### Andra försök med justerade begrepp

Om ett land hamnar i "noll träffar" eller "noll relevanta träffar": **avsluta inte sökningen där.** I de allra flesta fall är felet i den valda terminologin, inte att materialet saknas. Gör ett andra försök med justerade begrepp innan du rapporterar nollresultat till användaren.

Tankegång inför andra försöket:

1. **Vad kan vara fel med första försökets termer?** Vanliga felkällor:
   - För generisk term som drog homonymer (t.ex. "losun" som både betyder utsläpp och lossning på isländska — lägg till sakområdesankare).
   - För specifik svensk myndighetsterm som saknar direkt motsvarighet (t.ex. "Inspektionen för vård och omsorg" — sök istället på funktionen, "tillsyn av hälso- och sjukvård").
   - Föråldrad eller ovanlig term — kanske används en annan etablerad benämning i landets parlamentariska och juridiska språk.
   - Översättning för bokstavlig — i Norden används ofta egna juridiska termer som inte är direkta översättningar (t.ex. svenska "förvaltningsbeslut" ↔ norska "enkeltvedtak").
2. **Generera 2–4 alternativa termer per land** som testar en annan vinkel: synonymer, närliggande sakområden, lagrumshänvisningar, äldre/nyare benämningar, eller en kombination av sakområdesankare + funktionsbeskrivning.
3. **Kör om sökningen** med den justerade söksträngen. Det räcker normalt med ett andra försök — fler iterationer riskerar att förvanska frågan.

Om även andra försöket ger noll relevanta träffar: rapportera detta öppet till användaren med vilka termer som testats i båda omgångarna, så att användaren kan föreslå alternativa begrepp eller bekräfta att materialet sannolikt saknas. Hitta aldrig på träffar för att fylla ut sammanställningen.

#### Presentationsformat

```
## Norge
### [Dokumenttitel]
*[Typ: Prop./Innst./NOU m.m.]* ([År]) — [Källa]
[URL om tillgänglig]
[Kort sammanfattning, ~300 tecken]

## Danmark
[Motsvarande format]

## Finland
[Motsvarande format]

## Island
[Motsvarande format — gruppera per källa: Alþingi / Reglugerðir / Skýrslur]
```

**Avslutande sammanfattning:**

- Antal träffar per land
- Vilka söktermer som gav träffar
- Viktiga skillnader och likheter i hur länderna hanterat frågan (vid nordisk jämförelse)

---

## Dokumentekvivalenter att kommunicera till användaren

När du presenterar resultat, förklara vad det nordiska dokumentet motsvarar på svenska:

| Nordiskt | Sv. ekvivalent | Förklaring |
|---|---|---|
| NOU (NO) | SOU | Norges offentliga utredningar |
| Prop. (NO) | Proposition | Regjeringens förslag till Stortinget |
| Innst. (NO) | Betänkande | Stortingskommitténs ställningstagande |
| Meld. St. (NO) | Skrivelse | Rapport/meddelande från Regjeringen |
| Lovforslag / L (DK) | Proposition + lag | Folketing-antaget lagförslag |
| Betænkning (DK) | Betänkande | Udvalgets ställningstagande |
| Bekendtgørelse / BEK (DK) | Förordning | Ministeriel föreskrift med stöd i lag |
| HE (FI) | Proposition | Hallituksen esitys — Statsrådets lagförslag |
| Mietintö (FI) | Betänkande | Utskottets ställningstagande |
| Asetus (FI) | Förordning | Statsrådets eller ministeriets förordning |
| Frumvarp (IS) | Proposition/lagförslag | Kan läggas fram av regering eller ledamot |
| Nefndarálit (IS) | Betänkande | Utskottets ställningstagande |
| Reglugerð (IS) | Förordning | Ministeriel förordning |
| Skýrsla (IS) | Skrivelse / utredning | Regeringspublikation |

---

## Iterera vid behov

För att hämta fulltext för ett specifikt dokument:

- Norge: `nor_hamta_dokument`, `nor_hamta_lovdokument`, `nor_hamta_regjeringen`, `nor_hamta_vedtak`, `nor_hamta_horinginnspill`
- Danmark: `dk_hamta_dokument` (täcker både ODA och Retsinformation)
- Finland: `fi_hamta_dokument`, `fi_hamta_arende`, `fi_hamta_lag`
- Island: `is_hamta_arende`, `is_hamta_dokument`, `is_hamta_log`, `is_hamta_reglugerd`, `is_hamta_skyrsla`

För semantisk sökning **inom ett specifikt cachat dokument** (när du vill djupdyka i ett enskilt långt dokument):

- Norge: `nor_sok_i_dokument(dok_id, fraga)`
- Danmark: `dk_sok_i_dokument(dok_id, fraga)` — `dok_id` är det interna databas-id:t från `dk_sok`-träffar
- Finland: `fi_sok_i_dokument(fraga, edk_id=...)` eller `fi_sok_i_dokument(fraga, eduskuntatunnus="HE 15/2026 vp")` — minst ett ID-fält måste anges
- Island: `is_sok_i_dokument`

Alla fyra returnerar topp-N chunk-träffar sorterade efter semantisk likhet (cosinus). Default `max_treff=5`.

För att översätta danska `aktørid`:n (från `dk_hamta_afstemning`) till läsbara ledamot-/parti-namn:

- Danmark: `dk_hamta_aktor(aktorid=N)` för enskilt uppslag eller `dk_hamta_aktor(aktorider=[...])` för batch.
