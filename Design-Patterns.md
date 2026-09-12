# Design Patterns
## Command 
Il pattern è stato applicato per la **gestione delle azioni** effettuate dal giocatore.
`GameAction` rappresenta il contratto comune delle azioni. Le implementazioni concrete includono:
* `MoveAction`
* `SearchAction`
* `ListenAction`
* `CatchBreathAction`
* `PlaceDecoyAction`
* `ActivateDecoyAction`
* `FacePresenceAction`
* `HideAction`
* `SpeakNameAction`

`DefaultGameEngine` riceve una `GameAction`, la esegue e completa il turno senza dover conoscere i dettagli interni di ogni azione.
## Strategy
Il pattern è stato applicato per la gestione della **logica di movimento** della Presence e per la gestione della logica di **Attention**.
### Movimento
* `PresenceMovementStrategy` definisce il comportamento di movimento della Presence.
* `ShortestPathPresenceMovementStrategy` implementa il movimento normale, mentre `DecoyAwarePresenceMovementStrategy` aggiunge il comportamento speciale della decoy.

La strategia relativa alla decoy compone quella standard: quando nessuna decoy è attiva delega il movimento normale; quando una decoy suona controlla direttamente il percorso verso la stanza bersaglio.
### Attention
* `AttentionPolicy` separa dal `TurnProcessor` la regola che determina come cambia l'Attention.
* `StandardAttentionPolicy` applica la regola standard: un turno silenzioso riduce l'Attention, mentre un turno rumoroso la aumenta e aggiorna la sorgente del rumore.
## Template Method
Il pattern è stato utilizzato per gestire **famiglie di azioni**.
* `AbstractExplorationAction` e `AbstractConfrontationAction` contengono la sequenza comune di validazione.

Il metodo pubblico `execute` controlla fase, stato della partita e decisioni pendenti; solo dopo invoca il metodo `perform`, implementato dalla sottoclasse, in questo modo le regole comuni non vengono duplicate in ogni azione.
## Factory
Il pattern è stato applicato per la **costruzione della partita**.
`GameFactory` centralizza la costruzione dell'object graph del gioco.
Carica la casa, distribuisce i contenuti, crea Player e Presence e collega componenti come:
* `BfsPathFinder`
* strategie di movimento;
* `StandardAttentionPolicy`;
* `TurnProcessor`;
* `DefaultGameEngine`.

Le classi del dominio non devono quindi conoscere come l'intero sistema viene assemblato.



