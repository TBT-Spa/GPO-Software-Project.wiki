Un **database** è un insieme di informazioni (o dati) strutturate in genere memorizzate elettronicamente in un sistema informatico. Di solito, il database viene controllato da un **sistema DBMS (Database Management System).** 
I dati all'interno dei tipi più comuni di database attualmente in funzione vengono generalmente presentati in righe e colonne contenute in una serie di tabelle per garantire l'efficienza di elaborazione e query dei dati. Tali dati possono poi essere facilmente visualizzati, gestiti, modificati, aggiornati, controllati e organizzati. La maggior parte dei database utilizza il **linguaggio SQL** (Structured Query Language) per scrivere i dati ed eseguirne le query.

***
Il **database** sarà in comunicazione con il server attraverso il protocollo di comunicazione **TCP/IP (Transfer Control Protocol)**,protocollo orientato alla connessione che trasferisce i dati in modo sicuro ed affidabile. 

 
La gestione delle tabelle (Modello logico) dovrà essere così strutturato:
*  _Tabella TitoliCanzoni con attributi IdCanzone e Titolo;_
*  _Tabella AutoriCanzoni con attributi IdCanzone e Autore;_
*  _Tabella GeneriMusicali con attributi IdCanzone e GenereMusicale;_
*  _Tabella AltreInformazioni con attributi IdCanzone, LinkYoutube, Testo e AnnoPubblicazione._

Sul database sarà possibile effettuare:
* Gestione delle query (interrogazioni);
* Gestione delle relazioni tra tabelle (vincoli d'integrità referenziale);
* Gestione dei dati.

Inoltre bisognerà realizzare Interfaccia grafica User-Friendly per poter aggiornare e gestire le informazioni contenute nella base di dati.

***
