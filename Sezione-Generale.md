# Organizzazione Repository

Per questo progetto abbiamo deciso di creare una repository condivisa su GitHub composta da due sub-modules, backend e frontend. Abbiamo diviso in base a frontend e backend, lavorando ognuno su un proprio branch per non interferire con il lavoro degli altri. 


# Strategia di Branching

Riguardo la strategia di branching, inizialmente, abbiamo diviso equamente il lavoro sviluppando integralmente quanto stabilito. Verso la conclusione dello sprint #1 ci siamo accorti che una strategia di branching sviluppata intorno alla singola funzionalità sarebbe stata una soluzione migliore. Per lo sprint #2 proseguiremo quindi utilizzando dei branches per singola funzionalità sia lato frontend che lato backend.

# Product Backlog

Total velocity = 56 <br/>
Approssimiamo a 3 ore ogni punto velocity  <br/>
quindi un estimate time di 168 ore

ID | NAME | USER STORY | HOW TO DEMO | IMPORTANCE | ESTIMATE
-- | -- | -- | -- | :---: | :---:
`1` | Login | Io come utente voglio effettuare il login in maniera tale da poter utilizzare il sistema GESTIO | Per effettuare il login devo inserire l'username e la password sulla pagina di login del sistema, quindi cliccare il bottone Login  | 2 |  7
`2` | Logout | Io come utente posso effettuare il logout da sistema per uscire dalla sessione creata al momento del login | Per effettuare il logout devo cliccare sul menù a tendina in alto a destra e scegliere la voce "logout" dall'interfaccia proposta  | 1 |  8
`3` | Recupero credenziali | Io, come utente, voglio recuperare/reimpostare la password d’accesso al sistema per poter nuovamente effettuare l’accesso a GESTIO | Per recuperare le credenziali devo cliccare sul link "Password dimenticata?" presenta nella schermata di login, quindi inserire il nome utente associato alla password da modificare. A questo punto il sistema invia un'email all'indirizzo inserito, l'utente riceverà quindi un link a cui poter reimpostare la password | 5 |  4
`4` | Modifica profilo aziendale | Io come Amministratore Aziendale voglio vedere una sezione per modificare i dati dell’azienda a me associata in maniera tale da modificarli all’occorrenza | Per modificare il profilo aziendale l’Amministratore Aziendale deve accedere alla pagina “Modifica profilo aziendale” ed inserire nella casella di ricerca proposta la Partita IVA dell’azienda di cui modificare le informazioni, quindi premere sul bottone di ricerca, inserire i nuovi dati nei campi corretti mostrati a ricerca finita e confermare le modifiche effettuate con la pressione sull’apposito bottone.  | 13 |  
`5` | Aggiunta Dipendenti | Io come utente voglio avere a disposizione una sezione per l’aggiunta di dipendenti all’organico aziendale |  Per aggiungere un dipendente, l'Amministratore Aziendale deve cliccare sulla voce del menù corrispondente dalla barra laterale della propria area riservata. La schermata cambierà e l'utente potrà inserire i dati del dipendente da aggiungere al sistema. Quindi dovrà finalizzare l'aggiunta con un click sul bottone "Conferma" | 10 |  5
`6` | Rimozione Dipendenti | Io come utente voglio avere a disposizione una sezione per la rimozione di dipendenti dal personale aziendale | Riguardo la rimozione di un dipendente, l'Amministratore aziendale procede inserendo l'email del dipendente da rimuovere e clicca sul bottone "Rimuovi"  | 9 |  5
`7` | Modifica Informazioni Dipendente | Io come Amministratore Aziendale voglio poter modificare le informazioni inserite sul sistema riguardo un determinato dipendente | Per modificare le informazioni riguardo un dipendente, l'Amministratore aziendale deve inserire l'email del dipendente selezionato e inserire i nuovi campi, dunque confermare con un click sul bottone "Conferma"  | 14 |  3
`8` | Visualizza storico presenze | Come Amministratore Aziendale voglio poter vedere lo storico presenze dei dipendenti cercandoli tramite il loro identificativo univoco |   | 18 |  
`9` | Inserisci annuncio nella Bacheca Aziendale | Come Amministratore Aziendale voglio poter inserire nuovi annunci nella Bacheca Aziendale |   | 19 | 
`10` | Modifica annuncio già inserito nella Bacheca Aziendale | Come Amministratore Aziendale voglio poter modificare gli annunci già inserito nella Bacheca Aziendale | Per inserire un annuncio in bacheca l’Amministratore Aziendale deve recarsi sulla pagina Gestione Bacheca ed inserire il testo dell’annuncio e la data di scadenza, dunque premere sull’apposito bottone per inserire l’annuncio in bacheca  | 20 | 
`11` | Bacheca Aziendale | Come utente (sia Amministratore aziendale che Dipendente), voglio poter leggere gli annunci presenti nella bacheca aziendale |   | 17 |  
`12` | Modifica Indirizzo Email | Come Dipendente voglio poter richiedere la modifica dell’indirizzo email associato al mio account sul sistema GESTIO |   | 16 |  
`13` | Timbratura Cartellino | Come Dipendente ho la necessità di timbrare l’inizio e la fine del mio turno lavorativo, segnando eventualmente se mi trovo in smart-working | Io come dipendente, per timbrare il cartellino devo selezionare sul menù laterale la sezione "Timbratura Cartellino", quindi selezionare se sono in smart-working o meno (attraverso la checkbox apposita) e confermare cliccando il bottone "Timbra ingresso" o "Timbra uscita" in baso alla necessità  | 6 |  3
`14` | Gestione ferie lvl. 1 | Come Dipendente di livello 1 voglio poter richiedere ferie direttamente tramite il portale aziendale |  Il dipendente di livello 1 per richiedere le ferie deve selezionare dal menù laterale la sezione "Gestione Ferie", quindi selezionare le date di inizio e fine di permesso. Confermare poi tramite il bottone designato. | 8 |  3
`15` | Gestione Ferie lvl. 0 | Come Dipendente di livello 0 ho necessità di richiedere ferie e di poter approvare/negare le richieste ferie presentate dai miei colleghi | Il dipendente di livello 1 per richiedere le ferie deve selezionare dal menù laterale la sezione "Gestione Ferie", quindi selezionare le date di inizio e fine di permesso. Confermare poi tramite il bottone designato.  Inoltre ha la possiblità di visionare e accettare/rifiutare le richieste di ferie degli utenti di livello 1.  | 7 |  3
`16` | Notifica Malattia | Io come Dipendente voglio poter notificare i periodi di malattia direttamente attraverso il sistema GESTIO in maniera da avvisare automaticamente, all’occorrenza, gli altri dipendenti | Il dipendente per notificare un periodo di malattia deve selezionare dal menù laterale la sezione "Notifica Malattia",quindi selezionare le date di inizio e fine di permesso malattia e caricare il certificato che attesta la malattia. Confermare poi tramite il bottone designato.    | 4 |  3
`17` | Visualizza storico malattie | Come Dipendente voglio poter visualizzare lo storico dei miei periodi di malattia |   Per visualizzare lo storico dei periodi di malattia devo accedere all’apposita pagina per la richiesta ferie e mi verrà mostrato lo storico dei periodi di malattia senza necessità di effettuare altre operazioni | 15 |  
`18` | Accesso Documenti Cloud Aziendale | Come Dipendente ho necessità un luogo dove poter cercare/condividere/scaricare documenti aziendali, per questo motivo ho necessità di un cloud aziendale condiviso con i colleghi | Per visualizzare lo storico dei periodi di malattia devo accedere all’apposita pagina per la richiesta ferie e mi verrà mostrato lo storico dei periodi di malattia senza necessità di effettuare altre operazioni  | 3 |  
`19` | Contatta Colleghi | Io, in veste di Dipendente, ho bisogno di poter contattare i miei colleghi e cercare informazioni riguardo la loro presenza in ufficio |   | 11 |  
`20` | Visualizzazione menù del giorno | Come utente ho voglia di poter consultare il menù del giorno proposto dall’azienda di ristorazione |  Tramite la pagina principale il dipendente ha la possibilità di visionare il menù giornaliero del servizio esterno "mensa". Il menù è visionabile senza ulteriori azioni. | 23 |  2
`21` | Prenotazione consumazione mensa | Come utente voglio poter prenotare la consumazione direttamente dal sistema GESTIO senza dover contattare personalmente il servizio mensa | Il dipendente ha la possiblità di prenotare il servizio mensa tramite il bottone apposito collocato nella pagina principale. Di default la prenotazione non c'è.  | 22 |  5
`22` | Calendario Aziendale | Come Dipendente vorrei poter visualizzare un calendario aziendale in cui vedere i miei impegni legati all’ambito lavorativo |   | 12 |  
`23` | Gestione informazioni personali Dipendente | Come Dipendente voglio poter visionare i miei dati personali inseriti sul sistema GESTIO | Come dipendente, per vedere le mie informazioni salvate sul sistema GESTIO, posso recarmi sulla pagina apposita e mi verranno mostrati i miei dati personali registrati su GESTIO    | 21 |  


# Definizione di "Done"

In nostro team ha utilizzato questi parametri, decisi in comune, per definire se una funzionalità viene considerata pronta:
- Un membro del team ha verificato la funzionalità del contenuto del commit
- Il codice è scritto e funzionante
- La funzionalità è documentata su Apiary
