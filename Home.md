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
* [Swagger API](https://app.swaggerhub.com/apis-docs/sbrentan/Melius/1.2.0)
* [Heroku](https://melius-is2.herokuapp.com/)

***

# Generale

## Organizzazione del Repository
La struttura della progetto sarà basata sul design Model-View-Controller (MVC). Questo pattern è ottimale in quanto permette di separare le responsabilità delle varie parti del servizio ed è molto semplice da mantenere. In particolare, si prevede la creazione delle seguenti sottocartelle:
* documents/: – contiene documenti utili (e.g. Milestone #4)
* app/: – contiene tutte le sottocartelle relative all'applicazione
  * controllers/: – definisce le varie routes e la loro logica
     * api/: – contiene i controller che si interfacciano con il database e fornisco vari servizi
     * ui/: – contiene i controller relativi al frontend dell'applicazione (render di pagine) 
  * middlewares/: – processa le richieste prima che vengano gestite dai controller
  * models/: – rappresenta i dati e implementa la logica per gestirli
  * public/: – contiene tutti i file statici come immagini, fogli di stile e script 
  * views/: – fornisce i template che sono reindirizzati dalle routes del controller
  * app.js – inizializza l'effettiva app e unisce il tutto insieme
* index.js – inizializza la connessione al database
* package.json – contiene tutte le dependencies che l'applicazione richiede
* config.js – contine tutte le variabili di configurazione 

## Strategia di Branching
Si prevede di utilizzare un Feature Branch Workflow in modo che la maggior parte delle feature implementate avranno un loro branch dedicato. Questa tecnica permette lo sviluppo in parallelo di una feature senza compromettere il codice sul main branch che conterrà solo codice testato e funzionante (i.e. versioni rilasciate).

## Backlog iniziale del Prodotto
In questa sezione, viene ampliato il backlog del prodotto, inserendo i campi di demo e di stima.

**N.B.** Il campo importanza nel backlog del prodotto è stato inteso nel seguente modo:
* 1 = priorità più bassa
* più il valore cresce, più l'item è considerato importante

| ID| Nome | User Story | Demo | Importanza | Stima (h) | 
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
L'obbiettivo del primo sprint è quello di fornire all'utente un servizio basilare e funzionale. In particolare, quindi, si prevede la progettazione e lo sviluppo di:
* Log in / Log out
* Registrazione
* Visualizzazione del catalogo
* Prenotazione di un libro

## Sprint Planning
Dal meeting è emerso che la parte di progettazione e di sviluppo delle API ha la priorità. La progettazione e lo sviluppo di un frontend per il servizio saranno le ultime parti a venire sviluppate.

Il backlog di inizio e fine del primo sprint e le relative burndown charts sono disponibili al seguente link:
[Sprint #1 Backlog](https://docs.google.com/spreadsheets/d/1CjAxx0l3fHAq7lc2RQblDpH1WABBlxI5ZPnZ-tSSPTI/edit?usp=sharing)


## Test cases

La tabella contenente i test cases è disponibile al seguente link: [Test cases Sprint #1](https://docs.google.com/spreadsheets/d/11q-yV7niuDV-60didZrf4sCASql0HeZy9XUGxUK0rxg/edit?usp=sharing)


## Revisione dello Sprint
In retrospettiva ci siamo accorti che la divisione dei vari branch non è stata ottimale. Nello specifico, il branch "ui" era stato creato troppo presto in contemporanea alla creazione del branch "api". Data l'esigenza di api già sviluppate per poter sviluppare e testare funzioni di user interface, abbiamo deciso di eliminare il branch "ui" e di sostituirlo più avanti con il branch "gui" ad api già ultimate.

## Raffinazione del Backlog del Prodotto
Durante lo sprint, ci siamo accorti che l'utente aveva la necessità di poter visualizzare il proprio profilo nel caso in cui volesse vedere le proprie informazioni o le proprie prenotazioni. Quindi abbiamo deciso di ampliare il backlog dello sprint inserendo la seguente user story nei goal dello sprint:

| ID| Nome | User Story | Demo | Importanza | Stima | 
| ---------- | -------- | --------- | --------- | --------- | --------- |
| 1 | Visualizzazione profilo | Come utente, vorrei poter visualizzare il mio profilo per vedere i miei dati personali e i libri ordinati | Dopo aver cliccato sull'icona dell'utente, vengono mostrate le informazione inerenti all'utente loggato | 7 | 10 |

Il backlog di inizio e fine sprint e le relative burndown charts sono disponibili al seguente link:
[Sprint #1 Backlog](https://docs.google.com/spreadsheets/d/1CjAxx0l3fHAq7lc2RQblDpH1WABBlxI5ZPnZ-tSSPTI/edit?usp=sharing)

## Retrospettiva dello Sprint
Abbiamo potuto notare come la divisione del lavoro non é sempre stata definita chiaramente e per questo cercheremo di dare più peso a questa suddivisone nel prossimo sprint.

***

# Sprint #2

## Obiettivo dello sprint
L'obbiettivo del secondo sprint è quello di migliorare l'interazione dell'utente con il sito. Inoltre si ha la necessità di implementare dei moduli per "facilitare" le operazioni degli amministratori. In particolare, quindi, si prevede la progettazione e lo sviluppo di:
* Form per la richiesta di informazioni
* Modifica profilo
* Visualizzazione dettaglio libro
* Dashboard per la gestione di utenti, libri e copie
* Gestione degli errori (i.e. gestione test cases)
* Unit testing delle API

## Sprint Planning
Dal meeting è emerso che, essendo la parte di API sviluppata e conclusa, l'obbiettivo per questo secondo sprint verte sulla gestione dell'interfaccia grafica per permettere all'utente di poter interagire al meglio con il servizio. Inoltre, è venuto a galla che gli amministratori necessitano di una dashboard per poter gestire il tutto al meglio, senza ogni volta dover interrogare il database. Si prevede una gestione generale degli errori con un feedback visivo.

Il backlog di inizio e fine del secondo sprint e le relative burndown charts sono disponibili al seguente link:
[Sprint #2 Backlog](https://docs.google.com/spreadsheets/d/15h6UthssAzyYyCNLAuqLyMbeYsWfxGxow0E6_rdBZic/edit?usp=sharing)


## Test cases

La tabella contenente i test cases per il secondo sprint è disponibile al seguente link: [Test cases Sprint #2](https://docs.google.com/spreadsheets/d/1JZ9bWkfZElbcmUHb1goadOwO9fCZKrATtGBujju6-cY/edit?usp=sharing)


## Revisione dello Sprint
Data l'esigenza di dover testare se le API fossero corrette o meno abbiamo creato il branch test e implementato i vari metodi. Inoltre si è discusso molto sulle modifiche da portare al sito per rendere il servizio molto più user-friendly e intuitivo per tutti. Sono anche state revisionate alcune API per poter eseguire i test e miglioramenti della UI.

## Raffinazione del Backlog del Prodotto
Durante il secondo sprint, ci siamo accorti che il servizio necessitava di migliorie generali per rendere più user-friendly e intuitiva l'interazione con il servizio offerto. Quindi abbiamo deciso di ampliare il backlog dello sprint inserendo o modificando le seguenti user story:

| ID| Nome | User Story | Demo | Importanza | Stima | 
| ---------- | -------- | --------- | --------- | --------- | --------- |
| 1 | Elimina profilo | Come utente, vorrei poter eliminare il mio profilo in caso di inattività o fine d'uso del servizio  | Dopo avver cliccato sul link del profilo, si clicca il pulsante Elimina Profilo e si conferma l'azione | 3 | 8 |
| 2 | Test cases | Come utente, vorrei ricevere feedback visivi in caso di successo o fallimento di un'operazione  | Dopo aver svolto certe operazioni, compare un popup che mi informa del successo o del fallimento della stess | 10 | 9 |


* Visualizzazione dettaglio libro --> Aggiunta della disponibilità delle copie rimaste e prezzo di partenza

Il backlog di inizio e fine del secondo sprint e le relative burndown charts sono disponibili al seguente link:
[Sprint #2 Backlog](https://docs.google.com/spreadsheets/d/15h6UthssAzyYyCNLAuqLyMbeYsWfxGxow0E6_rdBZic/edit?usp=sharing)

## Retrospettiva dello Sprint
In retrospettiva ci siamo accorti che abbiamo gestito molto meglio il lavoro sui vari branch. Le tecniche di communicazione tra i vari membri del team sono migliorate e il carico di lavoro assegnato ad ognuno è stato proporzionato in maniera equa.

***

# Sezione Finale

## Backlog finale del Prodotto

| ID| Nome | User Story | Demo | Importanza | Stima (h) | 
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
| 11 | Visualizzazione profilo | Come utente, vorrei poter visualizzare il mio profilo per vedere i miei dati personali e i libri ordinati | Dopo aver cliccato sull'icona dell'utente, vengono mostrate le informazione inerenti all'utente loggato | 7 | 10 |
| 12 | Elimina profilo | Come utente, vorrei poter eliminare il mio profilo in caso di inattività o fine d'uso del servizio  | Dopo avver cliccato sul link del profilo, si clicca il pulsante Elimina Profilo e si conferma l'azione | 3 | 8 |
| 13 | Test cases | Come utente, vorrei ricevere feedback visivi in caso di successo o fallimento di un'operazione  | Dopo aver svolto certe operazioni, compare un popup che mi informa del successo o del fallimento della stess | 10 | 9 |

## Diagramma di deploy

![Diagramma deploy drawio](https://user-images.githubusercontent.com/59065112/172366745-78c665b2-f85b-4673-9b22-d9d397bb0e80.png)


## CI / CD

Alla struttura base del progetto abbiamo aggiunto una cartella ```.github``` contenente il workflow da eseguire ad ogni push sul branch main. In particolare il workflow si occupa di eseguire i vari test sulle api tramite jest e infine esegue il deployment dell'applicazione su heroku.

## Stack tecnologico utilizzato

Per quanto riguarda i moduli software utilizzati:

* NodeJS
  * body-parser – modulo per la gestione del body delle richieste
  * dotenv – modulo per la gestione di variabili d'ambiente
  * supertest – modulo utilizzato per testare le api 
  * supertest-session – modulo utilizzato per testare le api
  * jest – modulo per la gestione dei vari test cases
  * ejs – modulo per la gestione di pagine dinamiche
  * express – web framework utilizzato
  * express-session – modulo per la gestione della sessione
  * jsonwebtoken – modulo per la gestione dell'autenticazione, in particolare creazione di token
  * md5 – modulo per cifrare dati sensibili (i.e. password)
  * mongodb – modulo per l'interazione con il database
  * mongoose – modulo che utilizza mongodb per interagire con il database 

Per vedere le versioni utilizzate, consultare ```package.json```. Inoltre, se si desidera testare il progetto in locale, fare riferimento alle istruzioni contenute nel readme.

## Conclusione

In conclusione, il progetto ci ha aiutato molto dal punto di vista collaborativo. Nonostante tutte le difficoltà ricoscontrate (e.g. creazione di branch inutilizzati, merge che creavano conflitti con il codice altrui e deployment dell'applicazione su heroku) siamo riusciti a concludere e a fornire un servizio web del tutto funzionante.