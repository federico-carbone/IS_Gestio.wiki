
# Goal
L'obiettivo del secondo sprint è stato quello di sviluppare la restante parte delle funzionalità previste in fase di progettazione, quali:
* La modifica del profilo aziendale
* La visualizzazione dello storico presenze
* L'inserimento di un annuncio in bacheca
* La visualizzazione della Bacheca aziendale
* La visualizzazione dello storico malattie
* La possibilità di modificare l'indirizzo email dei dipendenti

In realtà il team si è reso conto che le seguenti funzionalità non sarà possibile implementarle in questo secondo sprint a causa di tempistiche e difficoltà implementative con i framework scelti: 
* Gestione informazioni personali dipendente
* Contatta colleghi
* Calendario aziendale
* Modifica annuncio inserito in bacheca
* Gestione cloud aziendale


# Sprint planning
I nostri meeting erano giornalieri. Ogni daily scrum dava possibilità ai membri del team di condividere lo stato del lavoro e riportare le difficoltà riscontrate. Le interazioni tra i membri del team sono state frequenti per chiarire eventuali dubbi.
Come per lo sprint precedente si è deciso di iniziare sviluppando le funzionalità più significative dell'applicativo. Il problema relativo alle nuove tecnologie utilizzate è stato leggermente ridotto se confrontato con quello rilevato nello Sprint #1 in seguito a una maggiore esperienza e familiarità. 

Il tempo stimato per ogni task è segnato nel [Product Backlog](https://github.com/fedebone00/IS_Gestio/wiki/Sezione-Generale#product-backlog).

Di seguito un breve riassunto dei daily scrum (la programmazione è stata simile a quella dello sprint precedente in quanto abbiamo trovato un buon equilibrio all'interno del gruppo):

* meeting #1-#2:   divisone delle mansioni e scelta dei framework di backend e frontend
* meeting #3-#5:   inizio dei lavori e scelta delle prime implementazioni
* meeting #6-#9:  discussione dei problemi insorti e nuove scelte implementative
* meeting #10: riassunti generali e ultime modifiche

Sprint duration: 24/05/2022 - 07/06/2022

[Tabella Sprint Backlog con Burndown chart](https://docs.google.com/spreadsheets/d/1Ano80JgMZgc4vaahZpbIAnFiA151dpuC8Rne9KMdPC0/edit?usp=sharing)


# Test cases (Sprint #2)

[Link a Google Spreadsheet](https://docs.google.com/spreadsheets/d/1-qxZWnlyzTibLQxTnWPV0VYEotBFqA31OYwoX2Vb8z4/edit?usp=sharing) 

Number | Description | Test case data | Preconditions | Dependencies | Expected result | Actual result | Notes
-- | -- | -- | -- | -- | -- | -- | --
27 | AA o DIP visualizzano le informazioni della bacheca | Invia una richiesta GET a /api/v1/bacheca | Utente loggato, role AA o DIP0/1. Schermata area personale |   | Lista i dati in bacheca |   |  
28 | AA aggiunge nuove informazioni in bacheca | Invia una richiesta POST a /api/v1/bacheca | Utente loggato e role AA. I campi sono riempiti a dovere |   | Messaggio:Succesfully inserted announcement |   |  
29 | AA aggiunge nuove informazioni a bacheca ma dimenticando alcuni campi essenziali | Invia una richiesta POST a /api/v1/bacheca | Utente loggato e role AA. I campi NON sono riempiti a dovere/dimenticati |   | Messaggio:Errore |   |  
30 | AA modifica le informazioni di un annuncio già esistente in bacheca | Invia una richeista PATCH a /api/v1/bacheca/:id | Utente loggato e role AA. L'id deve appartenere ad un annucio esistene |   | Mesaggio:Successo |   |  
31 | AA prova a modificare le informazioni di un annuncio NON esistente in bacheca | Invia una richiesta PATCH a /api/v1/bacheca/:id | Utente loggato e role AA. L'id non esiste |   | Messaggio:not found |   |  
32 | AA o DIP visualizzano le informazioni riguardanti l'azienda in cui lavorano | Invia una richiesta GET a /api/v1/infoazienda/bypiva | Utente loggato e rola AA o DIP0/1. Le informazioni devono esistere |   | Lista le informazioni della compagnia specifica (P.IVA) |   |  
33 | AA immette le informazioni della azienda | Invia una richiesta POST a /api/v1/infoazienda | Utente loggato, role AA e i campi sono tutti inseriti |   | Messaggio:Successo |   |  
34 | AA cambia le informazioni | Invia una richiesta PATCH a /api/v1/infoazienda/:id | Utente loggato, rola AA e id esistente |   | Messaggio:successo |   |  
35 | AA prova ad eliminare le informazioni della azienda con un id sbagliato | Invia una richiesta DELETE a /api/v1/infoazienda/:id | Utente loggato, role AA  e id non esistente |   | Mesasggio:errore |   |  





# Sprint review

Lo Sprint review è un momento importante alla fine dello sprint in quanto serve a informare il cliente su:
- quanto è stato fatto
- quanto non è stato fatto
- cosa è stato aggiunto allo sprint
- cosa è stato rimosso dallo sprint

Come fatto per lo Sprint #1, il cliente è stato informato tramite l'ausilio di demo riguardo lo stato attuale del sistema. Il team di sviluppo ha ricevuto feedback dal cliente e risolto le criticità portate all'attenzione dal cliente, un esempio di modifica è il cambiamento della pagina di rimozione dipendenti in cui l'utente desiderava prima cercare il dipendente per email e poi rimuoverlo solo se effettivamente il dipendente fosse stato quello desiderato. Di conseguenza è stata inserita una casella di testo in cui inserire l'email del dipendente da cercare, una volta effettuata la ricerca le informazioni verranno mostrate all'utente che potrà decidere se rimuovere il dipendente cliccando un apposito bottone presente nella pagina.
La durata del meeting è stata di circa un'ora.

# Product backlog refinement
Abbiamo modificato alcune user story in modo da garantire al nostro utente funzionalità migliorate anche se non inserite nei backlog precedenti, un esempio è la modifica della pagina di modifica dei dati aziendali riprogettata similmente a quanto visto in precedenza (nella sezione "Sprint review") per la pagina di rimozione dipendenti.

# Sprint retrospective

Nello Sprint retrospective il team si è incontrato per discutere del lavoro svolto durante lo sprint #1. Si è discusso riguardo le criticità rilevate durante il tempo di sviluppo ed è emerso che la strategia di branching utilizzata può essere migliorata. Chiaramente sono emersi anche molti aspetti positivi, ad esempio è stato osservato che la velocità del team è stata maggiore rispetto a quella previsto. 
In conclusione, per lo sprint #2 il team ha deciso di utilizzare un'altra strategia di branching basando lo sviluppo sulle singole funzionalità. TODO ----------

# Diagramma infrastrutturale del deploy finale -----TODO
* sviluppo CI/CD
* Diagramma infrastrutturale


# Conclusioni
Alla fine non tutta l'applicazione è stata implemantata, le API sono state documentate utilizzando apiary, è stato fatto il deploy del sistema su Heroku per quanto riguarda il backend, e su Netlify (?) per quanto concerne il frontend. 
La parte di testing ha richiesto più tempo di quanto previsto, in quanto le API hanno subito delle piccole modifiche.
Lato frontend il sistema non è totalemente completo, mentre lato backend si, abbiamo preferito implementare prima un backend solido e successivamente concentrarci sulla parte di interazione con l'utente.