# Persistenza
La persistenza è separata dal resto dell'applicazione attraverso interfacce dedicate. Le eccezioni di I/O vengono esposte al resto del programma tramite `PersistenceException`.

## Struttura della casa
La casa viene definita nella risorsa:

`src/main/resources/data/house.json`

`JsonHouseLoader` implementa `HouseLoader`, legge il JSON con Gson, valida i dati e costruisce gli oggetti `Room` e i collegamenti del `DefaultHouse`.
Il caricamento tramite interfaccia permette di sostituire in futuro la sorgente dei dati senza modificare `GameFactory`.

## Salvataggio della partita
`SaveRepository` definisce il contratto per:

* verificare la presenza di un salvataggio;
* salvare un `GameState`;
* caricarlo;
* eliminarlo.

`SerializedSaveRepository` usa Java Serialization per memorizzare l'intero `GameState`.

Le directory necessarie vengono create automaticamente; non è consentito salvare mentre è presente una decisione del giocatore ancora pendente, perché il turno non è stato completato.

## Leaderboard
`LeaderboardRepository` definisce le operazioni sulla classifica.
`JsonLeaderboardRepository` usa Gson e salva le `LeaderboardEntry` in formato JSON. Se il file non esiste, la leaderboard viene considerata vuota.
Le entry vengono ordinate secondo il comparatore di ranking definito dal modello.

## Coordinamento
`GameSession` dipende dalle interfacce `SaveRepository` e `LeaderboardRepository`.

Quando una partita termina con una vittoria:

1. viene creata una `LeaderboardEntry`;
2. il risultato viene registrato;
3. l'eventuale salvataggio della partita conclusa viene eliminato.

Quando si carica un salvataggio, `GameFactory` ricrea i componenti non persistiti del motore attorno al `GameState` deserializzato.

## File di runtime
I dati prodotti durante l'esecuzione, ad esempio:


* `data/savegame.bin`
* `data/leaderboard.json`

sono file di runtime e non fanno parte del sorgente versionato.

La definizione della casa, invece, è una risorsa dell'applicazione e viene versionata nel repository.

