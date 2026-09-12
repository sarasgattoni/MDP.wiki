# Modello di Dominio
## Player
`Player` mantiene la posizione corrente, le statistiche e l'inventario.
Le statistiche principali sono:
* **Lucidity** - risorsa di sopravvivenza mentale; se raggiunge zero la partita termina.
* **Composure** - utilizzata per affrontare direttamente la Presence con `Face Presence`.
* **Caution** - utilizzata per avere più successo con l'azione di `Hide` e per tentare una Search silenziosa.

Le Memory recuperate permettono al giocatore di migliorare Composure o Caution. Il relativo turno resta sospeso finché la scelta non viene risolta.
`PlayerInventory` mantiene gli oggetti raccolti, tra cui le decoy.
## Presence
`Presence` possiede una posizione e un valore di **Attention**.
`PresenceStateResolver` interpreta l'Attention per determinare lo stato della Presence e la velocità di movimento. Il percorso viene calcolato tramite `PathFinder`, la cui implementazione standard è `BfsPathFinder`.
Quando **Player** e **Presence** occupano la stessa stanza, il gioco entra nella fase di confronto.
## Casa e Stanze
La casa è modellata come un grafo di `Room`.
`House` espone le operazioni necessarie al dominio, mentre `DefaultHouse` mantiene stanze e collegamenti. La struttura viene letta da `house.json`, quindi la topologia non è codificata direttamente nelle regole di gioco.
Le stanze possono avere **ruoli differenti**, ossia esistono stanze in cui si può o meno effettuare una ricerca di oggetti o stanze da cui si può generare la Presence inizialmente.
## Contenuti delle stanze
Le stanze ricercabili ricevono contenuti distribuiti casualmente all'inizio della partita.
I principali tipi sono:
* `Memory` - incrementa il numero di ricordi recuperati e richiede la scelta dell'attributo da migliorare;
* `Medicine` - recupera Lucidity;
* `Decoy` - aggiunge un oggetto all'inventario che può essere piazzato e attivato a piacere del giocatore; esso, quando attivato, produce rumore, attirando la presenza in una stanza vuota in modo ingannevole;
* `EmptyContent` — rappresenta una ricerca senza ricompensa.

`RoomContentFactory` crea il set di contenuti e `ContentDistributor` lo distribuisce nelle stanze ricercabili.
### Decoy
Rappresenta un oggetto che produce **rumore** (carillon, radio..) che può essere piazzato e poi attivata in un secondo momento. Quando suona l'Attention rimane congelata e la Presence viene attirata verso la stanza contenente il Decoy alla velocità massima configurata; una volta raggiunta la stanza la Presenza vi rimane per un numero di turni stabilito in configurazione, e allo scadere viene ripristinato il normale comportamento della Presence con il valore di Attention precedente.
## Rumore e Attention
Le azioni compiute dal giocatore durante un turno possono produrre rumore e influire sulla soglia di attenzione della Presenza secondo questo criterio:
* un turno silenzioso **riduce** Attention;
* un turno rumoroso **aumenta** l'Attention;
* l'ultima stanza che è stata fonte di un rumore sarà il **bersaglio** verso cui la Presenza si muove.

I valori di bilanciamento sono centralizzati in `GameSettings`.
## Confronto con Presence
Durante una confrontation il giocatore ha due approcci distinti:
* **Face Presence** usa Composure: in caso di successo il giocatore resta nella stanza e la Presence viene respinta;
* **Hide** usa Caution: in caso di successo il giocatore fugge in una stanza adiacente valida e la Presence rimane nella stanza del confronto.
Un fallimento riduce la Lucidity e abilita una singola opportunità futura di `Catch Breath`.

## Turni e Engine
La logica per la gestione dei turni e di una partita è contenuta in queste classi:
* `GameState` rappresenta lo stato mutabile di una singola partita: entità, fase, stato finale, turni, bersaglio del rumore, cooldown di Listen, possibilità di recupero e decoy piazzata.
* `DefaultGameEngine` esegue le azioni e delega a `TurnProcessor` il completamento dei turni consumati.
* `TurnProcessor` coordina Attention, movimento della Presence, condizioni di fine partita, sincronizzazione della fase e avanzamento del contatore dei turni.
## Fine della partita
Il giocatore perde quando la Lucidity raggiunge zero.
Per vincere deve recuperare tutte le Memory, raggiungere la stanza finale e usare `Speak Name`. 
Una vittoria conclusa viene registrata nella leaderboard.




