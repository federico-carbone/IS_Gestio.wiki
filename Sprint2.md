
# Goal
L'obiettivo del secondo sprint è stato quello di sviluppare la restante parte delle funzionalità previste in fase di progettazione,quali:
* La modifica del profilo aziendale
* Visualizza storico presenze (?)
* Modifica annuncio inserito in bacheca
* Bacheca aziendale
* Modifica indirizzo email
* Visualizza storico malattie (?)
* Contatta colleghi (?)
* Calendario aziendale (?)
* Gestione informazioni personali dipendente

(-----------------------scegliere sotto o sopra----------------------)

* L'utente potrà: aggiungere e modificare un annuncio inserito in bacheca, Modificare il proprio indirizzo email
* L'amministratore aziendale potrà: modificare il profilo aziendale, visualizzare lo storico presenze 



(TODO----------------- VA DETTO CHE NON FACCIAMO DELLE COSE es. Cloud Aziendale)

# Sprint planning
I nostri meeting erano giornalieri. Ogni daily scrum dava possibilità ad ogni membro del gruppo di condividere il suo stato del lavoro e riportare talora le difficoltà riscontrate. Le interazioni tra i membri del team sono state frequenti per chiarire dubbi.
Come per lo sprint precedente si è deciso di iniziare sviluppando le funzionalità più significative dell'applicativo. Il problema relativo alle nuove tecnologie utilizzate è stato drasticamente ridotto se confrontato con quello rilevato nello Sprint #1 in seguito a una maggiore esperienza e familiarità. 

