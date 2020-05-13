La **Client side** è composta da due classi e un'interfaccia grafica:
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
La _Graphical User Interface(GUI)_ dovrà avere i seguenti requisiti:
* Interfaccia User-Friendly;
* interfaccia grafica con background nero e con barra di ricerca delle canzoni centrale e di colore deepskyblu (#00bfff);
* logo (nome progetto) in alto a destra di colore deepskyblu (#00bfff) e di font Times New Roman;
* selezionando la canzone devono essere visualizzate maggiori informazioni (data di pubblicazione, link..);
* "pulsante" per tornare alla pagina iniziale.

***
