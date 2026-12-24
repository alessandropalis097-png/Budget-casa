# Design

## Mondo visivo
Il riferimento è il quaderno dei conti di casa: carta calda, inchiostro bruno, verde salvia come colore delle azioni. È sobrio ma riconoscibile. Il carattere lo danno la carta e la tipografia, non gli ornamenti.

## Colori (token in :root)
| Token | Chiaro | Scuro | Uso |
|---|---|---|---|
| --bg | #f5f3ee | #181919 | carta chiara, poco seppia |
| --surface | #fffefb | #222423 | card, tabelle, campi |
| --ink | #26241f | #eeede9 | testo |
| --muted | #66615a | #a9a8a2 | testo secondario (≥4,5:1) |
| --line | #e3ded4 | #353735 | bordi |
| --accent | #3d6b55 | #93c3a6 | azioni, scheda attiva |
| --ok / --danger | #2d6a3e / #a8392b | #8fd0a2 / #f0907f | valori positivi e negativi rilevanti (scelta del proprietario), sempre col segno |
| --c8…--c11 | verde, blu, viola, grigio caldo | versioni chiare | gradi di liquidità: liquidi, a breve, investimenti, vincolati |

I colori delle macro-categorie vengono dal database e non si toccano.

## Tipografia
- **Lora**, inclusa nel file (WOFF, subset latino, OFL), peso 600, per titoli (h1–h3) e cifre dei KPI. Le cifre sono lining e tabellari.
- **Font di sistema** per tutto il resto: testo, campi, tabelle. Garantisce leggibilità e tabular-nums nelle colonne.

## Componenti
- **Navigazione:**
  - schede principali nella barra in basso (telefono) o in alto (computer);
  - sotto-navigazione a schede sottolineate, su una riga che scorre sul telefono;
  - scelta di tipo con controllo segmentato.
- **Card:** bordo pieno di 1 px e raggio di 0,75 rem, mai annidate.
- **Tabelle:** prima colonna fissa, striscia del colore della macro (decisione del proprietario), sul telefono solo le colonne essenziali.
- **Disclosure:** freccia ::before per «Altri grafici», «Opzioni», «Come funziona».
- **Errori:** messaggio sotto la riga o il campo, correzione con un tocco («Usa …», «Arrotonda a …»).
