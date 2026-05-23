# Identifiera rutor (förslag och bedömningar) i betänkandetext

Detta dokument beskriver heuristiken för att hitta de typografiska "rutorna" i en SOU eller en Ds — de avgränsade textblock som inleds med "Utredningens förslag", "Utredningens bedömning", "Kommitténs förslag", "Kommitténs bedömning", "Förslag" eller "Bedömning". Rutorna utgör skillets primära strukturkälla.

## Bakgrund

I tryckta SOU:er är förslag och bedömningar typografiskt avgränsade i färgade rutor. När texten extraheras (via riksdagens öppna data API eller från PDF) försvinner färgmarkeringen, men rubrikraden bevaras som vanlig text. Det innebär att rutorna kan identifieras genom textmönster — men man måste skilja på rubrikraden (som markerar en ruta) och samma fras använd i löptext.

## Heuristik

### Mönster som identifierar en ruta

En ruta börjar typiskt med en av följande rubriker, **ensam på en rad** med valfri whitespace runt:

```
Utredningens förslag
Utredningens bedömning
Kommitténs förslag
Kommitténs bedömning
Förslag
Bedömning
```

Vissa betänkanden använder också:

```
Utredningens förslag och bedömning
Kommitténs förslag och bedömning
Författningsförslag
```

I praktiken används följande regex (multiline, case-insensitive):

```python
import re
RUTRUBRIKER = [
    r"Utredningens förslag(?: och bedömning)?",
    r"Utredningens bedömning",
    r"Kommitténs förslag(?: och bedömning)?",
    r"Kommitténs bedömning",
    r"Förslag",  # med försiktighet — många falska träffar
    r"Bedömning",  # med försiktighet
]
mönster = re.compile(
    r"^\s*(" + "|".join(RUTRUBRIKER) + r")\s*$",
    re.MULTILINE | re.IGNORECASE,
)
```

### Falska träffar att filtrera bort

Frasen "utredningens förslag" förekommer ofta mitt i löptext: *"Genom utredningens förslag skapas en infrastruktur..."*. Sådana förekomster ska inte räknas som rutor. Filtret är: rubrikraden ska stå **ensam på sin rad** — inga andra ord före eller efter, bortsett från whitespace.

För de korta rubrikerna `Förslag` och `Bedömning` finns extra falska träffar:

- Avsnittsrubriker som "3.8.4 Bedömning" — där numreringen står på samma rad eller direkt före. Behandla dessa som **kapitelrubriker** (ger en avsnittsnumrering till en ruta som följer), inte som ruta i sig.
- "Förslag till lag om ..." — författningsförslag, hör hemma i ett separat kapitel.
- "Förslag" som inledning på en numrerad lista — sällsynt men förekommer.

Heuristik: kräv att raden är **kortare än ca 30 tecken** och att den följs av faktiskt textinnehåll (inte direkt en numrering eller en ny rubrik).

### Rutans innehåll

Rutans innehåll är texten som följer rubrikraden, fram till den första av:

1. Nästa rutrubrik (en av frasen ovan, ensam på rad)
2. Nästa kapitel- eller avsnittsrubrik (mönster: `^\s*\d+(?:\.\d+){1,3}\s+\S`)
3. En tydlig sidbrytning som följs av en ny avsnittsstart

Innehållet är typiskt 3–15 rader långt. Om det är längre än 50 rader är det troligen en falsk identifiering — granska och kassera.

### Närmaste föregående rubrik

För varje identifierad ruta: gå bakåt i texten och hitta den närmaste **kapitel- eller avsnittsrubriken**. Mönstret är:

```python
KAP_RUBRIK = re.compile(r"^\s*(\d+(?:\.\d+){0,3})\s+(.+?)\s*$", re.MULTILINE)
```

T.ex. `4.2.1 En lag om valfrihet för Svensk e-legitimation`. Ta båda matchningsgrupperna — numreringen ("4.2.1") och rubriktexten ("En lag om valfrihet för Svensk e-legitimation").

Om ingen sådan rubrik hittas inom rimligt avstånd (säg 100 rader bakåt): använd närmaste H1-rubrik (kapiteltitel utan undernumrering, t.ex. `4 Ett nytt valfrihetssystem för offentlig sektor`).

## Kantfall och hur de hanteras

### Kantfall 1 — Två rutor under samma kapitel i betänkandet

Ibland har ett kapitel både en "Förslag"-ruta och en "Bedömning"-ruta. Båda ska identifieras som **två separata poster** med var sitt avsnittsnummer (t.ex. 3.8.3 för förslag och 3.8.4 för bedömning) och i sammanställningen får var och en sitt **eget H2-avsnitt**. Slå aldrig ihop dem till en gemensam post — det förstör en-ruta-per-H2-regeln i SKILL.md:s Steg 13.

### Kantfall 2 — Ruta utan föregående numrerad rubrik

I äldre eller mer fritt strukturerade betänkanden kan en ruta stå direkt under en kapiteltitel utan undernumrering. Använd kapiteltiteln som rubrik. Om även den saknas: använd "Inledning" eller den närmaste H1-rubrik som hittas.

### Kantfall 3 — Atypiska markörer

Vissa betänkanden använder formuleringar som "Förslaget innebär..." eller "Vår bedömning:" istället för standardiserade rutor. Skillet ska **inte** försöka detektera dessa automatiskt. När ingen ruta hittas i ett dokument: meddela användaren och föreslå en manuell genomgång eller en alternativ struktur baserad på avsnittsrubriker.

### Kantfall 4 — OCR-fel

Äldre OCR-genererade dokument kan ha tecken som blandats ihop ("ó" istället för "ö", saknade mellanslag, m.fl.). En toleransrutin: applicera en variant av regex som tillåter små stavfel:

```python
TOLERANT = re.compile(
    r"^\s*Utredningens?\s+f[öo]rslag\s*$",
    re.MULTILINE | re.IGNORECASE,
)
```

Om ingenting hittas med strikt mönster och dokumentet är OCR-flaggat: prova den toleranta varianten och flagga resultatet för användaren med "Identifierat med toleransrutin — verifiera manuellt".

### Kantfall 5 — Författningsförslag som egna kapitel

SOU:er och Ds:ar har normalt ett kapitel "Författningsförslag" tidigt i dokumentet som listar lagtexter (paragrafer). Dessa hör inte hemma i remissammanställningen som rutor — de är referensmaterial. Ignorera kapitel med titeln "Författningsförslag" eller varianter.

## Validering med användaren

När rutorna är identifierade — visa användaren listan i ordning med rubrik och rutyp:

```
Identifierade förslag och bedömningar i SOU 2010:104:

 1. 3.7 En signeringstjänst — Utredningens förslag
 2. 3.8.4 Behörighetshantering med stöd av attribut — Bedömning
 3. 4.2.1 En lag om valfrihet för Svensk e-legitimation — Utredningens förslag
 4. 4.2.2 Kontrakt inom valfrihetssystemet är tjänstekoncessioner — Utredningens förslag
 ...

Ser denna lista rimlig ut? Saknas något, eller är någon post en falsk träff?
```

Användaren kan ofta avgöra detta snabbt baserat på domänkunskap. Justera listan efter användarens svar innan steg 7 körs — det är dyrt att producera synpunkter för rutor som inte borde vara med.
