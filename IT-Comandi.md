# Comandi e Guida `agyas`

🌐 **Lingua:** [English](EN-Commands) · **Italiano**

---

## Riepilogo Comandi

| Comando | Alias | Descrizione |
| :--- | :--- | :--- |
| `agya list [--offline]` | `agya ls` | Verifica live di token, rinnovo automatico e piano Google AI |
| `agya whoami [--offline]` | `status`, `current` | Mostra profilo attivo, email, scadenza token, piano AI e sessioni |
| `agys <nome>` | `agya switch <nome>`, `use` | Cambia in modo permanente l'account predefinito usato da `agy` |
| `agyas <nome> [args...]` | `agya run <name>`, `exec` | Esegue `agy` usando `<nome>` **senza** cambiare il predefinito globale |
| `agya login <nome>` | `agya add <nome>`, `new` | Esegue il login ufficiale tramite `agy-bin` e lo salva come `<nome>` |
| `agya save <nome>` | `agya import <nome>` | Salva la sessione `agy` attualmente attiva come profilo `<nome>` |
| `agya shell <nome>` | — | Apre una sub-shell in cui tutti i comandi `agy` usano `<nome>` |
| `agya resume [id]` | `sessions`, `history` | Mostra le sessioni recenti unificate o riprende uno specifico ID |
| `agya repair` | `fix-conversations` | Unifica i DB locali delle conversazioni e ricrea i symlink |
| `agya sync` | — | Sincronizza il token globale attivo verso il profilo corrispondente |
| `agya rename <v> <n>` | — | Rinomina un profilo salvato |
| `agya remove <nome>` | `rm`, `delete` | Elimina un profilo salvato (previa conferma) |
| `agya install` | — | Installa o aggiorna wrapper, link e completamento Bash |
| `agya version` | `--version`, `-v` | Mostra la versione installata |
| `agya help` | `--help`, `-h` | Mostra la guida rapida da terminale |

---

## Approfondimento: il comando `agyas` (`agya run`)

**`agyas`** (abbreviazione di *"agy as..."*, alias di `agya run <nome>`) permette di eseguire qualsiasi comando `agy` **al volo con un profilo specifico**, lasciando **completamente invariato l'account predefinito globale**.

### Sintassi

```bash
agyas <nome_profilo> [argomenti_agy...]
agyas <nome_profilo> -- [argomenti_agy...]
```

Puoi usare `--` se vuoi separare esplicitamente il nome del profilo dai flag passati ad `agy`.

### Esempi pratici

1. **Avviare una sessione interattiva `agy` con un altro profilo:**
   ```bash
   agyas lavoro
   ```
   All'uscita da `agy`, il comando globale `agy` continuerà a usare l'account predefinito impostato in precedenza (verificabile con `agya whoami`).

2. **Eseguire un singolo prompt headless (`-p`) con un profilo specifico:**
   ```bash
   agyas personale -p "Spiega la struttura di questo progetto"
   ```

3. **Riprendere una conversazione locale esistente usando un altro profilo:**
   ```bash
   agyas lavoro --resume=<ID_CONVERSAZIONE>
   # Formati alternativi supportati:
   agyas lavoro --resume <ID_CONVERSAZIONE>
   agyas lavoro resume <ID_CONVERSAZIONE>
   agyas lavoro -r <ID_CONVERSAZIONE>
   ```
   Tutte le varianti `--resume` / `-r` / `resume` vengono tradotte automaticamente nel flag nativo `--conversation` di `agy-bin` (o `--continue` se non è indicato alcun ID).

4. **Controllare i modelli disponibili per un singolo profilo:**
   ```bash
   agyas lavoro models
   ```

### Come funziona internamente `agyas`

1. Valida `<nome_profilo>` e controlla che il file `token.json` esista e non sia vuoto.
2. Esegue `setup_unified_links <nome_profilo>` per collegare tramite symlink le risorse condivise (`conversations/`, `brain/`, `history.jsonl`, `settings.json`, `conversation_summaries.db`, ecc.) dentro `~/.agy-accounts/profiles/<nome>/home/.gemini/antigravity-cli/`, copiando isolatamente solo il `token.json` di quel profilo in `antigravity-oauth-token`.
3. Lancia il binario ufficiale `agy-bin` con `AGY_ACCOUNT=<nome>` e `HOME=~/.agy-accounts/profiles/<nome>/home`.
4. Al termine dell'esecuzione, verifica se `agy-bin` ha rinnovato il token OAuth durante il run e lo salva in sicurezza (`safe_sync_token`) **solo se l'email corrisponde a `meta.json`**. Se il profilo eseguito coincide anche con quello predefinito globale, aggiorna in sicurezza anche il token globale.

### Confronto: `agys` vs `agyas` vs `agya shell`

| Esigenza | Comando consigliato | Cambia il default globale? |
| :--- | :--- | :--- |
| Cambiare account principale per i prossimi lavori | `agys <nome>` | **Sì** (permanente fino al prossimo `agys`) |
| Eseguire un singolo comando o sessione con un altro account | `agyas <nome> [args...]` | **No** |
| Lavorare in una sessione di terminale dedicata a `<nome>` | `agya shell <nome>` | **No** (valido solo in quella sub-shell) |

---

## Significato delle colonne di `agya list`

`agya list` verifica in parallelo tutti i profili tramite `agy-bin acp` e mostra:

- **`*`**: indica l'account predefinito globale attivo (`~/.agy-accounts/active`).
- **`PROFILO` / `EMAIL GOOGLE`**: nome locale del profilo e indirizzo Google associato.
- **`SCADENZA TOKEN`**: scadenza del token temporaneo OAuth corrente (aggiornata automaticamente se rinnovato durante il check).
- **`STATO TOKEN`**:
  - `Attivo`: autenticazione verificata dal vivo (o appena rinnovata con successo).
  - `Scaduto (login)`: il refresh token è scaduto o revocato; riesegui `agya login <nome>`.
  - `Richiede login`: nessun token valido presente nel profilo.
  - `Mismatch!`: l'email in `token.json` non corrisponde a `meta.json`; aggiornamento bloccato per sicurezza.
  - `Rinnovabile`: mostrato solo in modalità `--offline` (o senza rete) quando l'access token è scaduto ma è presente un `refresh_token`.
- **`ABBONAMENTO AI`**:
  - `Google AI Pro (Attivo)` / `Google AI Plus (Attivo)` / `Google AI Ultra (Attivo)`: abbonamento attivo rilevato dal backend.
  - `Free (Nessun abb. attivo)`: account su livello `free-tier` (`Antigravity Starter Quota`).
  - `Scaduto -> Free (ex Pro)`: account che in precedenza aveva un piano pagato registrato in `meta.json` ed è poi passato a `free-tier`.
  - `(cache)`: mostrato in modalità `--offline` utilizzando l'ultimo piano salvato in `meta.json`.

---

Prosegui: **[Sicurezza, Privacy e Termini Google](IT-Sicurezza-e-ToS)**
