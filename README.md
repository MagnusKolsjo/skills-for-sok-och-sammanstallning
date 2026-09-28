# skills-for-sok-och-sammanstallning

Claude-skills för sökning och sammanställning i svenska riksdags- och rättskällor och i vetenskaplig litteratur. Används tillsammans med de MCP-servrar som ingår i projektet.

## Skills

| Skill | Beskrivning |
|-------|-------------|
| `kb-riksdagstryck-sok` | Sökning i KB:s digitaliserade riksdagstryck (ståndsriksdagen 1521–1866). Expanderar automatiskt moderna söktermer till historiska stavningsvarianter och latinsk terminologi. |
| `sok-nordisk` | Nordisk parlaments- och lagstiftningssökning — söker i Norge, Danmark, Finland och Island med automatisk termexpansion till respektive språk. |
| `sok-flersprakigt` | Flerspråkig sökning i svenska rättsliga och vetenskapliga databaser med automatisk expansion till svenska, engelska, franska, tyska och nordiska språk. |
| `sok-vetenskapligt` | Vetenskaplig litteratursökning i ett tjugotal källor via [mcp-for-akademiska-publikationer](https://github.com/MagnusKolsjo/mcp-for-akademiska-publikationer). Expanderar frågan till de språk ämnets forskning publiceras på, och svarar på användarens språk med originalspråket angivet och referenser i valfri stil. |
| `remissammanstallning` | Skapar formella remissammanställningar för SOU, Ds och lagrådsremisser. Orkestrerar riksdagens öppna data och regeringens remissdata. Tungt jobb — aktiveras bara via explicit kommando. |

## Krav

Varje skill kräver att relevanta MCP-servrar är installerade och konfigurerade i Claude Desktop:

| Skill | MCP-servrar |
|-------|------------|
| `kb-riksdagstryck-sok` | [kb-riksdagstryck-mcp](https://github.com/MagnusKolsjo/kb-riksdagstryck-mcp) |
| `sok-nordisk` | [mcp-for-stortinget-regjeringen-lovdata](https://github.com/MagnusKolsjo/mcp-for-stortinget-regjeringen-lovdata), [mcp-for-folketinget-retsinformation](https://github.com/MagnusKolsjo/mcp-for-folketinget-retsinformation), [mcp-for-eduskunta-finlex](https://github.com/MagnusKolsjo/mcp-for-eduskunta-finlex), [mcp-for-althingi-stjornarradid-lagasafn](https://github.com/MagnusKolsjo/mcp-for-althingi-stjornarradid-lagasafn) |
| `sok-flersprakigt` | [mcp-for-cellar](https://github.com/MagnusKolsjo/mcp-for-cellar), [mcp-for-kb-publicera](https://github.com/MagnusKolsjo/mcp-for-kb-publicera), [mcp-for-diva](https://github.com/MagnusKolsjo/mcp-for-diva); valfritt [mcp-for-akademiska-publikationer](https://github.com/MagnusKolsjo/mcp-for-akademiska-publikationer) |
| `sok-vetenskapligt` | [mcp-for-akademiska-publikationer](https://github.com/MagnusKolsjo/mcp-for-akademiska-publikationer); valfritt [mcp-for-diva](https://github.com/MagnusKolsjo/mcp-for-diva) och [mcp-for-kb-publicera](https://github.com/MagnusKolsjo/mcp-for-kb-publicera) för svensk fulltext |
| `remissammanstallning` | [mcp-for-riksdagens-oppna-data](https://github.com/MagnusKolsjo/mcp-for-riksdagens-oppna-data), [mcp-for-g0v_se](https://github.com/MagnusKolsjo/mcp-for-g0v_se) |

Se `claude_desktop_config.example.json` för ett exempelupplägg med samtliga servrar.

## Licens

AGPLv3 — se [LICENSE](LICENSE).
