##   PROJECT CHARTER - SearchForYourMusic


##  _**A) IDEA (AZIENDA COMMITTENTE)**_

Lo scopo del progetto richiesto dall'azienda discografica InfoMaNoTech è facilitare la ricerca di una canzone e creare un'applicazione conveniente e facile da usare per gli utenti, fornendo la possibilità di ricercare attraverso il genere musicale, l'artista e il titolo della canzone.

Il sistema si basa su un database relazionale con le sue funzioni di ricerca delle diverse canzoni. Avremo un server di database che supporta moltissime canzoni con i rispettivi attributi di genere musicale,artista e titolo. 
Soprattutto, speriamo di offrire un'esperienza conveniente per l'utente, intuitiva e facile da usare.


***


##  _**B) RISULTATI ATTESI (AZIENDA COMMITTENTE)**_

* Efficienza ed intuitività nell'esecuzione delle ricerche, 
* Facilità e velocità nella ricerca della canzone interessata all'utente;
* Semplicità nella lettura delle informazioni riguardanti la canzone d'interesse;
* Interfaccia amichevole(user-friendly) resa tale da essere accessibile da tutti;
* I database contenenti i dati delle diverse canzoni dovrà essere consistente e sempre aggiornato;
* I database dovranno avere un'interfaccia grafica User-Friendly in modo da facilitarne l'aggiornamento e la gestione all'amministratore dell'azienda cliente.


***


##  _**C) OBIETTIVI/SPECIFICHE**_

**1.** Ricerca canzone attraverso genere musicale

    a. l'utente dovrà avere la possibilità di poter ricercare la canzone attraverso il filtro "genere musicale"

    b. verrà fornita una lista di tutte le canzoni che avranno come genere musicale quello inserito

    c. la lista dovrà essere presentata in ordine alfabetico

**2.** Ricerca canzone attraverso artista

    a. l'utente dovrà avere la possibilità di poter ricercare la canzone attraverso il filtro "artista"

    b. verrà fornita una lista di tutte le canzoni che avranno come artista quello inserito

    c. la lista dovrà essere presentata in ordine alfabetico

**3.** Ricerca canzone attraverso titolo

    a. l'utente dovrà avere la possibilità di poter ricercare la canzone attraverso il filtro "titolo"

    b. verrà fornita una lista di tutte le canzoni che avranno come titolo quello inserito

    c. la lista dovrà essere presentata in ordine alfabetico

**4.** Dovrà fornire maggiori informazioni sulla canzone selezionata

    a. dovrà fornire i restanti attributi 

    b. dovrà fornire l'anno di pubblicazione su youtube

    c. dovrà fornire il testo della canzone

    d. dovrà fornire il link di youtube della canzone desiderata, in modo da poterla ascoltare

**5.** SearchYourMusic

    a. logo del progetto in alto a destra del colore e font predefiniti.

    b. barra per la ricerca delle canzoni centrale del colore predefinito.

    c. la barra dovrà dare la possibilità di effettuare una ricerca attraverso dei filtri: genere musicale, artista, 
       titolo della canzone.

    d. "pulsante" per tornare indietro in modo da poter effettuare una nuova ricerca.



***


 ## _**D) ATTORI PRINCIPALI E LORO RUOLO (STAKEHOLDERs)**_

1. **_Project Manager:_** Barberio Gaia
2. **_Cliente:_** azienda discografica InfoMaNoTech
3. **_Sviluppatori:_** tutti i componenti dell'azienda TBT Spa
4. **_Autori documenti:_** tutti i componenti dell'azienda TBT Spa
5. **_Utenti:_** clienti che utilizzano l'applicazione


***


##  _**E) AMBITO DI PROGETTO**_

Il vincolo principale per l'azienda cliente è la qualità del prodotto finale. Per poter ottenere un lavoro di qualità saranno molto importanti i test che verranno eseguiti, il peer review del codice e la corretta documentazione del progetto.

Inoltre dovrà essere dedicata particolare attenzione alla GUI che dovrà rendere le varie operazioni degli utenti del sistema semplice ed intuitivo.

Inoltre, per non incorrere a insoddisfazioni dell'azienda cliente, verrà richiesta una approvazione della GUI e saranno comprese le dimostrazioni all'azienda cliente del sistema a compimento di ogni fase dello sviluppo del sistema.

* Amministrazione (gestione delle canzoni)
* Ricerca attraverso filtri
* Tornare alla pagina iniziale

Verranno fornite all'azienda cliente la documentazione per loro revisione durante le varie fasi di sviluppo.


