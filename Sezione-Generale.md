# Organizzazione Repository

Per questo progetto abbiamo deciso di creare una repository condivisa su GitHub composta da due sub-modules, backend e frontend. Abbiamo diviso in base a frontend e backend, lavorando ognuno su un proprio branch per non interferire con il lavoro degli altri. 


# Strategia di Branching

Riguardo la strategia di branching, inizialmente, abbiamo diviso equamente il lavoro sviluppando integralmente quanto stabilito. Verso la conclusione dello sprint #1 ci siamo accorti che una strategia di branching sviluppata intorno alla singola funzionalità sarebbe stata una soluzione migliore. Per lo sprint #2 proseguiremo quindi utilizzando dei branches per singola funzionalità sia lato frontend che lato backend.

# Product Backlog

Total velocity = 42 <br/>
Approssimiamo a 3 ore ogni punto velocity  <br/>
quindi un estimate time di 126 ore

ID | NAME | USER STORY | HOW TO DEMO | IMPORTANCE | ESTIMATE
-- | -- | -- | -- | :---: | :---:
`1` | Login | Io come utente voglio effettuare il login in maniera tale da poter utilizzare il sistema GESTIO |   | 2 |  7
`2` | Logout | Io come utente posso effettuare il logout da sistema per uscire dalla sessione creata al momento del login |   | 1 |  8
`3` | Recupero credenziali | Io, come utente, voglio recuperare/reimpostare la password d’accesso al sistema per poter nuovamente effettuare l’accesso a GESTIO |   | 5 |  4
`4` | Modifica profilo aziendale | Io come Amministratore Aziendale voglio vedere una sezione per modificare i dati dell’azienda a me associata in maniera tale da modificarli all’occorrenza |   | 13 |  
`5` | Aggiunta Dipendenti | Io come utente voglio avere a disposizione una sezione per l’aggiunta di dipendenti all’organico aziendale |   | 10 |  5
`6` | Rimozione Dipendenti | Io come utente voglio avere a disposizione una sezione per la rimozione di dipendenti dal personale aziendale |   | 9 |  5
`7` | Modifica Informazioni Dipendente | Io come Amministratore Aziendale voglio poter modificare le informazioni inserite sul sistema riguardo un determinato dipendente |   | 14 |  3
`8` | Visualizza storico presenze | Come Amministratore Aziendale voglio poter vedere lo storico presenze dei dipendenti cercandoli tramite il loro identificativo univoco |   | 18 |  
`9` | Inserisci annuncio nella Bacheca Aziendale | Come Amministratore Aziendale voglio poter inserire nuovi annunci nella Bacheca Aziendale |   | 19 | 
`10` | Modifica annuncio già inserito nella Bacheca Aziendale | Come Amministratore Aziendale voglio poter modificare gli annunci già inserito nella Bacheca Aziendale |   | 20 | 
`11` | Bacheca Aziendale | Come utente (sia Amministratore aziendale che Dipendente), voglio poter leggere gli annunci presenti nella bacheca aziendale |   | 17 |  
`12` | Modifica Indirizzo Email | Come Dipendente voglio poter richiedere la modifica dell’indirizzo email associato al mio account sul sistema GESTIO |   | 16 |  
`13` | Timbratura Cartellino | Come Dipendente ho la necessità di timbrare l’inizio e la fine del mio turno lavorativo, segnando eventualmente se mi trovo in smart-working |   | 6 |  3
`14` | Gestione ferie lvl. 1 | Come Dipendente di livello 1 voglio poter richiedere ferie direttamente tramite il portale aziendale |   | 8 |  
`15` | Gestione Ferie lvl. 0 | Come Dipendente di livello 0 ho necessità di richiedere ferie e di poter approvare/negare le richieste ferie presentate dai miei colleghi |   | 7 |  
`16` | Notifica Malattia | Io come Dipendente voglio poter notificare i periodi di malattia direttamente attraverso il sistema GESTIO in maniera da avvisare automaticamente, all’occorrenza, gli altri dipendenti |   | 4 |  
`17` | Visualizza storico malattie | Come Dipendente voglio poter visualizzare lo storico dei miei periodi di malattia |   | 15 |  
`18` | Accesso Documenti Cloud Aziendale | Come Dipendente ho necessità un luogo dove poter cercare/condividere/scaricare documenti aziendali, per questo motivo ho necessità di un cloud aziendale condiviso con i colleghi |   | 3 |  
`19` | Contatta Colleghi | Io, in veste di Dipendente, ho bisogno di poter contattare i miei colleghi e cercare informazioni riguardo la loro presenza in ufficio |   | 11 |  
`20` | Visualizzazione menù del giorno | Come utente ho voglia di poter consultare il menù del giorno proposto dall’azienda di ristorazione |   | 23 |  2
`21` | Prenotazione consumazione mensa | Come utente voglio poter prenotare la consumazione direttamente dal sistema GESTIO senza dover contattare personalmente il servizio mensa |   | 22 |  5
`22` | Calendario Aziendale | Come Dipendente vorrei poter visualizzare un calendario aziendale in cui vedere i miei impegni legati all’ambito lavorativo |   | 12 |  
`23` | Gestione informazioni personali Dipendente | Come Dipendente voglio poter richiedere la modifica dei miei dati personali inseriti sul sistema GESTIO |   | 21 |  


# Definizione di "Done"

In nostro team ha utilizzato questi parametri, decisi in comune, per definire se una funzionalità viene considerata pronta:
- Un membro del team ha verificato la funzionalità del contenuto del commit
- Il codice è scritto e funzionante
- La funzionalità è documentata su Apiary
