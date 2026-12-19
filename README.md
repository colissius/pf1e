# Pathfinder 1e — campagna di Colissius

Repository pubblico di persistenza e versioning per una campagna Pathfinder 1e
in solo gestita con Muse come GM. Contiene solo materiale visibile al
giocatore, in forma sanificata: nessun segreto GM, dato personale o prompt
interno.

## Stato

- Protagonista: Colissius (`pg-001`), chierico 1, PF 11/11, CA 14, punto eroe 1/3.
- Modalità: Muse GM, protagonista in solo, nessun compagno PNG iniziale.
- Apertura: durante l'attacco, nel momento in cui Haleen fa fuggire Colissius.
- Regole: Pathfinder 1e Paizo ufficiale, interpretazione RAI, avanzamento a
  pietre miliari, combattimento narrativo.
- La scena iniziale non è ancora stata giocata al momento dell'inizializzazione.

## Struttura

- `state.yaml` — stato di campagna e fili noti al giocatore.
- `characters/pg-001.yaml` — scheda strutturata di Colissius.
- `index.md` — indice con ID stabili.
- `rules.md` — accordo di sessione zero e precedenti.
- `sessions/session-000-pending.md` — sessione zero.
- `sync-log.md` — checkpoint e sincronizzazioni verificate.

Lo stato canonico durante il gioco è locale; Notion è la vista umana privata e
questo repository è il backup pubblico sanificato. Ogni checkpoint importante
diventa un commit.
