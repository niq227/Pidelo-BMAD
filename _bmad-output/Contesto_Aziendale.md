---
title: Pidelo — Contesto aziendale
status: final
lettore: John (PM), come base per il PRD
---

# Pidelo — Contesto aziendale

## 1. A cosa serve questo documento

Descrive come dovrà funzionare Pidelo con le nuove app: prima la visione dell'azienda e della sua crescita, poi chi fa cosa, come scorre un ordine, come lavorano i fattorini, come si amministra. Le app servono a mettere in pratica questa idea di lavoro, non solo a sostituire il sistema attuale. Serve a John per scrivere un PRD radicato nel modello aziendale di Pidelo, non in un modello generico di delivery.

Il contenuto viene esclusivamente da quanto detto dal titolare durante la stesura.

## 2. La visione: come dovrà essere l'azienda

**Un modello per piccole città.** Pidelo deve potersi espandere in altre città senza diventare una grande azienda di delivery. Il modello è pensato per cittadine e realtà piccole, non per le grandi città, ed è questo che lo distingue dai concorrenti:

- **Non tutto è automatizzato:** questo rende il servizio flessibile e permette di rispondere più in fretta a esigenze e problemi dei clienti.
- **Rapporto familiare con i clienti**, possibile perché la realtà è piccola.
- **Fattorini dipendenti diretti dell'azienda**, non assegnati a caso.

**Come nasce una nuova città.** All'inizio uno dei due soci lascia la città attuale e si sposta in una cittadina vicina. Lì contatta i ristoranti, trova i fattorini e avvia il servizio, che poi gestisce lui. Con un'espansione più ampia, ogni città sarà affidata a un responsabile locale. In ogni caso **ogni città attiva ha una persona a capo**: uno dei soci all'inizio, poi un responsabile.

**Chi gestisce cosa.**

| Livello | Ruolo | Che cosa fa |
|---|---|---|
| Città | Admin | Gestisce direttamente il lavoro quotidiano, solo dentro la sua città. |
| Insieme delle città | Amministratore | Visione d'insieme di tutte le città (dashboard statistiche e amministrative) e funzioni di governo; nessuna gestione operativa. |

Admin e amministratore sono **ruoli con permessi diversi, non persone diverse**. Oggi i due soci li ricoprono entrambi; in futuro l'admin di una città potrà essere una terza persona. All'inizio, con poche città, i due soci possono scambiarsi o alternarsi come admin di città diverse.

**Più città, ognuna separata dalle altre.** L'azienda deve essere in grado di gestire più città. Ogni città è un mondo a sé stante, separato dalle altre: anche quando la stessa persona lavora in città diverse, ciò che fa in una città è indipendente da ciò che fa in un'altra. L'unico punto in cui le città si vedono insieme è la visione d'insieme dell'amministratore.

**La città come modello da replicare.** In ogni città restano uguali il modello e il metodo di lavoro. Una città è un modello prestabilito: per aprirne una nuova lo si riempie con i dati di quella città e lo si collega al sistema centrale che supervisiona.

## 3. Ruoli

| Ruolo | Chi è | Cosa fa |
|---|---|---|
| Amministratore | Oggi i due soci | Governa l'azienda e l'insieme delle città (dettaglio sotto). |
| Admin | Oggi i due soci; in futuro anche un responsabile locale | Gestisce l'operatività di una sola città (dettaglio sotto). |
| Fattorino | Dipendente dell'azienda | Ritira e consegna. |
| Cliente | Chi ordina | Ordina. |
| Ristorante | Locale partner | Riceve l'ordine dall'admin e lo prepara. |

**Chi fa cosa tra admin e amministratore.**

| Admin (operatività della sua città) | Amministratore (decisioni e governo) |
|---|---|
| Organizza i turni dei fattorini | Apre una città |
| Organizza i fattorini durante il turno | Nomina o toglie un admin |
| Passa gli ordini ai ristoranti | Assume i fattorini |
| Organizza le consegne e controlla che vadano a buon fine | Stipula contratti e accordi con i ristoranti |
| Risolve con i clienti i problemi sugli ordini | Decide le zone |
| Gestisce gli orari dei ristoranti e i loro problemi | Decide i costi di consegna |
| Gestisce i contanti incassati dai fattorini fino al loro ingresso nelle casse dell'azienda | Gestisce menu, prodotti e prezzi dei ristoranti |
| | Vede i dati aggregati di tutte le città |

Menu, prodotti e prezzi spettano di base all'amministratore; probabilmente la possibilità sarà estesa anche agli admin.

**Admin e fattorino insieme.** Un admin può essere allo stesso tempo anche fattorino e svolgere i due ruoli in contemporanea.

**Admin legato alla città.** Chi entra come admin di una città vede e gestisce solo quella città, anche se è un socio. Per lavorare su un'altra città entra come admin di quella.

**Parità tra admin.** Gli admin hanno stessi permessi e stessa autorità, nessun livello superiore o inferiore tra loro. Nominare o togliere un admin spetta all'amministratore.

## 4. Il flusso di un ordine

Il cliente ordina. L'admin della città gestisce l'ordine con i ristoranti e con i fattorini e ne segue lo svolgimento fino alla consegna. Il fattorino ritira e consegna. I contanti incassati passano dal fattorino all'admin e dall'admin agli amministratori.

## 5. Organizzazione dei fattorini

- **Compito:** eseguono le consegne. L'organizzazione dei turni e delle consegne spetta all'admin della città, l'assunzione all'amministratore.
- **Ogni fattorino appartiene a una città.** Quando le città sono vicine, può essere mandato a lavorare in un'altra città per un periodo, mai in contemporanea.
- **Ogni città resta a sé anche per la stessa persona.** Come per gli admin, un fattorino che lavora in più città ha dati separati per ciascuna. Tutto ciò che movimenta, sceglie o usa in una città è indipendente da quello che fa in un'altra.

## 6. Clienti

- **Cosa trovano in Pidelo:** il contatto diretto e il servizio flessibile che mancano alle grandi aziende di delivery.
- **Il rapporto familiare:** nasce soprattutto dalla comunicazione diretta con gli admin. I clienti non hanno a che fare con bot freddi, incapaci di risolvere i problemi.
- **Come ordina:** nella maggior parte dei casi da solo, dal sito o dall'app. Può anche ordinare per telefono: l'ordine lo riceve direttamente un admin.
- **Il cliente appartiene a una città.** La stessa persona può essere cliente in più città con un solo account. Quando entra, sceglie la città e vede solo le zone di consegna e i ristoranti di quella città: entrando nella città X non può ordinare dai ristoranti della città Y.

## 7. Ristoranti

- **Pidelo non è un marketplace.** I ristoranti ricevono l'ordine dall'admin e lo preparano, nient'altro.
- **Cosa non fanno:** non comunicano direttamente con i clienti e non modificano direttamente menu, prodotti e prezzi, che gestisce l'amministratore.
- **In futuro:** potranno avere un proprio canale con l'admin o con l'amministrazione, per comunicare per esempio cambi di orario e periodi di chiusura per ferie, e per vedere l'elenco dei propri ordini. Questo canale non sostituirà mai l'ordine passato dall'admin per telefono.

## 8. Amministrazione

- **Contanti dei clienti:** passano dal fattorino all'admin e dall'admin agli amministratori.
- **Visione d'insieme:** le sole viste che uniscono le città sono le statistiche e i report per l'amministratore.
