La **Client side** è composta da due classi:
* ClientRichiesta 
* ClientAscolto
* GUI

***
### ClientRichiesta 
_ClientRichiesta_ e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando. Utilizza una "Thread" per l'ascolto dei messaggi provenienti dal Server.

All'interno del main():
* prendere l'indirizzo IP del server dalla linea di comando;
* creazione socket;
* connessione concorrente al socket per ricevere i dati da Server;
* connessione al socket;
* scrittura del messaggio da spedire nel socket;
* chiusura socket.

***
### ClientAscolto
_ClientAscolto_ e' una classe "runnable" che serve ad agire quando il Client riceve testo dal Server.

All'interno della classe:
* connessione al socket per poter leggere i dati che arrivano al Client;
* avra' un metodo run() che eseguira' il codice del thread;
* scrittura sul terminale del risultato della ricerca ricevuto;
* termine connessione socket.

***
### GUI