Il tempo stimato per ogni task è segnato nel [Product Backlog](https://github.com/fedebone00/IS_Gestio/wiki/Sezione-Generale#product-backlog). TODO------------

Di seguito un breve riassunto dei daily scrum (la programmazione è stata la medesima dello sprint precedente in quanto abbiamo trovato un buon equilibrio all'interno del gruppo):

* meeting #1-#3:   divisone delle mansioni e scelta dei framework di backend e frontend
* meeting #4-#6:   inizio dei lavori e scelta delle prime implementazioni
* meeting #7-#10:  discussione dei problemi insorti e nuove scelte implementative
* meeting #10-#14: riassunti generali e ultime modifiche

Sprint duration: 24/05/2022 - 06/06/2022

[Tabella Sprint Backlog](https://github.com/fedebone00/IS_Gestio/wiki/Sprint-Backlog) TODO-----------------------------------

ID | User story | Hours expected | Hours used
-- | -- | -- | --
1 | Come Dipendente ho la necessità di timbrare l’inizio e la fine del mio turno lavorativo, segnando eventualmente se mi trovo in smart-working | 9 | 4
2 | Io come utente voglio avere a disposizione una sezione per l’aggiunta di dipendenti e rimozione dei dipendenti all’organico aziendale | 30 | 10
3 | Come Dipendente di livello 1 voglio poter richiedere ferie direttamente tramite il portale aziendaleCome Dipendente di livello 0 ho necessità di richiedere ferie e di poter approvare/negare le richieste ferie presentate dai miei colleghi | 18 | 5
4 | Io come utente voglio effettuare il login in maniera tale da poter utilizzare il sistema GESTIO | 21 | 15
5 | Come Dipendente voglio poter visualizzare lo storico dei miei periodi di malattia | 9 | 4
6 | Come utente ho voglia di poter consultare il menù del giorno proposto dall’azienda di ristorazione | 6 | 3
7 | Come utente voglio poter prenotare la consumazione direttamente dal sistema GESTIO senza dover contattare personalmente il servizio mensa | 15 | 8
8 | Io, come utente, voglio recuperare/reimpostare la password d’accesso al sistema per poter nuovamente effettuare l’accesso a GESTIO | 15 | 10

## Burn Down Chart

![BurnDownChart](https://i.imgur.com/2n2mHRA.png) TODO-----------------------------------


# Test cases

[Link a Google Spreadsheet](https://docs.google.com/spreadsheets/d/1-qxZWnlyzTibLQxTnWPV0VYEotBFqA31OYwoX2Vb8z4/edit?usp=sharing) TODO -------------

Number | Description | Test case data | Preconditions | Dependencies | Expected result | Actual result | Notes
-- | -- | -- | -- | -- | -- | -- | --
1 | Login con utente non registrato | Invia una richiesta POST a /api/v1/login con campi email e password | utente non registrato |   | errore |   |  
2 | Login con utente registrato | Invia una richiesta POST a /api/v1/login con campi email e password | utente registrato e password corretta |   | login corretto |   |  
3 | Login con credenziali errate | Invia una richiesta POST a /api/v1/login con campi email e password errati | utente registrato e password errata |   | errore |   |  
4 | Sign up con email | Invia una richiesta POST a /api/v1/users con campi email e nuova password | email non già registrata |   | sign up corretto |   |  
5 | Sign up con email già registrata | Invia una richiesta POST a /api/v1/users con campi email e nuova password | email già registrata |   | errore |   |  
6 | Timbratura in entrata/uscita | Invia una richiesta POST a /api/v1/timbratura con campi tipo, data,ora,smartworking e id | utente loggato |   | timbratura corretta |   |  
7 | Modifica timbratura | Invia una richiesta PATCH a /api/v1/timbratura con campi da modificare | utente loggato e role AA |   | Modifica timbratura corretta |   |  
8 | Cancellazione timbratura | Invia una richiesta DELETE a /api/v1/timbratura con campo id | utente loggato e role AA |   | Cancellazione timbratura corretta |   |  
9 | Lista tutti i dipendenti | Invia una richiesta GET a /api/v1/dipendente | utente loggato |   | Lista dei dipendenti |   |  
10 | Aggiungi dipendenti | Invia una richiesta POST a /api/v1/dipendente con campi email, nome,cognome e livello | utente loggato e role AA |   | Aggiunta di un dipendente |   |  
11 | Modifica anagrafica dipendente | Invia una richiesta PATCH a /api/v1/dipendente/:id con i campi che si vogliono modificare | utente loggato e role AA |   | Modifica dell'anagrafica dipendente |   |  
12 | Inserimento id sbagliato per modifica dipendente anagrafica | Invia una richiesta PATCH a /api/v1/dipendente/:id con i campi che si vogliono modificare ma id sbagliato | utente loggato ma id sbagliata |   | Errore |   |  
13 | Lista tutte le ferie prese | Invia una richiesta GET a /api/V1/ferie | utente loggato |   | Lista delle ferie |   |  
14 | Richiedi ferie | Invia una richiesta POST a /api/v1/ferie con i campi dataInizio, dataFine,id e motivazione | utente loggato |   | Richiesta mandata correttamente |   |  
15 | Richiedi ferie con i campi sbagliati o vuoti | Invia una richiesta POST a /api/v1/ferie con i campi sbagliati | utente loggato ma i campi sbagliati |   | Errore mentre si prenotava |   |  
16 | Rimuovi delle ferie non esistenti | Invia una richiesta DELETE a /api/v1/timbratura con campi giusti ma ad un id non esistente | utente loggato ma id non esistente |   | Errore nella cancellazione dell'id |   |  
17 | Richiedi permesso di malattia | Invia una richiesta POST a /api/v1/malattia con i campi dataInizio e dataFine. Inoltre upload del certificato medico | utente loggato |   | Richiesta andata a buon fine, upload riuscito |   |  
18 | Modifica un permesso di malattia di un utente che non l'ha richiesto | Invia una richiesta PATCH a /api/v1/malattia con tutti i campi riempiti | Utente loggato e id sbagliato |   | errore, id non ha richiesto il permesso |   |  
19 | Visiona il menu del giorno | Invia una richiesta GET a /api/v1/menu | Utente loggato, visiona il campo menu |   | Lista del menu giornaliero |   |  
20 | Il servizio esterno mensa carica un menu due volte nella stessa data | Invia una richiesta POST a /api/v1/menu con i campi giusti tranne "data" | Il campo data è rindondante |   | Errore, un menu esiste già in questa data |   |  
21 | Rimozione di un menu per id | Invia una richiesta DELETE a /api/v1/menu contente l'id del menu | l'id del menu è valido |   | messaggio: menu eliminato |   |  
22 | Utente non prenota il posto mensa | L'utente di default non ha la prenotazione in mensa | Il valore di prenotazione è impostato a false |   | nessuna prenotazione |   |  
23 | Utente ha prenotato il posto mensa ma decide di rinunciare | Invia una richiesta PATCH a /api/v1/prenotamensa/:id con il campo prenotazione cambiato | utente loggato |   | messaggio:success |   |  
24 | Utente ha dimenticato le credenziali di accesso ma immette la email errata e non esistente | Invia una richiesta POST a /api/v1/recuperocredenziali con il campo email errato | Utente non ricorda la password |   | Nessun utente trovato con questa email |   |  
25 | Utente ha dimenticato le credenziali di accesso, riceve la email di modifica password ma recupera il link troppo tardi (10 min) | Invia una richiesta POST /api/v1/recupercredenziali?t="TOKEN" ma il token ormai è scaduto | Utente ha provato a cliccare il link per cambiare la password |   | Errore: token scaduto |   |  
26 | AA prova ad aggiungere un nuovo dipendente ma usando una email già esistente | Invia una richiesta POST a /api/v1/users con campi email e nuova password | Utente loggato e role AA. Email già esistente |   |   |   |  



# Sprint review

Lo Sprint review è un momento importante alla fine dello sprint in quanto serve a informare il cliente su:
- quanto è stato fatto
- quanto non è stato fatto
- cosa è stato aggiunto allo sprint
- cosa è stato rimosso dallo sprint

Come fatto per lo Sprint #1, il cliente è stato informato tramite l'ausilio di demo riguardo lo stato attuale del sistema. Il team di sviluppo ha ricevuto feedback dal cliente e risolto le criticità portate all'attenzione dal cliente, un esempio di modifica è il cambiamento della pagina di rimozione dipendenti in cui l'utente desiderava prima cercare il dipendente per email e poi rimuoverlo solo se effettivamente il dipendente fosse stato quello desiderato. Di conseguenza è stata inserita una casella di testo in cui inserire l'email del dipendente da cercare, una volta effettuata la ricerca le informazioni verranno mostrate all'utente che potrà decidere se rimuovere il dipendente cliccando un apposito bottone presente nella pagina.
La durata del meeting è stata di circa un'ora.

# Product backlog refinement
Abbiamo modificato alcune user story in modo da garantire al nostro utente funzionalità migliorate anche se non inserite nei backlog precedenti, un esempio è la modifica della pagina di modifica dei dati aziendali riprogettata similmente a quanto visto in precedenza per la pagina di rimozione dipendenti.

# Sprint retrospective

Nello Sprint retrospective il team si è incontrato per discutere del lavoro svolto durante lo sprint #1. Si è discusso riguardo le criticità rilevate durante il tempo di sviluppo ed è emerso che la strategia di branching utilizzata può essere migliorata. Chiaramente sono emersi anche molti aspetti positivi, ad esempio è stato osservato che la velocità del team è stata maggiore rispetto a quella previsto. 
In conclusione, per lo sprint #2 il team ha deciso di utilizzare un'altra strategia di branching basando lo sviluppo sulle singole funzionalità. TODO ----------