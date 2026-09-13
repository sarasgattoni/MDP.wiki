# Scelte di design
## Casa definita esternamente tramite JSON
La struttura della casa non è costruita direttamente nel codice Java, ma viene descritta nel file `house.json` e caricata attraverso `HouseLoader`.
Questa scelta separa due responsabilità differenti:

- il codice Java definisce come funziona una casa;
- il file JSON definisce quale casa viene utilizzata nella partita.

In questo modo modificare collegamenti, nomi o caratteristiche delle stanze non richiede di riscrivere la logica del grafo.
L'implementazione concreta `JsonHouseLoader` è inoltre nascosta dietro l'interfaccia `HouseLoader`, così `GameFactory` non dipende direttamente dal formato JSON.
La casa mantiene comunque una struttura fissa durante una partita. Questa scelta è intenzionale: il giocatore può imparare progressivamente la disposizione degli ambienti, mentre la casualità viene introdotta attraverso contenuti e posizione della Presence.

## Struttura fissa e contenuti randomizzati
Le stanze ricercabili sono note, ma il loro contenuto viene distribuito casualmente all'inizio della partita.
Questa soluzione cerca un equilibrio tra prevedibilità e rigiocabilità: una distribuzione completamente fissa avrebbe reso ogni partita troppo prevedibile.

Per questo motivo:

* la topologia della casa resta stabile;
* le ricompense delle stanze ricercabili cambiano;
* la posizione iniziale della Presence è variabile anche se limitata al piano superiore della casa, introducendo ulteriore imprevedibilità

Il giocatore può quindi, ogni volta che inizia una nuova partita, conoscere la casa senza conoscere in anticipo l'esito di ogni ricerca.

## Valori di bilanciamento centralizzati in GameSettings
Soglie, rumori, quantità di contenuti, valori iniziali e altri parametri di gameplay sono raccolti in `GameSettings`.
La motivazione principale è evitare valori numerici sparsi nelle singole azioni.
Per esempio, `SearchAction` non dovrebbe decidere autonomamente quanto rumore produce una ricerca: utilizza il valore configurato nelle impostazioni; questo permette di modificare il bilanciamento senza cambiare la responsabilità delle classi che implementano le regole.
La scelta facilita anche i test, perché rende esplicito quali valori appartengono alla configurazione del gioco e quali invece alla logica dell'azione.

## Azioni del giocatore modellate come oggetti

Le azioni sono rappresentate tramite `GameAction`.

Con le azioni modellate come oggetti:
* il controller esprime l'intenzione del giocatore;
* l'azione contiene la regola specifica;
* `DefaultGameEngine` può eseguire azioni diverse attraverso lo stesso contratto;
* `ActionResult` rappresenta in modo uniforme l'esito dell'esecuzione.

Questo mantiene il controller focalizzato sul coordinamento e rende più semplice aggiungere nuove azioni.

## Separazione tra esecuzione dell'azione e completamento del turno
Una azione non gestisce direttamente tutte le conseguenze globali del turno: per esempio `SearchAction` determina l'esito della ricerca e il rumore prodotto, ma non decide autonomamente come si muove la Presence, il completamento del turno è responsabilità di `TurnProcessor`.
La separazione è stata scelta perché elementi come:

* Attention;
* movimento della Presence;
* cambio di fase;
* controllo delle condizioni di fine partita;
* avanzamento del contatore dei turni;

sono conseguenze del turno nel suo complesso, non responsabilità di una singola azione; in questo modo si evita di duplicare la stessa logica in `MoveAction`, `SearchAction`, `ListenAction` e nelle altre azioni.

## Search: il tiro determina il rumore, non il successo della ricerca
La Search non può fallire nel senso tradizionale: se la stanza è ricercabile, il giocatore scopre comunque ciò che contiene però essa viene effettuata sempre con un tiro basato su Caution, che determina invece se la ricerca viene svolta silenziosamente.

Caution rappresenta quindi la capacità del giocatore di agire con prudenza:

* se la prova riesce, la Search produce `0` noise;
* se fallisce, il contenuto viene comunque ottenuto, ma la Search produce il rumore configurato.

## Face Presence e Hide sono volutamente asimmetriche
In una prima versione, Face e Hide erano troppo simili: entrambe consistevano principalmente in un tiro seguito da una modifica alla Presence e sono state quindi differenziate.

### Face Presence
Face è l'opzione più aggressiva ma con meno probabilità di avere successo.
In caso di successo:
* il giocatore mantiene la propria posizione;
* la Presence viene respinta;
* durante il normale comportamento l'Attention viene azzerata.

Il giocatore sceglie quindi di affrontare direttamente il pericolo per ottenere un vantaggio maggiore.

### Hide
Hide è l'opzione difensiva ma con più probabilità di successo.
In caso di successo:

* il giocatore fugge in una stanza adiacente valida;
* la Presence rimane nella stanza del confronto;
* l'Attention non viene modificata.

