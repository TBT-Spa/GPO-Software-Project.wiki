La **Server side** è composta da due classi:
* ServerTCP
* SocketWorker

***
### ServerTCP
La classe _ServerTCP_ attende le richieste di connessioni dai Clients e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione.

All'interno del main():
* poniamo il server in ascolto alla porta desiderata per i clients che richiedono connessione;
* creazione di una nuova connessione con un nuovo client;
* creazione un nuovo SocketWorker;
* generazione Thread e avvio/esucuzione del Worker nel Thread.

***
### SocketWorker
_SocketWorker_ è il programma che ha il compito di gestire e elaborare i testi ricevuti dai Clients e di inoltrare i risultati ottenuti dalle diverse interrogazioni eseguite al database.

All'interno della classe:
* connessione con il socket per ricevere e inviare il testo dai/ai Clients connessi;
* lettura del messaggio in entrata dal client;
* esecuzione del risultato in uscita dalle interrogazioni effettuate al database.

***




                   