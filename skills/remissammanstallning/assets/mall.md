# Remissammanställning

**Departement:** {{departement}}
**Datum:** {{datum}}
**Diarienummer:** {{dnr}}

**Dokument:** {{dokumentbeteckning}} {{dokumenttitel}}
**Omfattning:** {{omfattning}}

---

{{# Iterera över varje ruta i dokumentordning. En ruta = ett H2-avsnitt. #}}

## Avsnitt {{avsnittsnummer}} — {{rubrik_fran_betankandet}} — {{rutyp}}

{{parafraserad_rutext}}

### Remissinstansernas synpunkter

{{parafraserade_synpunkter_for_denna_ruta}}

---

{{# Slut iteration. Aldrig fler än en ruta per H2-block. #}}

## Övrigt

### Remissinstanser som tillstyrker utan tillägg eller saknar synpunkter

{{lista_tillstyrkare_utan_tillagg}}

### Remissinstanser som inte inkommit med svar

{{lista_ej_inkomna}}
