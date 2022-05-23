# Introduzione

## Membri del team
| Nome | Cognome | Matricola | Github Account |
| ---------- | -------- | --------- | --------- |
| Simone | Brentan | 209151 | [sbrentan](https://github.com/sbrentan) |
| Matteo | Costalonga | 209131 | [wamuumu](https://github.com/wamuumu) |
| Giovanni | Lanaro| 209129 | [lennyisNaN](https://github.com/lennyisNaN) |
| Alex | Reichert | 209125 | [Faerye0](https://github.com/Faerye0) |

## Idea del progetto
Il progetto è ideato per facilitare la compravendita di libri usati, agevolando gli studenti nella ricerca e nell’acquisto dei libri di testo per il nuovo anno scolastico. Si prevede come obiettivo la realizzazione di un servizio web per ottimizzare il processo di compravendita di libri usati per una scuola. Il servizio proposto offre la possibilità di poter preordinare i vari libri, mentre la raccolta dei libri, la vendita e la consegna dei soldi verrà gestita dai responsabili direttamente all’interno del complesso scolastico. Il prezzo dei libri varia in base alla condizione dell’usato.

## Links utili
* [Swagger API](https://app.swaggerhub.com/apis-docs/sbrentan/Melius/1.0.0)

***

# Generale

## Organizzazione del Repository
La struttura della repository sarà basata sul design Model-View-Controller (MVC). Questo pattern è ottimale in quanto permette di separare le responsabilità delle varie parti del servizio ed è molto semplice da mantenere. In particolare, si prevede la creazione delle seguenti sottocartelle:
* documents/: – contiene documenti utili (e.g. Milestone #4)
* app/: – contiene tutte le sottocartelle relative all'applicazione
  * controllers/: – definisce le varie routes e la loro logica
     * api/: – contiene i controller che si interfacciano con il database e fornisco vari servizi
     * ui/: – contiene i controller relativi al frontend dell'applicazione (render di pagine) 
  * middlewares/: – processa le richieste prima che vengano gestite dai controller
  * models/: – rappresenta i dati e implementa la logica per gestirli
  * public/: – contiene tutti i file statici come immagini, fogli di stile e script 
  * views/: – fornisce i template che sono rendirizzati dalle routes del controller
  * app.js – inizializza l'effettiva app e unisce il tutto insieme
  * index.js – inizializza la connessione al database
  * package.json – contine tutte le dependencies che l'applicazione richiede

## Strategia di Branching
Si prevede di utilizzare un Feature Branch Workflow in modo che la maggior parte delle feature implementate avranno un loro branch dedicato. Questa tecnica permette lo sviluppo in parallelo di una feature senza compromettere il codice sul main branch che conterrà solo codice funzionante.

## Backlog del Prodotto
In questa sezione, viene ampliato il backlog del prodotto, inserendo i campi di demo e di stima.

**N.B.** Il campo importanza nel backlog del prodotto è stato inteso nel seguente modo:
* 1 = priorità più bassa
* 10 = priorità più alta

| ID| Nome | User Story | Demo | Importanza | Stima | 
| ---------- | -------- | --------- | --------- | --------- | --------- |
| 1 | Log in | Come utente, vorrei potermi registrare o accedere al servizio per sfruttare tutte le sue funzionalità | Dal form di registrazione / login, dopo aver inserito le informazioni richieste e aver premuto il pulsante Registra / Login, vengo rediretto alla homepage da loggato | 9 | 23 |
| 2 | Log out | Come utente, vorrei potermi disconnettere dal sito in sicurezza, così che i miei dati restino al sicuro | Tramite il pulsante Esci mi disconnetto dal servizio da qualsiasi pagina | 7 | 5 |
| 3 | Richiesta informazioni | Come utente, vorrei poter contattare un responsabile del servizio per richiedere informazioni in caso di necessità | Dal form di richiesta informazioni, dopo aver inserito la propria email, il proprio nome e il messaggio, tramite il pulsante Invia Domanda si richiede l'informazione | 2 | 8 |
| 4 | Visualizzazione profilo | Come utente, vorrei poter visualizzare il mio profilo per vedere i miei dati personali o, in particolar modo, i libri ordinati e/o messi in vendita | Dopo aver cliccato sull'icona dell'utente, vengono mostrate le informazione inerenti all'utente loggato | 4 | 10 |
| 5 | Modifica profilo | Come utente, vorrei poter modificare i dati personali del mio profilo e rimuovere eventuali prenotazioni errate  | Dopo avver cliccato sull'icona utente, si clicca sul pulsante Modifica Profilo e si inseriscono i nuovi dati | 3 | 13 |
| 6 | Visualizzazione catalogo | Come utente, vorrei poter visualizzare il catalogo dei libri in vendita che eventualmente possono essere ordinati tramite filtri di ricerca | Dalla barra di navigazione, dopo aver cliccato Catalogo, si accede alla pagina del catalogo che mostra i libri in vendita i quali possono essere filtrati | 10 | 23 |
| 7 | Visualizzazione dettaglio libro | Come utente, vorrei poter visualizzare maggiori informazioni su uno specifico libro al quale sono interessato | Dalla pagina di catalogo, è possibile cliccare su un libro per poter accedere alla pagina Dettaglio Libro che mostra informazioni inerenti al libro selezionato | 5 | 7 |
| 8 | Prenotazione libro | Come utente, vorrei poter prenotare dei libri dopo essermi autenticato | Dalla pagina Dettaglio Libro, è possibile prenotare il libro selezionato tramite il pulsante Prenota, previa autenticazione | 8 | 14 |
| 9 | Info di contatto | Come utente, vorrei poter visualizzare le informazioni di contatto e gli orari di disponibilità del servizio | Nella homepage del sito vengono mostrate le principali informazioni di contatto (e.g. orari, telefono, email, sede) | 1 | 4 |
| 10 | Dashboard | Come amministratore, vorrei poter gestire dati relativi a libri in vendita e utenti | Se l'utente loggato è un amministratore, è possibile accedere alla pagina Dashboard che permette di gestire gli utenti e i libri | 6 | 20 |

## Definizione di "Done"
* Il codice è commentato adeguatamente
* Il codice è revisionato e testato da tutti i membri del team
* Il codice è testato per l'accessibilità
* La documentazione è scritta e revisionata
* Il codice è stato caricato e incorporato in un'unica versione finale

***

# Sprint #1

## Obiettivo dello sprint
L'obbiettivo del primo sprint è quello di fornire all'utente un servizio basilare e funzionante. In particolare, quindi, si prevede la progettazione e lo sviluppo di:
* Log in / Log out
* Visualizzazione del catalogo
* Prenotazione di un libro

## Sprint Planning
Dal meeting è emerso che la parte di progettazione e di sviluppo delle API ha la priorità. La progettazione e lo sviluppo di un frontend per il servizio saranno le ultime parti a venire sviluppate.

Il backlog di inizio e fine sprint e le relative burndown charts sono disponibili al seguente link:
[Sprint #1 Backlog](https://docs.google.com/spreadsheets/d/1CjAxx0l3fHAq7lc2RQblDpH1WABBlxI5ZPnZ-tSSPTI/edit?usp=sharing)


## Test cases
* Tutti i metodi che richiedono autenticazione e i corretti permessi devono rispondere con errore 401 Non autorizzato in caso di token non valido o mancante
* POST /api/login con token errato o assente => 401
* GET /api/users => array di utenti in formato json
* POST /api/users con alcuni parametri mancanti => 400 richiesta errata
* GET /api/users/:id => utente in formato json
* GET-PUT-DELETE /api/users/:id con id errato => 404 utente non trovato
* GET /api/users/:id/reservations => array di utenti in formato json
* GET /api/users/:id/reservations/:id => utente in formato json
* GET-DELETE /api/users/:uid/reservations/:rid con uid errato => 404 utente non trovato
* GET-DELETE /api/users/:uid/reservations/:rid con rid errato => 404 prenotazione non trovata
* GET /api/books => array di libri in formato json
* POST /api/books con alcuni parametri mancanti => 400 richiesta errata
* GET /api/books/:id => libro in formato json
* GET-PUT-DELETE /api/books/:id con id errato => 404 libro non trovato
* GET /api/copies => array di copie di libri in formato json
* GET /api/copies/:id => copia di libro in formato json
* GET-PUT-DELETE /api/copies/:id con id errato => 404 copie di libro non trovata

[Test cases Sprint #1](https://docs.google.com/spreadsheets/d/11q-yV7niuDV-60didZrf4sCASql0HeZy9XUGxUK0rxg/edit?usp=sharing)


## Revisione dello Sprint
[Commenta aspetti rilevanti del meeting: sezione demo del backlog e discussione successiva al meeting]
* branch ui --> gui

## Raffinazione del Backlog del Prodotto
Durante lo sprint, ci siamo accorti che l'utente aveva la necessità di poter visualizzare il proprio profilo nel caso in cui volesse vedere le proprie informazioni o le proprie prenotazioni. Quindi abbiamo deciso di ampliare il backlog dello sprint inserendo la seguente user story nei goal dello sprint:

| ID| Nome | User Story | Demo | Importanza | Stima | 
| ---------- | -------- | --------- | --------- | --------- | --------- |
| 1 | Visualizzazione profilo | Come utente, vorrei poter visualizzare il mio profilo per vedere i miei dati personali o, in particolar modo, i libri ordinati e/o messi in vendita | Dopo aver cliccato sull'icona dell'utente, vengono mostrate le informazione inerenti all'utente loggato | 7 | 10 |

Il backlog di inizio e fine sprint e le relative burndown charts sono disponibili al seguente link:
[Sprint #1 Backlog](https://docs.google.com/spreadsheets/d/1CjAxx0l3fHAq7lc2RQblDpH1WABBlxI5ZPnZ-tSSPTI/edit?usp=sharing)

[Riportare variazione del product backlog + commenti inerenti]

## Retrospettiva dello Sprint
[commentare conclusione meeting, cosa ha funzionato e cosa no, dinamiche del gruppo, spunti per prossimo sprint]

***


