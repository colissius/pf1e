# Pathfinder 1e — campagna di Colissius

Repository pubblico di persistenza e versioning per una campagna Pathfinder 1e in solo gestita con Muse come GM. Contiene solo materiale visibile al giocatore, in forma sanificata: nessun segreto GM, dato personale o prompt interno.

## Stato al checkpoint fine Sessione 2

- Protagonista: Colissius (`pg-001`), chierico 3, PF 29/29, CA 14, punti eroe 3/3, denaro 230 mo, 2 ma, 8 mr.
- Luogo: Pietrafonda, pozzo riaperto dopo settimane (giorno esatto in gioco non registrato).
- Famiglio: cacodaemon Prankster (`comp-cacodaemon`), PF 14/14.
- Regole: Pathfinder 1e Paizo ufficiale, interpretazione RAI, avanzamento a pietre miliari, combattimento narrativo.
- Strategia dichiarata dal giocatore: fino al 5° livello niente pietre dell’anima per sostenere creazione di non morti tramite Soul-Powered Magic; nel frattempo accumulare punti sicuri/basi e cercare di trasformare Pietrafonda in cittadella fortificata. Piano, non fatto compiuto né promessa del GM.

## Struttura

- `state.yaml` — stato di campagna e fili noti al giocatore.
- `characters/pg-001.yaml` — scheda strutturata di Colissius.
- `characters/comp-cacodaemon.yaml` — scheda del famiglio.
- `index.md` — indice con ID stabili.
- `rules.md` — accordo e precedenti.
- `sessions/` — diari di sessione sanificati.
- `sync-log.md` — checkpoint e sincronizzazioni verificate.

Lo stato canonico durante il gioco è locale; questo repository è il backup pubblico sanificato. Ogni checkpoint importante diventa un commit.
