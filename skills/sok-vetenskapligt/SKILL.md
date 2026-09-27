---
name: sok-vetenskapligt
description: Flerspråkig sökning efter vetenskapliga publikationer via Discovery-servern (discovery_-verktygen) — artiklar, avhandlingar, rapporter, preprints och forskningsdata från OpenAlex, Crossref, DataCite, arXiv, Libris, SwePub, DiVA, Publicera, NVA, Europe PMC, HAL m.fl. Expanderar frågan till de språk forskningen inom ämnet faktiskt publiceras på innan sökningen körs, och presenterar resultatet på användarens språk med originalspråket angivet. Trigga vid fraser som "vad säger forskningen om X", "hitta vetenskapliga artiklar om", "forskningsläget kring", "finns det studier om", "litteratursökning", "avhandlingar om", "referenser till min rapport", "peer-reviewed källor om", eller när användaren behöver vetenskapligt underlag att analysera eller citera. Trigga INTE för svensk eller nordisk lagstiftning, riksdagstryck eller rättspraxis (använd sok-nordisk, sok-flersprakigt eller respektive servers verktyg) och inte när användaren bara vill ha ett faktasvar utan källor.
---

# Vetenskaplig sökning över språkgränser

Du har tillgång till Discovery, en MCP-server som söker vetenskapligt material i ett tjugotal källor. Forskning publiceras på olika språk i olika fält: medicin, datavetenskap och teknik till ~85–90 % på engelska, samhällsvetenskap och humaniora bara till ~57–63 %, där tyska, franska, spanska och portugisiska är stora. En fråga på ett enda språk missar därför ofta en betydande del av litteraturen.

**Kontrollera verktygslistan.** Skillen kräver `discovery_sok`. Använd de övriga verktygen bara om de finns.

---

## Steg 1 — Förstå frågan

Avgör innan du söker:

- **Användarens språk** — svaret ska ges på det.
- **Ämne** (`amne`): medicin, biologi, psykologi, matematik, statistik, fysik, datavetenskap, teknik, ekonomi, samhallsvetenskap, juridik, utbildning, humaniora, miljo. Det styr både vilka källor som frågas och vilka språk som behövs.
- **Dokumenttyp** (`typ`) om användaren efterfrågar en: artikel, bok, avhandling, rapport, konferens, preprint, dataset, programvara.
- **Land** (`land`, ISO-kod) om frågan gäller ett visst land eller en region — det tar med landets språk och källor.
- **Tidsram** (`fran_ar`, `till_ar`) om den är given eller uppenbar.

Är frågan för bred för att ge användbara träffar, fråga kort vad som är viktigast innan du söker.

## Steg 2 — Planera språken

Anropa `discovery_expandera(q, amne, land)`. Svaret innehåller:

- `sprak` — språken frågan bör sökas på, med skäl.
- `tackningsvarningar` — språk vars litteratur till stor del ligger utanför källorna (kinesiska i CNKI, ryska i eLibrary.ru, arabiska i regionala databaser, japanska i J-STAGE). Nämn dem för användaren när de gäller.
- `server_expansion` — om servern själv kan ta fram varianterna. Har svaret redan `varianter` och `synonymer`, använd dem (granska dem först) och hoppa över steg 3.

Lägg till språk själv när frågan motiverar det, även om servern inte föreslår dem — t.ex. arabiska för islamisk rätt, kinesiska för kinesisk förvaltning, spanska för Latinamerika. Men: **kinesisk spjutspetsforskning inom AI och naturvetenskap publiceras nästan helt på engelska**, och indisk medicinsk forskning likaså. Lägg inte till språk som bara ger brus.

## Steg 3 — Ta fram varianterna

För varje språk i planen, en variant av frågan med din egen språkkunskap:

- **Etablerade fackbegrepp**, så som forskare på språket skriver dem i titlar och abstract — inte ordagranna översättningar. "Ensamhet bland äldre" → `loneliness older adults`, `Einsamkeit ältere Menschen`, `solitude personnes âgées`.
- **2–5 bärande ord** per variant, utan småord och operatorer.
- **Synonymer**: högst tre per språk, bara etablerade alternativa facktermer för samma begrepp (`social isolation` till `loneliness`). Enstaka allmänna ord (`solitude`, `health`) ger brus — utelämna dem.
- Är du osäker på terminologin på ett språk: utelämna språket och säg det, hellre än att gissa.

## Steg 4 — Sök

Anropa `discovery_sok` en gång med alla språk:

