# Responsabilità delle classi e delle interfacce

## Motore e stato

| Classe / interfaccia | Responsabilità |
| --- | --- |
| `GameState` | Mantiene lo stato mutabile della partita: Player, Presence, fase, turni, decoy, cooldown e condizioni di fine gioco. |
| `GameEngine` | Definisce il contratto per l'esecuzione delle azioni di gioco. |
| `DefaultGameEngine` | Esegue una `GameAction` e delega il completamento del turno a `TurnProcessor`. |
| `TurnProcessor` | Applica le regole globali di fine turno: Attention, movimento della Presence, fase e condizioni di fine gioco. |
| `GameSettings` | Centralizza i parametri di configurazione e bilanciamento. |
| `GameFactory` | Composition root che costruisce e collega le dipendenze necessarie a una partita. |

## Player e Presence

| Classe / interfaccia | Responsabilità |
| --- | --- |
| `Player` | Rappresenta il giocatore, la sua posizione, statistiche e inventario. |
| `PlayerStats` | Gestisce Lucidity, Composure e Caution rispettandone i limiti. |
| `PlayerInventory` | Mantiene gli oggetti posseduti dal giocatore. |
| `Presence` | Rappresenta posizione e Attention della Presence. |
| `PresenceStateResolver` | Traduce il livello di Attention nello stato comportamentale della Presence. |

## Movimento

| Classe / interfaccia | Responsabilità |
| --- | --- |
| `PathFinder` | Definisce il contratto per il calcolo di un percorso tra stanze. |
| `BfsPathFinder` | Calcola il percorso minimo nel grafo della casa tramite BFS. |
| `PresenceMovementStrategy` | Definisce il contratto del movimento della Presence. |
| `ShortestPathPresenceMovementStrategy` | Applica il normale movimento verso la sorgente del rumore. |
| `DecoyAwarePresenceMovementStrategy` | Gestisce il comportamento speciale della Presence durante una decoy attiva. |

## Azioni

| Classe / interfaccia | Responsabilità |
| --- | --- |
| `GameAction` | Contratto comune delle azioni eseguibili dal giocatore. |
| `MoveAction` | Sposta il giocatore in una stanza adiacente valida. |
| `SearchAction` | Risolve la ricerca di una stanza e determina se produce rumore. |
| `ListenAction` | Fornisce informazioni sulla Presence e gestisce l'utilizzo dell'azione. |
| `CatchBreathAction` | Recupera Lucidity quando le condizioni di recupero sono soddisfatte. |
| `PlaceDecoyAction` | Piazza una decoy consumandola dall'inventario. |
| `ActivateDecoyAction` | Attiva una decoy precedentemente piazzata. |
| `FacePresenceAction` | Risolve il confronto aggressivo basato su Composure. |
| `HideAction` | Risolve la fuga basata su Caution. |
| `SpeakNameAction` | Verifica le condizioni e conclude la partita con una vittoria. |

## Casa e contenuti

| Classe / interfaccia | Responsabilità |
| --- | --- |
| `House` | Espone il contratto della struttura della casa. |
| `DefaultHouse` | Memorizza stanze e collegamenti del grafo. |
| `Room` | Rappresenta una stanza e il relativo stato di esplorazione. |
| `HouseLoader` | Definisce il caricamento della struttura della casa. |
| `JsonHouseLoader` | Costruisce la casa a partire dal file JSON. |
| `RoomContent` | Contratto comune dei contenuti ricercabili. |
| `MemoryContent` | Gestisce il recupero di una Memory. |
| `MedicineContent` | Recupera Lucidity. |
| `DecoyContent` | Aggiunge una decoy all'inventario. |
| `EmptyContent` | Null Object che rappresenta una ricerca senza ricompensa. |

## Persistenza

| Classe / interfaccia | Responsabilità |
| --- | --- |
| `SaveRepository` | Contratto per salvataggio, caricamento ed eliminazione della partita. |
| `SerializedSaveRepository` | Implementa i salvataggi tramite Java Serialization. |
| `LeaderboardRepository` | Contratto per la classifica. |
| `JsonLeaderboardRepository` | Implementa la leaderboard tramite JSON e Gson. |
| `PersistenceException` | Uniforma gli errori provenienti dalla persistenza. |

## Controller e View

| Classe | Responsabilità |
| --- | --- |
| `GameSession` | Coordina il ciclo di vita della partita e l'accesso alla persistenza. |
| `GameController` | Traduce gli input della GUI in azioni del dominio e aggiorna la schermata di gioco. |
| `MainMenuController` | Coordina le operazioni disponibili nel menu principale. |
| `LeaderboardController` | Coordina caricamento e visualizzazione della leaderboard. |
| `SceneNavigator` | Gestisce la navigazione tra le schermate JavaFX. |
| `GameView` | Compone la schermata principale della partita. |
| `ActionPanel` | Visualizza e abilita le azioni disponibili al giocatore. |
| `PlayerPanel` | Visualizza statistiche e informazioni sul giocatore. |
| `RoomPanel` | Visualizza informazioni e feedback relativi alla stanza corrente. |
| `HouseMapView` | Rappresenta graficamente la casa e lo stato esplorato. |