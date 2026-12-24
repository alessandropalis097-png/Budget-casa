# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Una famiglia di due adulti, Ale e Clo, che tiene i conti di casa insieme.
- Clo lo usa dal telefono: registra le spese appena le fa, spesso con una mano e di fretta.
- Ale lo usa dal telefono e dal computer: dal computer chiude il mese, controlla il budget e guarda le analisi.

## Product Purpose
Sostituisce il file Excel dei conti di casa (Budget 4.0). Serve a quattro cose:
1. registrare uscite, entrate e trasferimenti;
2. a fine mese, chiudere il mese con i saldi dei conti;
3. tenere sotto controllo il budget annuale;
4. rispondere a quattro domande di coppia: abbiamo risparmiato? siamo in linea col budget? come va il patrimonio? dove abbiamo speso di più?

Funziona se registrare una spesa richiede pochi secondi, se chiudere il mese è un rito breve e rassicurante e se i numeri tornano da una schermata all'altra.

## Positioning
È fatta su misura per questa famiglia. Lo mostrano le sue categorie e macro-categorie con i loro colori, i conti di Ale, di Clo e il Conto Condiviso, la stima del saldo di fine mese per ogni conto, i gradi di liquidità e una previsione di fine anno unica, usata in tutte le schermate.

## Operating Context
- **Ogni giorno:** registrazione rapida dal telefono, con il tastierino dell'app che accetta anche formule.
- **Fine mese (dal 25 a inizio mese successivo):** si inseriscono i saldi e il mese si chiude.
- **Di tanto in tanto:** budget e analisi, più spesso dal computer.

## Capabilities and Constraints
- È un'app web in un unico file HTML, con un backend Supabase su cui la sicurezza è affidata a RLS (riservata all'account di famiglia).
- Non si usa mai la chiave service_role.
- I file index.html e budget_casa.html devono restare identici.
- Decisioni del proprietario, da non contestare:
  - colori delle macro-categorie e ordine personalizzato delle categorie invariati;
  - regola 50/30/20 nel Check-up;
  - nessuna categoria preselezionata;
  - nessuna funzione di movimenti ricorrenti;
  - Analisi su 6 schermate;
  - tutti i grafici e i numeri restano in vista, senza menu che li nascondano; sezioni, grafici e schede si riordinano tenendoli premuti, e l'ordine vale su tutti i dispositivi (tabella preferenze);
  - una riga sbagliata blocca il salvataggio dell'intero mese.
- Termini dell'app: macro-categoria, categoria, voce del budget, saldi, chiusura del mese, gradi di liquidità (liquidi, a breve, investimenti, vincolati).

## Brand Commitments
Il nome è «Budget casa». Il tono è italiano parlato, in prima persona plurale («Abbiamo risparmiato?»). Il carattere è caldo e domestico, da quaderno dei conti di casa, ma ordinato: i numeri devono restare netti.

## Evidence on Hand
Ci sono dati reali dal 2023 su Supabase, mentre i test usano CSV fittizi in handoff/dati. Non bisogna inventare cifre né aggiungere testimonianze.

## Product Principles
1. Prima la domanda di oggi: ogni schermata dice cosa fare o cosa sapere, non solo cosa mostrare.
2. Ogni numero si trova in un posto solo e torna con gli altri: una sola previsione di fine anno, una sola base dichiarata.
3. Il telefono viene prima: il pollice raggiunge le azioni principali e niente resta coperto o tagliato.
4. Gli errori si correggono sul posto, senza perdere quello che si è scritto.
5. La calma vince sull'allarme: il rosso si usa solo quando c'è un'azione possibile.

## Accessibility & Inclusion
Contrasto AA, aree di tocco di almeno 44 px e un significato che non passa mai dal solo colore. Ci sono il tema scuro e la modalità «riduci movimento».
