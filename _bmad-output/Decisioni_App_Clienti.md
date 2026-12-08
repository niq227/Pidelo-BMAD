# Pidelo — Decisioni prese: app clienti e ciclo dell'ordine

*Decisioni del titolare raccolte in conversazione con John (PM), 8 dicembre 2026. Fonte unica: le parole del titolare. Nessun contenuto proviene dai documenti vecchi, che non vanno usati come riferimento. Si legge insieme a `Project_Brief.md`.*

**Metodo:** il titolare descrive tutto ciò che immagina, senza limitarsi all'MVP. La selezione si fa dopo, classificando ogni funzionalità in: (1) Beta, cioè senza questa il ciclo non si chiude; (2) prima del passaggio completo dal fornitore; (3) dopo.

---

## 1. Accesso e registrazione

1. Il cliente si registra o fa login.
2. Alla prima registrazione il numero di telefono viene verificato.
3. In registrazione l'indirizzo dell'account viene confermato con precisione sulla mappa, non solo come indirizzo scritto, anche usando il GPS dello smartphone.

## 2. Catalogo e carrello

1. Ristoranti, eventualmente suddivisi in categorie. Toccando un ristorante si vedono i suoi prodotti, che si aggiungono al carrello. Lo standard è quello di un acquisto online.
2. **Particolarità di Pidelo:** un unico ordine può contenere prodotti di ristoranti diversi.
3. Pidelo vende direttamente una serie di articoli, raggruppati in un'unica entità simile a un ristorante, chiamata "Pidelo". Al suo interno ci sono diverse categorie, tra cui bevande, alcolici, tabacchi e altri prodotti.
4. Un ordine può contenere al massimo 3 ristoranti più "Pidelo".

## 3. Checkout

1. Il cliente seleziona l'indirizzo di consegna e il metodo di pagamento.
2. Al checkout il cliente può inserire un codice sconto.
3. Con il pagamento online c'è il redirect alla piattaforma di pagamento.
4. Alla fine compare un messaggio di conferma dell'invio dell'ordine.

## 4. Costo di consegna

1. Costo di spedizione fisso, che dipende dall'indirizzo del cliente.
2. A questo si aggiunge un piccolo extra fisso per ogni ristorante aggiuntivo.

## 5. Pagamenti

1. Metodi: contanti alla consegna, POS del fattorino, online.
2. Online oggi passa da Stripe. Appena arriva l'ok della banca, si vuole passare alla passerella di pagamento diretta della banca.

## 6. Indirizzi e zona servita

1. Il cliente può salvare più indirizzi, al massimo 3.
2. Ogni nuovo indirizzo va confermato sulla mappa, sia quando viene salvato tra i preferiti sia quando viene inserito direttamente al checkout.
3. Se l'indirizzo principale indicato in registrazione è fuori zona, la registrazione non è possibile.
4. Se al checkout il cliente inserisce un indirizzo fuori zona, l'ordine non può essere inviato.

## 7. Ordini programmati

1. Il cliente può programmare un ordine per più tardi, solo nella sessione del giorno corrente.

## 8. Ordini telefonici

1. Non passano dall'interfaccia cliente: l'admin li inserisce dalla sua interfaccia con una funzione dedicata.
2. Non richiedono la registrazione del cliente.
3. Un ordine telefonico non è altro che un insieme di prodotti salvati dentro un ordine, a cui vengono assegnati un indirizzo e un numero di telefono. Non ha la maggior parte delle cose automatiche degli ordini normali, e non le avrà mai.
4. L'unica cosa in più è la possibilità di applicare uno sconto oppure di modificare manualmente il totale dell'ordine. Sono cose che l'admin decide fuori dall'app e modifica a mano. Non riguardano le funzionalità degli altri ordini.
5. I codici sconto non valgono per gli ordini telefonici.

## 9. Dopo l'invio dell'ordine

1. Il cliente vede lo stato dell'ordine.
2. Il tempo stimato non viene calcolato automaticamente. Lo inserisce un admin quando il ristorante ha confermato le tempistiche, e solo da quel momento il cliente lo vede.
3. Non c'è tracciamento GPS del fattorino.
4. Le notifiche riguardano principalmente i cambi di stato.
5. Dopo l'invio l'interfaccia del cliente si blocca: le modifiche vanno chieste all'admin.
6. Il cliente può annullare l'ordine entro 2 minuti dall'invio.

## 10. Stati dell'ordine

| Stato | Significato |
|---|---|
| Inviato (nuovo) | Ordine appena inviato dal cliente |
| In gestione (accettato) | Si attiva quando sono trascorsi i 2 minuti di finestra **e** un admin ha aperto per la prima volta il dettaglio dell'ordine |
| In preparazione | Il ristorante è stato contattato e sta preparando l'ordine. Serve agli admin per sapere quali ordini sono già stati ordinati al ristorante |
| Assegnato | È stato deciso chi consegna l'ordine |
| In transito | Il fattorino è in viaggio verso il cliente |
| Stato finale | Esistono più tipi: vedi sotto |

**Rapporto tra "In preparazione" e "Assegnato".** Il normale svolgimento prevede che l'ordine venga messo prima in preparazione e poi assegnato. A volte però oggi si passa direttamente ad assegnato, quindi i due stati non sono vincolati tra loro. Non serve mostrarli entrambi: basta mostrarne uno, perché quando lo stato passa ad assegnato è implicito che il ristorante ha già ricevuto l'ordine.

**Stati visibili al cliente e notifiche.**

1. Per ora il cliente non vede "In preparazione" e "Assegnato". Il titolare non esclude di rivalutare in futuro una notifica al cliente per questi stati.
2. Generano una notifica al cliente: "In gestione" e "In transito".
3. "Inviato" non ha bisogno di notifica, perché è lo stato iniziale.
4. Tra gli stati finali generano una notifica "In attesa di pagamento", "Cancellato" e "Annullato". Per "Cancellato" la notifica parte solo dopo che l'admin ha confermato l'invio.

**Stati finali.**

| Stato finale | Significato | Chi lo imposta | Notifica al cliente |
|---|---|---|---|
| Consegnato | L'ordine è stato consegnato e il pagamento è stato ricevuto | Fattorino, admin | No |
| In attesa di pagamento | L'ordine è stato consegnato ma non pagato | Admin | Sì |
| Cancellato | C'è stato un problema prima della consegna | Admin | Sì, dopo conferma dell'admin |
| Annullato | È stata tentata la consegna ma non si è potuta effettuare | Fattorino, admin | Sì |

Gli admin possono impostare tutti gli stati.

## 11. Profilo e storico ordini

1. Il cliente ha un profilo dove può cambiare il numero di telefono e salvare gli indirizzi.
2. Il cliente ha uno storico dei suoi ordini.

---

## Questioni aperte

1. Vista aggregata delle città nella web admin: fuori dal lavoro attuale, da affrontare nella fase architettura.
