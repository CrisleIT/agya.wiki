# Sicurezza, Privacy e Termini di Servizio Google

🌐 **Lingua:** [English](EN-Security-and-ToS) · **Italiano**

---

## Sicurezza delle credenziali locali

- **Permessi restrittivi:** `~/.agy-accounts` e `~/.agy-accounts/profiles` vengono creati con permessi `0700`; ogni `token.json` è scritto in modo atomico con permessi `0600` (`rw-------`).
- **Validazione nomi profilo:** tutti i comandi accettano solo nomi nel formato `[A-Za-z0-9._-]+` (escludendo `.` e `..`) per prevenire path traversal.
- **Protezione anti-corruzione email:** sia `safe_sync_token` (`agy-account`) sia `sync_on_exit` (`agy-wrapper`) bloccano ogni scrittura se l'email del token non coincide con `meta.json`.
- **Workspace temporanei isolati:** `agya login` usa una directory `mktemp -d` (`0700`) ripulita automaticamente anche in caso di interruzione, e `agya list` esegue `agy-bin acp` in directory temporanee usa-e-getta senza sporcare la cronologia condivisa.

---

## Conformità ai Termini di Servizio Google

**Antigravity CLI Accounts (`agya`)** è progettato esclusivamente come **gestore locale di profili**:

1. **Solo binario e protocollo ufficiali:**
   - Non modifica, non patcha e non decompila `agy-bin`.
   - Non estrae segreti OAuth di Google né chiama API private al di fuori di `agy-bin`.
   - Non agisce come bridge, proxy OAuth o wrapper verso client di terze parti non autorizzati.
2. **Usare l'account corretto per ogni progetto (nessuna elusione dei limiti):**
   - `agya` **non** è pensato per eludere o aggirare limiti d'uso, tetti orari/settimanali o quote: serve esclusivamente a utilizzare **l'account corretto per ciascun progetto**, ad esempio lavorando su sviluppi aziendali con l'**account aziendale** e su sviluppi personali con l'**account personale**.
   - **Uso non consentito:** non utilizzare più profili o automazioni esterne per aggirare limiti d'uso, rate-limit o quote (`429` / `RESOURCE_EXHAUSTED`). L'evasione delle quote può violare i *Google Terms of Service* e i *Google Antigravity Additional Terms of Service*, comportando la sospensione degli account (`403 PERMISSION_DENIED`).

---

## Sviluppatore e Licenza

- **Nome:** Cristian Salvo Leonardi
- **Sito Web:** [https://www.crisle.it](https://www.crisle.it)
- **Sviluppo:** Sviluppato mediante l'uso di sistemi di Intelligenza Artificiale (IA)
- **Licenza:** Apache License 2.0 (`LICENSE` / `NOTICE` nel repository — valida esclusivamente per i file di `agya`; Google Antigravity CLI resta soggetto ai Termini di Servizio di Google)

---

> [!CAUTION]
> **⚠️ Disclaimer — Nessuna rotazione automatica degli account**
>
> In **Antigravity CLI Accounts (`agya`)** **non sarà mai implementata la rotazione automatica degli account** (né alcun meccanismo di failover automatico al raggiungimento di limiti di utilizzo, rate-limit o errori `429`), in quanto ciò comporterebbe una violazione dei Termini di Servizio del software originale (**Google Antigravity**).
>
> La selezione e il cambio di profilo avvengono esclusivamente su comando manuale dell'utente.
