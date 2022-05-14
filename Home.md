# Introduzione

## Membri del team
| Nome | Cognome | Email | Github Account |
| ---------- | -------- | --------- | --------- |
| Simone | Brentan | simone.brentan@studenti.unitn.it | [sbrentan](https://github.com/sbrentan) |
| Matteo | Costalonga | matteo.costalonga@studenti.unitn.it | [wamuumu](https://github.com/wamuumu) |
| Giovanni | Lanaro| giovanni.lanaro-2@studenti.unitn.it | [lennyisNaN](https://github.com/lennyisNaN) |
| Alex | Reichert | alex.reichert@studenti.unitn.it | [Faerye0](https://github.com/Faerye0) |

## Idea del progetto
Il progetto è ideato per facilitare la compravendita di libri usati, agevolando gli studenti nella ricerca e nell’acquisto dei libri di testo per il nuovo anno scolastico. Si prevede come obiettivo la realizzazione di un servizio web per ottimizzare il processo di compravendita di libri usati per una scuola. Il servizio proposto offre la possibilità di poter preordinare i vari libri, mentre la raccolta dei libri, la vendita e la consegna dei soldi verrà gestita dai responsabili direttamente all’interno del complesso scolastico. Il prezzo dei libri varia in base alla condizione dell’usato.

## Links utili
* [Repository](https://github.com/sbrentan/melius)
* Apiary
* Heroku

***

# Generale

## Organizzazione del Repository
La struttura della repository sarà basata sul design Model-View-Controller (MVC). Questo pattern è ottimale in quanto permette di separare le responsabilità delle varie parti del servizio ed è molto semplice da mantenere. In particolare, si prevede la creazione delle seguenti sottocartelle:
* documents/: – contiene documenti utili (e.g. Milestone #4)
* app/: – contiene tutte le sottocartelle relative all'applicazione
  * controllers/: – definisce le varie routes e la loro logica
  * middlewares/: – processa le richieste prima che vengano gestite dai controller
  * models/: – rappresenta i dati e implementa la logica per gestirli
  * public/: – contiene tutti i file statici come immagini o fogli di stile 
  * views/: – fornisce i template che sono rendirizzati dalle routes del controller
  * app.js – inizializza l'effettiva app e unisce il tutto insieme
  * package.json – tiene traccia di tutti i pacchetti da cui l'applicazione dipende

## Strategia di Branching
Si prevede di utilizzare un Feature Branch Workflow in modo che la maggior parte delle feature implementate avranno un loro branch dedicato. Questa tecnica permette lo sviluppo in parallelo di una feature senza compromettere il codice sul main branch che conterrà solo codice funzionante.

## Backlog del Prodotto
Vedi [Milestone #4](https://github.com/sbrentan/melius/documents/Milestone_4.pdf)

## Definizione di "Done"
* Il codice è commentato adeguatamente
* Il codice è revisionato e testato da tutti i membri del team
* Il codice è testato per l'accessibilità
* La documentazione è scritta e revisionata
* Il codice è stato caricato e incorporato in un'unica versione finale

***

# Sprint #1

## Obiettivi dello sprint


