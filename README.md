# SCOUT ALEX — Light Sport Edition

PWA per scouting individuale della pallavolo, ottimizzata per l'utilizzo verticale su smartphone.

## Funzioni
- Seleziona un fondamentale e poi una qualità: **salvataggio immediato**, senza pulsante di conferma.
- Dopo il salvataggio, la selezione si azzera.
- Sei fondamentali con etichette e simboli personalizzati.
- Partita e set, annullamento ultima azione, statistiche di conteggio, esportazione CSV.
- Dati salvati **solo nel browser del dispositivo** tramite localStorage, senza sincronizzazione. Esporta regolarmente i CSV: cancellare i dati del browser può eliminare lo scout.
- Manifest e service worker per installazione e utilizzo offline dopo il primo caricamento.

## Pubblicazione su GitHub Pages
Repository → Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.

URL prevista: https://alexformentin2004.github.io/SCOUT-ALEX/

## Verifica su iPhone
Aprire il sito in Safari, usare Condividi → Aggiungi alla schermata Home. Verificare che tutti i controlli operativi siano visibili senza scorrimento. Le dimensioni effettive dell'iPhone 18 Pro non sono state ancora collaudate fisicamente.

## Limiti attuali
Statistiche riepilogative per fondamentale; non ancora presenti analisi avanzate per singola partita/set, valutazione della qualità dell'alzata o sincronizzazione cloud.
