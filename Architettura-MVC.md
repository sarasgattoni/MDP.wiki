# Architettura MVC
## Struttura
La struttura adottata è quella del pattern Model-View-Controller, rendendo la parte grafica con JavaFX e la persistenza indipendenti.
## Model
* Il package `model` contiene lo stato e le regole principali del gioco: `Player`, `Presence`, `House`, `Room`, `GameState`, logica di movimento e motore di gioco.
* Il package `command` contiene le azioni eseguibili dal giocatore, divise tra azioni di esplorazione e azioni di combattimento contro la presence; ogni azione modifica il dominio attraverso un `GameState` e produce un `ActionResult`. 

Tutte le regole sono testabili senza l'avvio dell'interfaccia grafica.
## Controller
I controller collegano input grafico, sessione e viste:
* `GameController` traduce le interazioni durante la partita in `GameAction`.
* `MainMenuController`, `LeaderboardController` e `GameOverController` gestiscono le rispettive schermate.
* `GameSession` coordina creazione, caricamento, salvataggio e conclusione della partita.
* `GameSession` dipende da `SaveRepository` e `LeaderboardRepository`, non dalle  implementazioni concrete.
## View
Il package `view` contiene l'interfaccia JavaFX.
* `SceneNavigator` gestisce il passaggio tra menu, gioco, leaderboard e schermata finale.
* `GameView` compone i pannelli principali della schermata di gioco, mentre componenti come `ActionPanel`, `PlayerPanel`, `RoomPanel` e `HouseMapView` hanno responsabilità grafiche specifiche.

Le **view** possono leggere oggetti del dominio per rappresentarne lo stato, ma non contengono le regole che determinano l'esito delle azioni.
## Flusso di esecuzione di un'azione
1. l'utente seleziona una azione nella GUI;
2. `GameController` crea la relativa implementazione di `GameAction`;
3. `DefaultGameEngine` esegue l'azione sul `GameState`; se l'azione consuma il turno, `TurnProcessor` applica le regole di fine turno;
4. il valore dell'attenzione e il movimento della Presenza, fase e condizioni di fine partita vengono aggiornati;
5. il controller aggiorna la view con il nuovo stato e con il feedback prodotto.

Se una **Memory** richiede la scelta tra **Composure** e **Caution**, il motore sospende il completamento del turno fino alla risoluzione della decisione.
## Dipendenze
Le dipendenze principali sono orientate verso il dominio e verso contratti piccoli:
* `GameSession` → `SaveRepository`, `LeaderboardRepository`;
* `GameFactory` → `HouseLoader`;
* `TurnProcessor` → `AttentionPolicy`, `PresenceMovementStrategy`;
* `ShortestPathPresenceMovementStrategy` → `PathFinder`;
* `DefaultGameEngine` → `GameAction`, `TurnProcessor`.

Il **model** contiene lo stato e le regole del gioco e non dipende né dai controller né da JavaFX.

La **view** raccoglie gli input dell'utente e rappresenta lo stato corrente. Può leggere oggetti del dominio necessari alla presentazione, ma non implementa le regole che modificano lo stato del gioco.

Il **controller** svolge il ruolo di coordinamento tra i due livelli: traduce gli input della GUI in operazioni del dominio, richiede al motore di eseguirle e aggiorna successivamente la View.

Questo rende sostituibili alcune tecnologie e strategie senza modificare la logica che le utilizza.

## Funzionalità implementate
Il progetto implementa le seguenti funzionalità principali:

- esplorazione di una casa composta da stanze collegate;
- movimento del giocatore tra stanze adiacenti;
- ricerca delle stanze e distribuzione casuale dei contenuti;
- sistema di Lucidity, Composure e Caution;
- gestione del rumore e dell'Attention della Presence;
- movimento della Presence tramite percorso minimo;
- confrontation con le azioni Face Presence e Hide;
- sistema di Memory con scelta dell'attributo da incrementare;
- Listen con cooldown;
- Catch Breath come recupero condizionato;
- raccolta, piazzamento e attivazione delle decoy;
- salvataggio e caricamento della partita;
- leaderboard persistente;
- caricamento della struttura della casa da JSON;
- condizione di vittoria nella stanza finale tramite Speak Name;
- interfaccia grafica JavaFX per tutte le funzionalità disponibili.
