## Di cosa si tratta?
**High Level Design (HLD)** e’ un documento tecnico di progettazione che scompone il progetto da realizzare in blocchi definendone le _funzioni_ e le _interazioni_ per ognuno di essi.

Normalmente, quando viene assegnato un progetto, il Project Manager affida l’aspetto tecnico ad un individuo con esperienza nel settore, che poi, solitamente, farà da coordinatore del team di realizzazione. Il suo ruolo e’ il _“Lead Developer”_. Esso offre consulenze tecniche al Project Manager durante la pianificazione ma diventa attore principale durante la fase di progettazione.

Il primo documento tecnico che viene generato dal Lead Developer e’ il HLD. La suddivisione a blocchi era già stata fatta durante la pianificazione per la generazione della WBS, e per la previsione delle persone necessarie per la realizzazione e progettazione, necessarie per la stima dei costi; ma tale suddivisione era sommaria e comunque non formalizzata in un documento tecnico.

Con l’HLD il lead Developer definisce in modo _formale_ la suddivisione del prodotto da realizzare in blocchi. Questa suddivisione e individuazione delle varie funzionalità di ogni blocco, permette la _scelta_ dei componenti del team di sviluppo, che naturalmente, dovranno avere le competenze necessarie per svolgere il compito assegnato.

Una volta definite le **funzioni** e le **interazioni** di ogni blocco, e completata l’assegnazione delle responsabilità’, ogni membro del gruppo dovrebbe poter iniziare il proprio lavoro con una certa autonomia.

Una volta che i vari blocchi sono stati decisi, ci potranno essere delle specifiche aggiuntive, questa volta non dettate dalle esigenze del cliente, ma bensì’ da esigenze tecniche e scelte a cui tutto il team si dovrà’ allineare, come per esempio il linguaggio di programmazione.

***
# High Level Design Document - SearchForYourMusic

Per la realizzazione del nostro progetto sarà indispensabile costruire un'architettura di tipo **client/server**, in modo da evitare attacchi indesiderati. Inoltre per soddisfare le esigenze del cliente sarà presente una **GUI user-friendly** per semplificare la ricerca agli utenti. Infine servirà un protocollo di comunicazione **TCP/IP** per la nostra architettura ed, inoltre, verrà utilizzata la **crittografia asimmetrica** tramite l'algoritmo **RSA**.

## Suddivisione in Blocchi:

### Schema a blocchi
![Immagine](https://user-images.githubusercontent.com/56298575/82306902-f23b5780-99bf-11ea-8112-47a296e146af.png)


***
### Comunicazione
I **Clients** avviano la comunicazione con il **Server** attraverso il protocollo **TCP/IP** eseguendo una **richiesta** allo stesso Server. In seguito il Server, dopo aver accettato e ascoltato la richiesta, effettua delle **query**(interrogazioni) alla base di dati al fine di soddisfare la richiesta ricevuta. Al termine dell'interrogazione il Server **restituisce**(risponde) al Client il risultato della query: nel caso di esito negativo restituisce un **messaggio di errore.**

***

### Client 
Il lato Client dovrà avere i seguenti requisiti:

- Interfaccia User-Friendly;
- interfaccia grafica con background nero e con barra di ricerca delle canzoni centrale e di colore deepskyblu (#00bfff);
- logo (nome progetto) in alto a destra di colore deepskyblu (#00bfff) e di font Times New Roman;
- selezionando la canzone devono essere visualizzate maggiori informazioni (data di pubblicazione, link..);
- "pulsante" per tornare alla pagina iniziale.

La leadership dello sviluppo del front-end sarà affidato a **Barberio Gaia**.

***

### Server 
Il lato Server comprenderà un DataBase integrato e sempre aggiornato con le diverse informazioni necessarie. 
Dovrà rispettare i seguenti requisiti:

- Sviluppato attraverso il linguaggio di programmazione Java;
- supportato da qualunque sistema operativo;
- Gestione DataBase consistente e sempre aggiornato;
- Testato.

La leadership dello sviluppo del back-end verrà affidato a **Tosetti Davide** e **Tutino Marco**.

***

### Database

- Interfaccia grafica User-Friendly per poter aggiornare e gestire le informazioni contenute nella base di dati;

- Gestione delle tabelle (Modello logico):

    _Tabella TitoliCanzoni con attributi IdCanzone e Titolo;_

    _Tabella AutoriCanzoni con attributi IdCanzone e Autore;_

    _Tabella GeneriMusicali con attributi IdCanzone e GenereMusicale;_

    _Tabella AltreInformazioni con attributi IdCanzone, LinkYoutube, Testo e AnnoPubblicazione._

- Gestione delle query (interrogazioni);
- Gestione delle relazioni tra tabelle (vincoli d'integrità referenziale);
- Gestione dei dati.

La leadership della gestione del database verrà affidata a **Barberio Gaia**.