La differenza è intenzionale: Hide permette di sopravvivere al confronto, ma non elimina il problema rappresentato dalla Presence.
La stanza finale viene inoltre esclusa dalle possibili destinazioni di fuga finché il giocatore non possiede tutte le Memory. Questo evita di utilizzare Hide come scorciatoia per superare la condizione necessaria al finale.

## Fallimento delle confrontation e Catch Breath
Un fallimento durante Face o Hide riduce la Lucidity; la perdita non può però essere compensata liberamente in qualsiasi momento.
Dopo un fallimento viene abilitata una singola opportunità di `Catch Breath, la quale richiede:

* una precedente confrontation fallita;
* Attention pari a zero;
* Lucidity inferiore al massimo.

Questa scelta impedisce di usare il recupero come azione ripetibile senza rischio; narrativamente rappresenta il momento in cui il personaggio riesce a recuperare il controllo soltanto dopo essersi realmente trovato in pericolo.
Dal punto di vista del gameplay crea inoltre una relazione tra confronto, Attention e recupero.

## Listen utilizza un cooldown
Listen è una azione silenziosa e fornisce informazioni utili sulla Presence, che però più essere effettuata con dei vincoli: dato che ha l'effetto di abbassare l'Attention della Presenza, dopo l'utilizzo, il giocatore deve eseguire un certo numero di azioni prima che Listen torni disponibile.

## Congelamento di Attention durante l'attività di decoy
Durante l'attività di un decoy, per garantire l'efficacia della trappola per la Presence, le regole cambiano in questo modo:
- l'Attention mantiene il valore precedente;
- non aumenta a causa delle azioni del giocatore;
- non diminuisce nei turni silenziosi;
- la stanza bersaglio diventa quella della decoy;
- la Presence segue una strategia di movimento dedicata.

Alla fine dell'effetto viene ripristinato il normale comportamento utilizzando il valore di Attention precedente.
La decoy quindi non modifica permanentemente lo stato di allerta della Presence lo sospende temporaneamente, spostandola quasi immediatamente nella stanza dove è presente il decoy e bloccandola lì per il numero configurato di turni, assicurando il vantaggio al giocatore.

### Arrivo alla decoy e turni di permanenza
Il turno in cui la Presence raggiunge la stanza della decoy non viene conteggiato come primo turno di permanenza; i turni configurati rappresentano quindi turni completi trascorsi nella stanza dopo l'arrivo.
Questa scelta permette al giocatore di ricevere effettivamente il numero di turni di distrazione previsto dalla configurazione.

## BFS per il movimento della Presence
La casa è un grafo non pesato: attraversare un collegamento tra due stanze ha sempre lo stesso costo: per questo motivo `BfsPathFinder` utilizza Breadth-First Search.

BFS è stato scelto perché:

* trova il percorso minimo in numero di stanze;
* non richiede pesi o euristiche;
* ha complessità `O(V + E)`;
* è semplice da verificare e testare.

## EmptyContent invece di null
Una stanza ricercabile può non contenere una ricompensa, ma invece di rappresentare questa situazione con `null`, viene utilizzato `EmptyContent`, applicando il Null Object Pattern.
Il vantaggio è che il codice di ricerca può trattare tutti i contenuti attraverso lo stesso contratto, senza introdurre controlli come:
`if (content != null)` in diversi punti del progetto.

## Persistenza dietro repository

Il controller non salva direttamente file JSON o oggetti serializzati, utilizza invece:
* `SaveRepository`;
* `LeaderboardRepository`.

Questa scelta permette di distinguere la necessità applicativa dalla tecnologia utilizzata, ad esempio `GameSession` deve sapere che una partita può essere salvata, ma non deve conoscere come viene rappresentata su disco:
* i salvataggi utilizzano Java Serialization;
* la leaderboard utilizza JSON tramite Gson.

Le implementazioni possono quindi essere sostituite in futuro senza modificare la logica della sessione.

## Meccanismi di estensione

Il progetto prevede punti di estensione specifici senza richiedere modifiche diffuse al codice esistente.

- Una nuova azione può essere implementata aggiungendo una nuova `GameAction`.
- Una nuova strategia di movimento della Presence può implementare `PresenceMovementStrategy`.
- Un differente algoritmo di ricerca del percorso può implementare `PathFinder`.
- Una nuova politica di Attention può implementare `AttentionPolicy`.
- Una diversa sorgente della casa può implementare `HouseLoader`.
- Una diversa tecnologia di salvataggio può implementare `SaveRepository`.
- Una diversa tecnologia per la classifica può implementare `LeaderboardRepository`.
- Nuovi contenuti ricercabili possono implementare `RoomContent`.

La separazione del dominio da JavaFX permette inoltre di realizzare in futuro una diversa interfaccia utente mantenendo invariata gran parte della logica di gioco.


