# Registro di sincronizzazione

Checkpoint, sincronizzazioni e conflitti rilevati. Se una destinazione è
cambiata dall'ultimo checkpoint, il conflitto va segnalato e confrontato,
mai sovrascritto alla cieca.

| Data/ora | Tipo | Dettaglio | Esito |
|---|---|---|---|
| 2026-12-19 18:20 CET | preparazione locale | Creato stato canonico locale in la cartella locale di campagna, scheda `pg-001`, indice, regole/precedenti, prompt interni locali. Audit superato: 1 scheda, 0 avvisi. | Locale pronto; sessione zero da completare |
| 2026-12-19 | spazio pf1e | Colissius presente come personaggio id 1 con inventario id 1-8 e tiro ricchezza iniziale id 1. | Presente; verificare prima di ogni checkpoint |
| 2026-12-19 | Notion | Blueprint preparato, struttura non inizializzata. | Da inizializzare/verificare in sessione zero |
| 2026-12-19 | GitHub | Repository `colissius/pf1e` verificato in precedenza come pubblico e vuoto. | Non inizializzato; riverificare visibilità e contenuto prima di qualsiasi push |
| 2026-12-19 18:40 CET | Notion | Ricerca preliminare pf1e/Pathfinder/Colissius/Haleen: nessuna struttura di campagna esistente. Creata pagina madre (ID nello stato locale) e 7 database (Personaggi, Luoghi, Fazioni, Missioni, Oggetti, Sessioni, Regole e precedenti). Popolati pg-001, npc-haleen, 3 fili, 8 oggetti, sess-000 e 7 regole/precedenti. Rilette pagina madre, riga Colissius e sessione zero: PF 11/11, CA 14, punto eroe 1 concordano. | Inizializzata e verificata |
| 2026-12-19 18:40 CET | GitHub | Riverificato `colissius/pf1e`: pubblico, vuoto (409 Git Repository is empty), branch predefinito `main`. Preparato export pubblico sanificato; esclusi `gm-secrets/`, `BOOTSTRAP_PROMPT.md` e `AGENT_PROMPTS.md` (prompt interni), nomi personali e percorsi locali. | Pronto per il primo push |
| 2026-12-19 18:42 CET | GitHub | Primo push snapshot su `main`: 8 file sanificati (.gitignore, README.md, state.yaml, characters/pg-001.yaml, index.md, rules.md, sync-log.md, sessions/session-000-pending.md). Commit snapshot `8568d012a156f088859acba549169b5f7045d02c`, preceduto dal commit iniziale generato dal provider `fe57fe80688a922c6bf3b810b3a12dbc53b7be30`. Elenco file riletto da GitHub. | Inizializzato e verificato |