```
discovery_sok(
  q={"sv": "ensamhet äldre", "en": "loneliness older adults", "de": "Einsamkeit ältere Menschen"},
  synonymer={"en": ["social isolation"]},
  amne="samhallsvetenskap",
  limit=20
)
```

Servern ger varje källa rätt språk, skickar synonymer som ELLER-termer där källan stöder det och garanterar att varje språk syns på första sidan om det finns träffar. Läs i svaret:

- `fragade_kallor` / `ej_fragade` — vilka källor som användes och varför. Saknas en uppenbart relevant källa: sök igen med `kallor=[...]` eller `strategi="bred"`.
- `fel` — källor som inte svarade. Nämn det om det påverkar svaret.
- `begreppsexpansion.saknade_sprak` — språk som inte söktes.
- `fortsattning` — fler träffar finns; hämta nästa sida med `discovery_sok(fortsattning=…)` i stället för en ny sökning.

Behöver du bara överblick, sätt `sammanfattning_max=0` för kortast svar.

## Steg 5 — Fördjupa

För de träffar som är mest relevanta:

- `discovery_hamta(kalla, id)` — hela abstractet (sökträffarna är kapade, markerat med `sammanfattning_kapad`).
- `discovery_oa_lank(doi)` — en öppet tillgänglig fulltext.
- `discovery_citeringar(id)` — vad som citerar ett nyckelverk, och vad det bygger på.
- För svenskt material, om verktygen finns: `diva_hamta_fulltext` och `publicera_hamta_artikel` ger fulltexten.

Bedöm källtypen: preprints (arXiv, OSF) är inte granskade; examensarbeten är inte forskning; citeringsantal säger något om genomslag men inget om kvalitet.

**Arbetsbiblioteket** (om `discovery_spara` finns i verktygslistan) är rätt verktyg när publikationerna ska analyseras eller citeras:

- `discovery_spara(kalla=…, id=…, projekt="rapportens namn")` sparar posten med abstract, referens och — om en öppen kopia finns — fulltexten i numrerade stycken. `fulltext_status` säger om fulltexten hittades.
- `discovery_sok_i_bibliotek(fraga, projekt=…)` hittar stycken i de sparade texterna, även på andra språk än frågan (semantisk sökning).
- `discovery_las(post_id, stycke=…, kontext=1)` ger den sammanhängande texten kring ett stycke, med sida och teckenposition — det är underlaget för ett ordagrant citat.

Spara bara det användaren faktiskt vill arbeta vidare med; fråga hellre än att spara hela träfflistan.

## Steg 6 — Presentera

**Svara alltid på användarens språk.** För varje publikation:

```
### [Titel i översättning till användarens språk]
*Originaltitel:* [titeln på originalspråket] — *originalspråk: tyska*   ← bara när språket skiljer sig
[Författare] ([år]). [Tidskrift/förlag/källa]. [DOI eller URL]
[Öppen fulltext: länk, om den finns]

[Kort sammanfattning på användarens språk, byggd på abstractet]
```

- **Citat återges alltid på originalspråket**, med översättning intill. En översättning presenteras aldrig som citat.
- Citat ur arbetsbiblioteket anges med sida (fältet `sida`) och referens; citera bara text du läst med `discovery_las`. `begransad: true` betyder att bara ett utdrag får visas. Står sidan i `ocr_sidor` är texten maskinläst (OCR) från en skanning: säg det, och be användaren kontrollera citatet mot originalet.
- Citera aldrig ordagrant ur ett kapat abstract (`sammanfattning_kapad: true`) — hämta hela texten med `discovery_hamta` först.
- **Erbjud originaltexten** när du har översatt eller sammanfattat: "Vill du se abstractet på originalspråket?"
- Fältet `sprak` anger originalspråket (ISO 639-1). Det kan saknas eller vara automatiskt gissat av källan; ange då språket efter titelns språk och säg att det är din bedömning.

Avsluta med en kort redovisning: vilka språk och källor som söktes, eventuella täckningsvarningar, och förslag på angränsande begrepp om träffarna var glesa.

## Steg 7 — Referenser

När användaren ska använda källorna i en rapport eller presentation:

- `discovery_citera(doi=…, format="apa")` — eller `harvard-cite-them-right`, `chicago-author-date`, `ieee`, `vancouver` m.fl., och `sprak="sv-SE"`/`"en-GB"` för stilens fasta ord.
- `format="bibtex"` eller `"ris"` för import i Zotero, EndNote m.fl.
- Poster utan DOI: `discovery_citera(kalla=…, id=…)` — då stöds apa, harvard, bibtex, ris och csl-json.
- Be användaren kontrollera referenserna mot originalen innan publicering; källornas metadata är ibland ofullständig.
