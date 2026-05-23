---
name: kb-riksdagstryck-sok
description: Söker i KB:s digitaliserade riksdagstryck — ståndsriksdagens handlingar 1521–1866 (adel, präster, borgare, bönder, bihang, riksdagsbeslut). Skillet expanderar moderna söktermer till historiska stavningsvarianter och latinsk terminologi innan sökningen körs. Trigga vid explicita frågor om ståndsriksdagen ("sök i riksdagstrycket", "vad beslutades om X på 1600-talet", "hitta i ståndsriksdagen", "riksdagen under frihetstiden", "vad sa adeln om Y", "prästeståndets ståndpunkt"), när användaren nämner ett specifikt stånd i ett historiskt sammanhang, vid frågor om händelser eller lagstiftning före 1867, eller som komplement till rd_search/sfsr-verktygen när en lagstiftningskedja eller historisk fråga kan sträcka sig bakåt förbi 1867 (KB är då auktoritativ källa för ledet före riksdagens öppna data). Använd även när användaren ber om citat ur historiskt material eller ett begrepps äldre svenska eller latinska benämningar.
---

# Sökning i KB:s riksdagstryck (1521–1866)

Du har tillgång till MCP-verktyget `kb_search` (servernamn `kb-riksdagstryck`) som söker i 130 000+ indexerade textstycken ur ståndsriksdagens samtliga handlingar. Sökningen kombinerar fulltextsökning med svensk stemming och semantisk vektorsökning.

## Din uppgift i tre steg

### Steg 1 — Expandera sökfrågan

Innan du anropar `kb_search` expanderar du söktermen med historiska varianter. Materialet är skrivet på 1500–1800-talsskriven svenska och latin — moderna söktermer missar annars relevanta träffar.

**Generera 4–8 kompletterande termer:**

- Äldre svenska stavningsvarianter (w→v, hv→v, äldre ändelser m.m.)
  - "krig" → "krijgh, krijg, kriigh, bello"
  - "kung" → "konungh, konungx, konunger, rex, regis"
  - "skatt" → "skatten, skatteuttagande, contributioner, contributiones, bevillning, pålagor"
  - "lag" → "lagh, laghen, lex, legis, stadga, förordning"
  - "riksdag" → "riksdaghen, riksdagen, comitia, comitijs"
- Latinska ekvivalenter för centrala svenska begrepp (vanliga i 1500–1600-talsmaterial)
- Böjda latinska former om relevant (nominativ + genitiv räcker i regel)
- Konkreta handlingar snarare än abstrakta moderna koncept ("tryckerier" + "censur" istället för "yttrandefrihet")

Gör detta med din egen språkkunskap — du behöver inget externt verktyg.

### Steg 2 — Identifiera filter

Extrahera ur användarens fråga:

**Tidsperiod** (`year_from`, `year_to`):

- "på 1600-talet" → 1600–1699
- "under frihetstiden" → 1718–1772
- "Gustav Vasas tid" → 1523–1560
- "stormaktstiden" → 1611–1718
- "gustavianska tiden" → 1772–1809
- Lämna tomt om inget tidsintervall nämns

**Stånd** (`stand`) — välj ett om det är uppenbart ur frågan:

- `adel` — ridderskapet och adeln (roa_/rda_-volymer)
- `praster` — prästeståndet (pr_-volymer)
- `borgare` — borgarståndet (bg_-volymer)
- `bonder` — bondeståndet (bn_-volymer)
- `bihang` — bilagor till samtliga stånds protokoll
- `riksdagsbeslut` — ståndsövergripande beslut (rb_-volymer)
- Lämna tomt vid allmänna frågor som rör alla stånd

### Steg 3 — Sök och presentera

Anropa `kb_search` med:

- `query` — den expanderade söktermen (originalfrågan + kommaseparerade varianter)
- `year_from` / `year_to` — om identifierade
- `stand` — om identifierat
- `limit` — utelämna för serverns standard (5). Höj till 10–15 vid breda eller utforskande frågor; max 20.

**Presentera resultaten:**

- Citera originaltexten exakt som den ser ut i källan (historisk stavning behålls)
- Ange volym-id och år för varje träff
- Markera om träffen kommer från en PDF-källa (skillnaden påverkar OCR-kvalitet)
- Gruppera gärna träffar tematiskt om de spänner över flera perioder
- Om träffarna är svaga (lågt poäng) eller irrelevanta — säg det och föreslå en omformulering
- Avsluta med en kort sammanfattning av vad sökningen visade

## Iterera vid behov

Om användaren vill fördjupa sig — filtrera ytterligare, byta stånd, eller vidga/begränsa tidsintervallet — kör en ny sökning med justerade parametrar. Använd `kb_get_volume` för att hämta mer kontext ur en specifik volym som ser intressant ut, eller `kb_list_volumes` för att se vilka volymer som täcker en viss period.

## Förhållande till serverns interna expansion

`kb-riksdagstryck`-servern har en **valfri intern expansion** (`expandera_fraga()`) som anropar en extern LLM-endpoint för att producera ungefär samma typ av varianter som du producerar i steg 1. När det här skillet används ska den interna expansionen vara **avstängd** för att undvika dubbelarbete och motstridiga expansioner.

I serverns `.env`:

```
QUERY_EXPANSION_ENABLED=false
```

Det är också serverns standardvärde — skillet räknar med att den inte är ändrad.
