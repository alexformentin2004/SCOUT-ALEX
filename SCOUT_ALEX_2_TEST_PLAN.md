# SCOUT ALEX 2.0 — Professional Sport Edition

## Decisioni approvate
- Grafica chiara professionale, smartphone verticale, nessuno scroll nella schermata Scout.
- Due tocchi: fondamentale → qualità → salvataggio automatico → azzeramento selezione.
- Qualità dell'alzata non registrata.
- Timestamp video manuale / sincronizzazione iniziale.
- Dati locali e backup JSON/CSV.
- Attacco: `-` azione negativa senza errore diretto; `=` errore diretto e punto avversario.

## Funzioni
F01: archivio partite, creazione, selezione, modifica, eliminazione con conferma.
F02: cronologia filtrabile per partita e set; modifica fondamentale, qualità, set, timestamp; eliminazione singola.
F03: statistiche per partita e set, punti/attacchi, efficienza attacco = (punti diretti - errori diretti)/attacchi.
F04: esportazione CSV, backup JSON e importazione con conferma e validazione basilare.
F05: non implementata per decisione esplicita (qualità alzata esclusa).
F06: sincronizzazione video manuale per partita, calcolo timestamp da orologio; correzione manuale in cronologia.
F07: confronto percentuale punti attacco per set e partita, grafici a barre.

## Migrazione e protezione dati
La prima apertura legge `scout-alex-v2` se presente; altrimenti migra le azioni da `scout-alex-v1` in partite distinte. La chiave v1 non viene cancellata. Prima dell'uso su dati importanti, esportare un CSV dalla v1.

## Collaudo eseguito
Controllo statico: sintassi JavaScript valida; presenza dei flussi registrazione/reset, migrazione, archivio, modifica, JSON, timestamp, statistiche e confronti.
**Non eseguito:** test manuale su iPhone 18 Pro reale, verifica touch/safe area, test del service worker offline su Safari, import/export con file reale, verifica di migrazione con dati reali. Questi sono controlli necessari prima del merge su main.

## Rischi e limitazioni
- localStorage non sincronizzato tra dispositivi; cancellazione dati Safari può eliminare le registrazioni.
- Timestamp video sincronizzato al tempo trascorso: se metti in pausa il video, risincronizza.
- Le statistiche per i fondamentali diversi dall'attacco sono conteggi, non metriche avanzate.
- F05 esclusa per scelta progettuale.
- La grafica è responsive ma richiede verifica fisica sulla dimensione dello schermo di destinazione.

## Pubblicazione
La versione 2.0 si trova sul ramo `scout-alex-2-professional`. Non sostituire `main` prima dei test su dispositivo. La pubblicazione GitHub Pages su `main` resta la versione 1.
