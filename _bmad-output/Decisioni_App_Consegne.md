# Pidelo — Decisioni prese: app consegne

*Decisioni del titolare raccolte in conversazione con John (PM), 8 dicembre 2026. Fonte unica: le parole del titolare. Nessun contenuto proviene dai documenti vecchi, che non vanno usati come riferimento. Si legge insieme a `Project_Brief.md` e `Decisioni_App_Clienti.md`, che contiene stati dell'ordine e notifiche.*

**Metodo:** lo stesso dell'app clienti. Il titolare descrive tutto ciò che immagina; la selezione per l'MVP si fa dopo.

---

## 1. Chi usa l'app

1. Oggi non esiste un fattorino esterno. Il titolare e il socio fanno tutto: sono admin e allo stesso tempo fattorini.
2. L'app ha quindi due ruoli: il fattorino e l'admin-fattorino, che sul campo ha le funzionalità del fattorino più la gestione completa degli ordini.

## 2. Il fattorino

1. Il fattorino accede all'app e aspetta che gli vengano assegnati gli ordini.
2. Se nello stesso giro ci sono più ordini da consegnare, gli viene comunicato l'ordine in cui deve effettuare le consegne. La sequenza la decide l'admin che assegna.
3. Riceve una notifica quando gli viene assegnato un ordine. Ci saranno altri momenti e altre notifiche, non ancora individuati.
4. Ogni fattorino avrà la propria carta ricaricabile, che userà per pagare gli ordini al ristorante al momento del ritiro.
5. Nel suo profilo ha un wallet che indica almeno il saldo del contante ricevuto durante le consegne.
6. Il wallet gestisce anche la consegna dei contanti agli admin, con il conseguente aggiornamento del saldo personale.
7. Al ritiro al ristorante indica l'avvenuto ritiro e porta l'ordine nello stato "In transito".
8. Può impostare gli stati finali "Consegnato" e "Annullato" (vedi `Decisioni_App_Clienti.md`, sezione 10).

## 3. L'admin-fattorino sul campo

Il titolare e il socio fanno le stesse cose. Oltre alle funzionalità del fattorino, sul campo hanno bisogno della gestione completa degli ordini.

1. **Stati:** possono cambiare tutti gli stati dell'ordine.
2. **Assegnazione:** assegnano gli ordini.
3. **Orario previsto:** selezionano nell'ordine l'orario previsto per la consegna, che poi vede anche il cliente.
4. **Modifica dell'ordine** in quasi tutti i suoi campi. Capita spesso che alcuni prodotti non siano disponibili: dopo aver parlato con il ristorante e poi con il cliente, l'admin modifica l'ordine. Può:
   1. inserire prodotti nuovi;
   2. togliere prodotti;
   3. modificare le quantità;
   4. eliminare i prodotti di un ristorante per inserirne altri da un altro ristorante;
   5. modificare il metodo di pagamento.

   Il titolare prevede che possano servire altre modifiche, non ancora individuate.
5. **Apertura e chiusura manuale dei ristoranti**, per quando un ristorante non rispetta gli orari o i giorni di chiusura prestabiliti senza avvisare.
6. **Visibilità dei prodotti:** possono rendere un prodotto visibile o invisibile nella piattaforma clienti, quando un ristorante quel giorno non ha disponibile un determinato prodotto.
7. **Ordini telefonici**, cioè gli ordini che ricevono direttamente sui propri telefoni:
   1. uno strumento per fare rapidamente un preventivo dell'ordine richiesto, così da comunicare al cliente il prezzo finale;
   2. il cliente approva il prezzo;
   3. una volta approvato, l'admin compila un form nell'app che rende effettivo l'ordine.

   Cosa è un ordine telefonico, e cosa non ha rispetto agli ordini normali, è descritto in `Decisioni_App_Clienti.md`, sezione 8.
8. **Pagamento a fine serata dei ristoranti.** Alcuni ristoranti non vengono pagati al ritiro dell'ordine, ma con un unico pagamento a fine serata. Gli admin devono avere un punto in cui vedere l'importo da pagare a un determinato ristorante alla fine del turno.

---

## Questioni aperte

1. Se il wallet deve registrare i movimenti della carta ricaricabile, con il solo scopo di mostrarne il saldo.
2. Le altre notifiche tra fattorino e admin, oltre a quella di assegnazione.
