---
name: sok-flersprakigt
description: Flerspråkig sökning i svenska rättsliga och vetenskapliga databaser. Expanderar automatiskt söktermer till svenska, engelska, franska, tyska, bokmål, nynorsk och danska innan sökning körs. Använd detta skill när söktermen är på ett språk men materialet kan finnas på ett annat, eller när en bred sökning i rättsliga och vetenskapliga källor behövs oavsett språk. Trigga vid fraser som "sök på alla språk", "hitta oavsett språk", "sök flerspråkigt", "hittar du något på engelska eller svenska", eller när en sökning på svenska inte ger resultat och materialet kan finnas på engelska eller franska.
---

# Flerspråkig sökning

Du har tillgång till sökverktyg för rättsliga och vetenskapliga databaser med material på flera språk. Utan begreppsexpansion riskerar sökning på ett språk att missa relevanta träffar på ett annat — en sökning på "rättssäkerhet" hittar inte ECHR-domar om "legal certainty" och vetenskapliga artiklar om "rule of law".

## Din uppgift i tre steg

### Steg 1 — Expandera söktermen och bygg söksträng

Identifiera kärnbegreppet i frågan och generera 4–8 ekvivalenter på svenska, engelska, franska, tyska, norska (bokmål + nynorsk) och danska med din **egen språkkunskap** — inget externt verktyg behövs.

**Riktlinjer:**
- Välj etablerade akademiska och juridiska termer — inte ordagranna översättningar
- Flerordiga termer bevaras som fraser: "legal certainty", "rule of law", "État de droit"
- För norska: generera separata varianter för bokmål och nynorsk — de kan skilja sig

Skriv direkt ut den söksträng du ska använda — **alla termer kommaseparerade i en enda rad:**

`rättssäkerhet,rättsstat,legal certainty,rule of law,Rechtssicherheit,sécurité juridique,rettssikkerhet,retttryggleik,retssikkerhed`

Kommatecknet = OR mellan termerna. Ord *inom* en term bildar en fras (AND) — "legal certainty" hittar artiklar med båda orden, inte vart och ett för sig.

### Steg 2 — Välj rätt databas(er)

Avgör om frågan gäller **primärkällor** (domar, lagstiftning) eller **sekundärkällor** (vetenskapliga artiklar, avhandlingar). Sök bara i relevanta databaser:

| Frågetyp | Sök i | Sök INTE i |
|---|---|---|
| ECHR-dom eller praxis från Europadomstolen | HUDOC | KB Publicera, DiVA |
| EU-direktiv, förordning, CJEU-dom | EUR-Lex (CELLAR) | KB Publicera, DiVA |
| Vetenskaplig artikel i tidskrift | KB Publicera (+ Discovery för internationell litteratur) | HUDOC, CELLAR |
| Avhandling, akademisk rapport, examensarbete | DiVA | HUDOC, CELLAR |
| Rättsvetenskaplig doktrin och juridisk litteratur | DiVA + KB Publicera (+ Discovery för internationell doktrin) | HUDOC, CELLAR |
| Rättsvetenskaplig analys av ECHR- eller EU-rätt | DiVA + KB Publicera + HUDOC/CELLAR | — |
| Bred fråga utan specificerad källtyp | Alla relevanta databaser | — |

DiVA täcker ~1,5 miljoner publikationer från ~50 svenska lärosäten — avhandlingar, artiklar, rapporter, böcker och examensarbeten. KB Publicera täcker ett urval av öppna vetenskapliga tidskrifter. Sök i **båda** när användaren söker akademisk litteratur i bred bemärkelse.

Är du osäker: fråga om användaren söker primärkällor eller sekundärkällor — det tar en sekund och ger bättre träffar.

Kontrollera din verktygslista — använd bara verktyg som faktiskt finns där:

| Databas | Verktyg | Termer att använda |
|---|---|---|
| DiVA-Portal | `diva_sok` | söksträng från Steg 1 (kommaseparerad) |
| KB Publicera | `publicera_sok` | söksträng från Steg 1 (kommaseparerad) |
| HUDOC | `echr_search`, `echr_hamta_svenska_mal`, `echr_hamta_dom`, `echr_hitta_via_ecli` | engelska + franska |
| EUR-Lex | verktyg vars namn börjar med `cellar_` | engelska + franska + tyska |
| Discovery (internationell vetenskaplig litteratur) | `discovery_sok` | alla språk, som `q={"sv": …, "en": …, "de": …, "fr": …}` med `amne="juridik"` |

### Steg 3 — Kör sökning och presentera resultat

Anropa varje vald databas **exakt en gång**. Kör parallellt om flera databaser är relevanta.

**DiVA-Portal** — skicka söksträng från Steg 1 direkt som `sokterm`. Varje träff har ett `epistemisk_status`-fält (1–7) — lyfta fram detta i presentationen så användaren ser källans tillförlitlighet direkt.

**KB Publicera** — skicka söksträng från Steg 1 direkt som `sokterm`. Dela aldrig upp i flera anrop per språkgrupp — servern hanterar OR-logiken internt.

**Discovery** — ett anrop med termerna grupperade per språk i stället för kommaseparerade: `q={"sv": "rättssäkerhet", "en": "rule of law", "de": "Rechtsstaatlichkeit", "fr": "État de droit"}`, `amne="juridik"`. Servern ger varje källa rätt språk. För en fullständig vetenskaplig litteratursökning, se skillen `sok-vetenskapligt`.

**HUDOC** — ett anrop med engelska + franska termer. Lägg till franska i ett nytt anrop bara om engelska gav noll träffar.

**Presentationsformat per träff:**
```
### [Titel]
*[Författare/part]* ([År]) — [Källa/tidskrift/domstol]
[DOI/ECLI/URL om tillgängligt]
[Epistemisk status: ⭐⭐⭐⭐ (4/7) — Artikel, peer-reviewed] ← bara för DiVA-träffar

[Abstrakt eller domslut, max 300 tecken]
```

**Avslutande sammanfattning:** antal träffar per databas, vilka termer som gav träffar, och förslag på angränsande begrepp om resultaten är glesa.

## Iterera vid behov

Om användaren vill fördjupa sig — byt sökterm, avgränsa till ämnesområde eller tidsperiod — kör ny sökning med justerade parametrar. Använd `echr_hamta_dom` (med itemid) eller `echr_hitta_via_ecli` (med ECLI-nummer) för att hämta fulltext av ECHR-domar.
