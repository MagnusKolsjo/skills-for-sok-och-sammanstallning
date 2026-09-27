# Ändringslogg

Alla märkbara ändringar i det här projektet dokumenteras i den här filen.

Formatet följer [Keep a Changelog](https://keepachangelog.com/sv/1.0.0/)
och versionshanteringen följer [Semantic Versioning](https://semver.org/lang/sv/).

## [Unreleased]

### Tillagt
- `sok-vetenskapligt`: flerspråkig vetenskaplig litteratursökning via Discovery-servern. Språkplan med `discovery_expandera` (frågans språk och engelska alltid; tyska, franska och spanska inom humaniora, samhällsvetenskap, juridik och utbildning; landets språk när frågan gäller ett land), varianter per språk som etablerade fackbegrepp, sökning med `discovery_sok`, fördjupning, presentation på användarens språk med originalspråk och originalcitat, och referenser med `discovery_citera`. Arbetsbiblioteket (`discovery_spara`, `discovery_sok_i_bibliotek`, `discovery_las`) för analys och citat med sidangivelse.

### Ändrat
- `sok-flersprakigt`: Discovery som valfri källa för internationell vetenskaplig och rättsvetenskaplig litteratur.

## [1.0.0] — 2026-05-23

### Tillagt
- `kb-riksdagstryck-sok`: sökning i KB:s digitaliserade riksdagstryck (ståndsriksdagen 1521–1866). Automatisk expansion av moderna söktermer till historiska stavningsvarianter och latinsk terminologi. Stöd för sex stånd: adel, präster, borgare, bönder, bihang, riksdagsbeslut. Periodmappningar 1521–1866 inkl. gustavianska tiden.
- `sok-nordisk`: nordisk parlaments- och lagstiftningssökning. Automatisk termexpansion till norska (bokmål/nynorsk), danska, finska och isländska. Parallellt anrop mot alla tillgängliga nor_/dk_/fi_/is_-verktyg. Vägledning för val av länderscope, hantering av 403-svar från Alþingi och fallback vid noll relevanta träffar.
- `sok-flersprakigt`: flerspråkig sökning i svenska rättsliga och vetenskapliga databaser. Expansion till svenska, engelska, franska, tyska, norska, danska och finska. Täcker EU-rätt (CELLAR), ECHR HUDOC, KB Publicera och DiVA.
- `remissammanstallning`: orkestreringsworkflow i 12 steg för formella remissammanställningar av SOU, Ds, betänkanden och lagrådsremisser. Orkestrerar riksdagens öppna data (rd_-verktyg) och regeringens remissdata (gov_-verktyg). Hård regel: en förslags-/bedömningsruta = ett H2-avsnitt. Obligatorisk stopp-punkt för val av omfattning (hela dokumentet / specifika kapitel / enskilda rutor) innan synpunktsinsamling startar.
