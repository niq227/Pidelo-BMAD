<!-- bmad:context -->
<!-- Verified 2026-12-08 against ac80b92. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## PIDELO

Piattaforma di delivery di Pidelo (Corralejo, Canarie): app clienti, app consegne, web admin, in futuro app ristoranti. Fase di pianificazione: nessun codice, stack non ancora deciso. Sviluppo e manutenzione del titolare con Claude Code. La pianificazione sta in `_bmad-output/`.

## Policy

- Rispondi e ragiona sempre e solo in italiano.
- Non presumere un team: su questo progetto lavorano solo il titolare e Claude.
- Lavora solo dentro questo repo; fuori solo se il titolare lo indica espressamente.
- Lo sviluppo rispetta le norme vigenti in Spagna e nelle Canarie, incluse privacy e conservazione dei dati.
- Fonti di verità: solo i documenti in `_bmad-output/` e ciò che il titolare dice in chat. Non trattare nessun altro documento come decisione presa — i documenti vecchi sono stati tolti per questo.
- Non copiare contenuto delle fonti nei documenti in lavorazione senza il consenso del titolare — è già successo in automatico.

## Where things are

- Modello aziendale, ruoli, città: `_bmad-output/Contesto_Aziendale.md`
- Decisioni per app: `_bmad-output/Decisioni_App_Clienti.md`, `Decisioni_App_Consegne.md`, `Decisioni_Web_Admin.md`; brief iniziale in `_bmad-output/fonti/Project_Brief.md`

## Conventions that differ from defaults

- Non aggiungere sezioni, casi, domande o concetti che l'utente non ha chiesto, e non entrare nel dettaglio se non serve o non è richiesto.
- Non presentare deduzioni non verificate come fatti: indica cosa hai verificato (file, log, query) e cosa è ipotesi.
- Quando l'utente dà un comando, esegui. Non riassumere e rifare a mano.
- Non proporre altri step di processo se l'utente chiede solo un'azione puntuale.
- Non commentare ordini, issue o lavori di altre chat se non richiesto.
- Presenta le proposte come punti separati e numerati, mai come paragrafo unico.
- Fai solo domande che cambiano una decisione.

## Known pitfalls

- Se manca un'informazione, fermati e segnala cosa manca; non inventare né presumere fatti per proseguire — è successo più volte qui.
- Prima di produrre un deliverable verifica che esista la base che deve sostenere (idea, organizzazione, struttura); se manca, fermati e segnalalo invece di crearlo — un PRD è stato avviato senza quella base.
- Quando valuti se una base è sufficiente, controlla il livello di dettaglio (cosa, come, dove, perché), non solo che i documenti esistano o siano marcati `final`; se è un elenco di funzioni, dillo e non saltare ai passi successivi (scelta della Beta, PRD) — è successo di nuovo dopo la regola precedente.

<!-- /bmad:context -->
