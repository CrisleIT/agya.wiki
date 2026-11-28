# Panoramica e Architettura

🌐 **Lingua:** [English](EN-Home) · **Italiano**

**Antigravity CLI Accounts (`agya`)** ti permette di gestire più account Google in modo pulito su Linux per **Google Antigravity CLI (`agy`)**, mantenendo unificata la cronologia locale delle conversazioni tra tutti i profili.

> **Nota sullo sviluppo:** Questo progetto è stato sviluppato da Cristian Salvo Leonardi mediante l'uso di sistemi di Intelligenza Artificiale (IA).

---

## Perché nasce `agya`

`agya` **non** è pensato per eludere il superamento dei limiti d'uso o delle quote, ma per permettere di usare **l'account Google corretto per ogni progetto**: ad esempio lavorare su sviluppi aziendali con l'**account aziendale** e su sviluppi personali con l'**account personale**.

Di default, `agy` salva un unico token OAuth in:

```text
~/.gemini/antigravity-cli/antigravity-oauth-token
```

Quando si usano account Google distinti sullo stesso computer (ad esempio un account personale e uno lavorativo o aziendale), dover fare continuamente logout/login sovrascrive le credenziali e non dà visibilità immediata su quale account o abbonamento Google AI sia attivo.

`agya` risolve il problema senza modificare `agy-bin`:

1. **Archiviazione isolata per profilo (`~/.agy-accounts/profiles/<nome>/`)**:
   - `token.json` (`chmod 600`) contiene il token OAuth specifico del profilo.
   - `meta.json` memorizza l'email Google registrata e il piano in cache (`tier_id`, `tier_name`, `tier_checked_at`).
   - `home/` fornisce una `$HOME` isolata usata da `agyas` e `agya shell`.
2. **Sessioni locali unificate**:
   - Conversazioni (`conversations/`), `brain/`, `history.jsonl`, `settings.json` e `conversation_summaries.db` restano centralizzati in `~/.gemini/antigravity-cli/` e collegati tramite symlink nella `home/` di ogni profilo.
   - Qualsiasi conversazione locale può essere consultata con `agya resume` e ripresa con `agy --resume=<ID>` oppure `agyas <profilo> --resume=<ID>`.
3. **Verifica live e stato piano AI (`agya list`)**:
   - Avvia il server ufficiale `agy-bin acp` in una directory temporanea isolata (senza creare conversazioni fittizie).
   - Rinnova automaticamente i token OAuth temporanei scaduti se il `refresh_token` è valido, oppure segnala `Scaduto (login)` quando serve riautenticarsi.
   - Mostra il piano Google AI restituito dal backend (`Google AI Pro`, `Google AI Plus`, `Google AI Ultra`, `Free`).
4. **Controllo rigoroso anti-corruzione (`safe_sync_token`)**:
   - Prima di salvare o sincronizzare un file token su un profilo, `agya` e il wrapper `agy` controllano che l'email del token coincida esattamente con quella registrata in `meta.json`, bloccando qualsiasi sovrascrittura tra account diversi.

---

Prosegui: **[Installazione e Configurazione](IT-Installazione)** · **[Comandi e Guida `agyas`](IT-Comandi)**
