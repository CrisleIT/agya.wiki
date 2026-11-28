# Installazione e Configurazione

🌐 **Lingua:** [English](EN-Installation) · **Italiano**

---

## Requisiti

- **Sistema operativo:** Linux (con `bash`, `realpath`, `getent`)
- **Antigravity CLI:** eseguibile ufficiale `agy` già installato sul sistema
- **Python 3:** solo libreria standard (nessun pacchetto `pip` richiesto)

---

## Installazione standard

```bash
git clone https://github.com/crisleit/agya.git
cd agya
chmod +x agy-account agy-wrapper
./agy-account install
source ~/.bashrc
```

### Cosa esegue `./agy-account install`

1. **Preserva il binario nativo come `agy-bin`**:
   - Cerca l'eseguibile nativo `agy` o `agy-bin` in `~/.local/bin`, `/usr/local/bin`, `/usr/bin`, `~/.gemini/antigravity-cli/bin` e nel `$PATH`.
   - Sposta o copia il binario originale in `~/.local/bin/agy-bin` senza modificarlo.
2. **Installa wrapper e comandi CLI**:
   - Copia `agy-wrapper` in `~/.local/bin/agy`.
   - Crea i symlink `agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as` verso `agy-account`.
   - Se eseguito con permessi di scrittura su `/usr/local/bin` (es. come `root` o con `sudo`), crea i link anche in `/usr/local/bin/`.
3. **Unifica le sessioni locali esistenti (`repair_all_conversations`)**:
   - Recupera eventuali database di conversazioni isolati nelle home dei profili e ricostruisce i symlink condivisi verso `~/.gemini/antigravity-cli/`.
4. **Configura il completamento TAB in Bash**:
   - Aggiorna `~/.bashrc` in modo idempotente tramite i marker `# >>> agya completion >>>` / `# <<< agya completion <<<`.

---

## Utente standard vs `root`

- **Utente standard (consigliato su desktop/workstation):**
  - Esegui `./agy-account install` senza `sudo`: tutto viene installato in `~/.local/bin/`.
  - Verifica che `~/.local/bin` sia nel tuo `PATH`:
    ```bash
    export PATH="$HOME/.local/bin:$PATH"
    ```
- **`root` / `sudo`:**
  - Installa sia in `$REAL_HOME/.local/bin/` che in `/usr/local/bin/`.

---

## Aggiornamento

Scarica gli aggiornamenti dal repository e rilancia `install`:

```bash
cd /percorso/agya
git pull
./agy-account install
```

Controlla in qualsiasi momento la versione installata:

```bash
agya version
```

---

## Disinstallazione

1. Ripristina il binario nativo originale:
   ```bash
   mv ~/.local/bin/agy-bin ~/.local/bin/agy
   ```
2. Rimuovi i collegamenti (`agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as`) da `~/.local/bin/` (e da `/usr/local/bin/` se presenti).
3. Se desideri rimuovere anche i profili salvati, elimina `~/.agy-accounts/` e il blocco `# >>> agya completion >>>` da `~/.bashrc`.

---

Prosegui: **[Comandi e Guida `agyas`](IT-Comandi)**