Altri vincoli che l'azienda InfoMaNoTech ci ha imposto sono i seguenti:
* Interfaccia User-Friendly
* interfaccia grafica con background nero e con barra di ricerca delle canzoni centrale e di colore deepskyblu (#00bfff)
* logo (nome progetto) in alto a destra di colore deepskyblu (#00bfff) e di font Times New Roman.
* selezionando la canzone devono essere visualizzate maggiori informazioni (data di pubblicazione, link..)
* "pulsante" per tornare alla pagina iniziale 
* obbligatoria la connessione ad Internet per utilizzare l'app

_Tutti i vincoli sono emersi nelle riunioni fatte con l'azienda cliente, vedi [Verbali](https://github.com/TBT-Spa/GPO-Software-Project/wiki/Verbali)._

***



### WBS


![WBS project](https://user-images.githubusercontent.com/56298575/77265528-3a2e4e80-6c9d-11ea-9657-b9185fa4b684.png)



***

 ## _**F) PROCEDURE DI VERIFICA DELL'AVANZAMENTO DEI LAVORI**_

Si identificano le seguenti MILE STONE:

* Definizione richiesta cliente
* Project Charter
* Contratto
* Selezione team di sviluppo
* HLD Document
* Definizione Test di Sistema
* Manuali utenti/amministratore
* LLD Document
* Definizione Test funzionali
* Revisione LLD/Manuali
* Revisione codice/risultati test funzionali
* Revisione test di Sistema
* Stesura documentazione completa
* Dimostrazione cliente
* Installazione on site
* Consegna con dimostrazione 



***

## _**G) ANALISI RISORSE**_

In totale saranno disponibili 3 persone e ognuna di esse avrà più ruoli:

**Project Manager:** Barberio Gaia

**Tech Manager:** Barberio Gaia

**Lead Designer:** Barberio Gaia, Tosetti Davide, Tutino Marco

**Documentation Developer:** Barberio Gaia, Tosetti Davide, Tutino Marco

**Tester:** Tosetti Davide, Tutino Marco

**Back-end Developer:** Tosetti Davide, Tutino Marco

**Front-end Developer:** Barberio Gaia

**Full-Stack Developer :** Tosetti Davide, Tutino Marco


***

![ruoli](https://user-images.githubusercontent.com/56298575/77268188-69e15480-6ca5-11ea-9ed1-ca09e4e4912b.png)

***


## _**H) PIANIFICAZIONE TEMPORALE**_

![GANTT](https://user-images.githubusercontent.com/56298575/77374278-8f846180-6d6a-11ea-873f-c628194f1354.png)

***


##  _**I) ANALISI DEI RISCHI**_

I seguenti punti sono i probabili rischi che potrei incontrare:

* Mancanza di dettagli importanti causati da un'incomprensione o da una mancata richiesta specifica
* La qualità del prodotto finale potrebbe non soddisfare le aspettative del cliente
* Superamento dei tempi previsti a causa di cambi di idee improvvisi del cliente
* Superamento del budget causa spese impreviste
* Imprevisti tecnici (perdita di dati, errori..) 
* Problemi di salute (malattia sviluppatori)
* Calamita' naturali (corona virus)
* Inesperienza team di sviluppo

***

## _**J) ANALISI DEI COSTI**_

### _**Costi diretti**_

Supponiamo per semplicita' che

* i 3 membri del team siano pagati 25 Eur/ora.
* che ogni membro lavori 3 ore/gg per questo progetto
* la durata del progetto sia di 70 gg

_Costo Diretto =_ 25euro x 3ore x 70gg x 3membri = 15 750,00 Euro

![c diretti](https://user-images.githubusercontent.com/56298575/79449955-70cd5f80-7fe4-11ea-9185-7e7b2f101136.png)

### _**Costi indiretti**_

Supponiamo

**costo PC =** 1.200 Euro

**durata PC =** 5 anni = 60 mesi

**Durata progetto =** 3 mesi

**Costo PC =** 3pc x 1.200Euri x 3mesi / 60mesi = 180 Euro

Altri costi = 120 Euro

_Costi Indiretti =_ 180 + 120 = 300 Euro

![c,indiretti](https://user-images.githubusercontent.com/56298575/79449994-82af0280-7fe4-11ea-9fdb-94b5c70af5ff.png)

### _**Costo totale progetto**_
 
_Costo totale =_ 15 750,00 + 300 = 16 050,00 Euro

### _**Budget previsti**_

Da riservare a eventi catastrofici che comporterebbero spese impreviste.

_Budget stimato:_ € 20 000

![c tot](https://user-images.githubusercontent.com/56298575/79450038-95293c00-7fe4-11ea-97c8-c92b90386d07.png)

***

* [CliccareQui](https://github.com/TBT-Spa/GPO-Software-Project/wiki/Matrice-delle-responsabilit%C3%A0) per visualizzare la matrice delle responsabilità.