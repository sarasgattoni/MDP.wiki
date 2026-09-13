# The House That Listens - Wiki
The House That Listens è un gioco di ruolo ispirato all'horror e al concetto di escape room, sviluppato in Java 25 con JavaFX per il corso di Metodologie di Programmazione dell'Università di Camerino.
Il gioco prevede un giocatore principale che entra in una casa abbandonata che lo intrappola al suo interno, costringendolo ad esplorare le sue stanze in cerca di una via d'uscita; esso è caratterizzato da tre statistiche, Lucidità, Composure e Caution, che determinano la vita del giocatore e le abilità che possiede durante la sessione di gioco. Durante l'esplorazione della casa il giocatore ha l'obiettivo di trovare tre frammenti di memorie che saranno necessari per scappare dalla casa, ma sarà ostacolato da una presenza misteriosa che risiede nella casa e cercherà di impedire la sua fuga; la presenza è caratterizzata da una soglia di attenzione che determina il suo movimento verso il giocatore, e che può aumentare ogni volta che il giocatore compie specifiche azioni che producono rumore come spostarsi o cercare oggetti in una stanza.
## Indice
* [[Architettura MVC]] - criterio di suddivisione, dipendenze e flusso
* [[Modello di Dominio]] - giocatore, presenza, casa, contenuti, turni e azioni
* [[Design Pattern]] - scelta di determinati design pattern e motivazione
* [[Persistenza]] - modalità di caricamento della casa e salvataggi
* [[Scelte di Design]] - regole del gioco e relative scelte progettuali
* [[Uso di AI]] - descrizione dettagliata di come l'AI è stata utilizzata durante lo sviluppo
## Struttura Package
Il codice è contenuto nel base package `it.unicam.cs.mpgc.rpg125676`, che contiene:
* `command` - azioni del giocatore, divise tra esplorazione e confronto con la Presence.
* `controller` - controller JavaFX e servizio `GameSession`, che coordina il ciclo di vita della partita.
* `model` - dominio del gioco: contenuti, entità, stato, motore, movimento, casa e leaderboard.
* `persistence` - implementazioni per salvataggi, leaderboard e caricamento della casa.
* `view` - interfaccia JavaFX, componenti grafici, navigazione e supporto alla presentazione.
* `App` e `Main` - punti di ingresso dell'applicazione.

## Come eseguire l'applicazione:
Il requisito principale è Java 25; non è necessario installare manualmente JavaFX in quanto è gestito da Gradle.
* Build: `.\gradlew build`
* Test: `.\gradlew test`
* Avvio: `.\gradlew run`

