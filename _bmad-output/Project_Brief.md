# Pidelo — Project Brief iniziale

*Documento di partenza per ripianificare da zero lo sviluppo della piattaforma. È il riferimento da cui partire per la fase successiva: la definizione delle funzionalità di ciascuna app. Lettori: il titolare e Claude Code. Fonte: le risposte del titolare in `Risposte_Project_Brief.md`.*

---

## 1. Perché serve questo progetto

Pidelo consegna a domicilio cibo dei ristoranti di Corralejo da tre anni. Ogni giorno, dalle 12 all'1.30, gestisce 20–30 ordini da 20–30 ristoranti. Gli ordini arrivano dal sito e per telefono. L'impresa è gestita da due soci, che fanno tutto: amministrano, consegnano e sono i proprietari.

Il sistema su cui si appoggia oggi è di un fornitore esterno. Copre soltanto il sito per i clienti, la ricezione degli ordini e dei pagamenti online, la gestione di ordini e menu e l'invio di notifiche ed email. Il resto del lavoro passa da telefonate, WhatsApp e un'app di supporto scritta dal titolare, che si appoggia al pannello del fornitore:

- l'ordine al ristorante;
- l'assegnazione delle consegne;
- il coordinamento tra chi consegna.

Il problema non è il costo, circa 500 € l'anno. Il problema è che il sistema **non si può modificare né estendere**. Le esigenze dell'impresa vanno oltre ciò che il fornitore offre. I dati appartengono al fornitore e si esportano solo in parte, i menu per niente. Ogni miglioramento del servizio e ogni crescita dell'impresa si scontra con un sistema che non è suo.

Il progetto serve a portare l'intero ciclo, dall'acquisto del cliente alla consegna, su una piattaforma di proprietà di Pidelo. Così l'impresa ottiene tre cose:

1. **il controllo totale** sui propri strumenti e sui propri dati;
2. **la possibilità di colmare le lacune** che oggi vengono coperte a mano, e quindi di gestire meglio e offrire un servizio migliore;
3. **una base pronta per aprire altre città** senza dover ricominciare ogni volta.

## 2. Che cosa riguarda, e che cosa no

Il progetto riguarda **solo le applicazioni e il sito**. Sono esclusi il marketing, l'organizzazione aziendale e ogni altra attività che non sia la costruzione e la manutenzione della piattaforma.

## 3. Quando l'obiettivo è raggiunto

L'indipendenza è raggiunta quando **l'intero ciclo di vendita e gestione si svolge senza il fornitore**: il cliente ordina, l'ordine viene gestito e infine consegnato.

Il pagamento online passa già da Stripe, quindi non dipende dal fornitore e non è un ostacolo al passaggio.

## 4. Le applicazioni

| App | A cosa serve | Forma (dall'idea iniziale) | Priorità |
|---|---|---|---|
| Clienti | Permettere ai clienti di ordinare | App ibrida Android/iOS + sito web | Prima fase |
| Consegne (fattorini/admin) | Gestire e consegnare gli ordini sul campo | App ibrida + sito web | Prima fase |
| Web admin | Gestione e visione d'insieme completa | Web | Seconda fase, ma alcune parti servono subito (es. gestione menu e prodotti) |
| Ristoranti | Comunicazione e piccoli dettagli con gli admin | App ibrida | Ultima, non indispensabile |

Tre caratteristiche definiscono il rapporto tra le app.

1. **L'app consegne è anche uno strumento di gestione.** I due soci consegnano e amministrano allo stesso tempo, quindi in strada hanno bisogno di funzioni gestionali. L'app consegne e la web admin si sovrappongono in parte.
2. **I clienti ordinano solo con un account.** Oggi invece ordinano senza registrarsi: è un cambiamento rispetto al sistema attuale.
3. **L'app ristoranti è un plus.** Oggi i ristoranti ricevono gli ordini per telefono dagli admin, e senza l'app il lavoro funziona. Arriverà per ultima.

**Lingue.** App e sito sono multilingua: all'inizio in spagnolo, inglese e italiano, con la possibilità di aggiungere altre lingue in futuro.

## 5. Il passaggio dal sistema attuale

Il servizio è attivo tutti i giorni e **non può fermarsi**. Per questo il passaggio deve essere graduale.

1. **Coesistenza e prova.** Il sistema del fornitore e quello nuovo funzionano insieme finché il nuovo non ha superato un periodo di prova reale. La prova è un beta test: solo pochi clienti possono ordinare con il sistema nuovo, mentre tutti gli altri continuano con quello del fornitore.
2. **Cosa sostituire.** Una parte del fornitore è già affiancata dall'app di supporto del titolare. Ora va sostituito tutto il percorso, dall'acquisto del cliente alla gestione dell'ordine. Anche l'app di supporto verrà sostituita completamente dalla nuova piattaforma.
3. **Dati.** Dal vecchio sistema servono solo i menu, che però non si possono esportare. Vanno quindi reinseriti nel nuovo sistema, e la gestione dei menu deve essere disponibile fin dall'inizio.

## 6. Espansione

Per espansione si intende **aprire altre città**.

Ogni città funzionerà come Corralejo, ma sarà **un mondo a sé stante**. L'unico posto in cui le città si vedono tutte insieme, in forma aggregata, è la web admin.

Ne segue che la piattaforma va pensata per più città fin dal primo giorno, anche se all'inizio ne gestirà una sola. È proprio la condizione per non dover ricostruire tutto al momento dell'espansione.

## 7. Vincoli

1. **Sviluppo.** Lo sviluppo è affidato al titolare con Claude Code, nel tempo libero disponibile. Il titolare ha poca esperienza di programmazione e di gestione tecnica, ma molta esperienza di gestione aziendale.
2. **Manutenzione.** Una volta in funzione, aggiornamenti, problemi e assistenza saranno a carico del titolare, che come per lo sviluppo si avvarrà di Claude Code. La piattaforma dovrà quindi restare gestibile da una sola persona non specialista, affiancata dall'intelligenza artificiale.
3. **Tempi.** Non c'è una scadenza. L'obiettivo è arrivare il prima possibile a qualcosa che **funzioni davvero**, non a qualcosa di rapido ma fragile.
4. **Decisioni.** Sullo sviluppo e sulla programmazione decide il titolare.
5. **Costi.** Non c'è un budget prefissato: si sosterranno i costi necessari a far funzionare e mantenere il servizio.
6. **Paese.** Pidelo opera in Spagna, alle Isole Canarie. Vanno verificate le regole su privacy e conservazione dei dati. La contabilità resta all'assessoria.

## 8. Principi che guidano il progetto

Questi principi emergono dalle risposte e dall'idea iniziale.

1. **Partire dalle esigenze reali** del lavoro quotidiano di Pidelo.
2. **Non sviluppare tutto insieme.** Prima l'app clienti e l'app consegne, con le parti di web admin indispensabili. Il resto dopo.
3. **Evitare complessità premature**, perché a costruire e mantenere la piattaforma è una sola persona.
4. **Predisporre l'espansione**: più città, ognuna separata, con una visione aggregata solo nella web admin.
5. **Mantenere coerenza tra le app**, che lavorano sugli stessi ordini e sugli stessi dati.
6. **Ridurre la dipendenza dal fornitore**, fino ad azzerarla.
7. **Definire il progetto prima di sviluppare.**
