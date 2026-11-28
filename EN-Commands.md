# Commands & `agyas` Guide

🌐 **Language:** **English** · [Italiano](IT-Comandi)

---

## Command Summary

| Command | Aliases | Purpose |
| :--- | :--- | :--- |
| `agya list [--offline]` | `agya ls` | Live-check token validity, auto-refresh, and Google AI subscription plan |
| `agya whoami [--offline]` | `status`, `current` | Show active profile, email, token expiry, AI tier, and shared sessions |
| `agys <name>` | `agya switch <name>`, `use` | Permanently switch the global active profile for `agy` |
| `agyas <name> [args...]` | `agya run <name>`, `exec` | Execute `agy` using `<name>` **without** changing the global default |
| `agya login <name>` | `agya add <name>`, `new` | Authenticate a Google account via official `agy-bin` and save as `<name>` |
| `agya save <name>` | `agya import <name>` | Save the currently active `agy` login as `<name>` |
| `agya shell <name>` | — | Open a sub-shell where all `agy` commands use `<name>` |
| `agya resume [id]` | `sessions`, `history` | Show recent unified sessions or resume a specific conversation ID |
| `agya repair` | `fix-conversations` | Merge/repair local conversation DBs and rebuild profile symlinks |
| `agya sync` | — | Sync the global active token back to its matching profile |
| `agya rename <old> <new>` | — | Rename a saved profile |
| `agya remove <name>` | `rm`, `delete` | Delete a saved profile (asks confirmation) |
| `agya install` | — | Install/update wrapper, symlinks, and Bash completion |
| `agya version` | `--version`, `-v` | Show installed version |
| `agya help` | `--help`, `-h` | Show inline CLI help |

---

## Deep Dive: The `agyas` Command (`agya run`)

**`agyas`** (short for *"agy as..."*, alias of `agya run <name>`) allows you to run any `agy` command using a **specific profile on the fly**, while keeping your **global default profile completely unchanged**.

### Syntax

```bash
agyas <profile_name> [agy arguments...]
agyas <profile_name> -- [agy arguments...]
```

Use `--` if you want to make the boundary between the profile name and `agy` flags explicit.

### Common Examples

1. **Start an interactive `agy` session with another profile:**
   ```bash
   agyas work
   ```
   When you exit `agy`, your global `agy` command still uses whatever default profile was active before (check with `agya whoami`).

2. **Run a single headless prompt (`-p`) with a specific profile:**
   ```bash
   agyas personal -p "Explain the structure of this project"
   ```

3. **Resume a specific local conversation using another profile:**
   ```bash
   agyas work --resume=<CONVERSATION_ID>
   # Also supported:
   agyas work --resume <CONVERSATION_ID>
   agyas work resume <CONVERSATION_ID>
   agyas work -r <CONVERSATION_ID>
   ```
   All `--resume` / `-r` / `resume` forms are automatically translated to `agy-bin`'s native `--conversation` (or `--continue` when no ID is given).

4. **Check available models for a specific profile:**
   ```bash
   agyas work models
   ```

### How `agyas` works internally

1. Validates `<profile_name>` and verifies `token.json` exists.
2. Runs `setup_unified_links <profile_name>` to symlink shared folders (`conversations/`, `brain/`, `history.jsonl`, `settings.json`, `conversation_summaries.db`, etc.) into `~/.agy-accounts/profiles/<name>/home/.gemini/antigravity-cli/`, while copying that profile's own `token.json` into its isolated `antigravity-oauth-token`.
3. Executes the official `agy-bin` with `AGY_ACCOUNT=<name>` and `HOME=~/.agy-accounts/profiles/<name>/home`.
4. After `agy-bin` exits, checks whether `agy-bin` refreshed the OAuth token during execution and safely syncs it back (`safe_sync_token`) **only if the token email matches `meta.json`**. If the executed profile also happens to be the global active profile, it updates `~/.gemini/antigravity-cli/antigravity-oauth-token` too.

### `agys` vs `agyas` vs `agya shell`

| Need | Best Command | Changes Global Default? |
| :--- | :--- | :--- |
| Switch my main account for upcoming work | `agys <name>` | **Yes** (permanent until next `agys`) |
| Run one command or one session under another account | `agyas <name> [args...]` | **No** |
| Run multiple commands in one terminal tab under `<name>` | `agya shell <name>` | **No** (scoped to that sub-shell only) |

---

## Understanding `agya list` Columns

Running `agya list` probes all configured profiles in parallel via `agy-bin acp` and renders:

- **`*` (Marker)**: Indicates the current global default profile (`~/.agy-accounts/active`).
- **`PROFILO` / `EMAIL GOOGLE`**: Profile alias and verified Google account email.
- **`SCADENZA TOKEN`**: Expiration timestamp of the current short-lived OAuth access token (updated automatically if `agya list` refreshed it).
- **`STATO TOKEN`**:
  - `Attivo`: Session verified live (or refreshed cleanly).
  - `Scaduto (login)`: Refresh token was rejected/revoked; re-authenticate with `agya login <name>`.
  - `Richiede login`: Profile has no valid `token.json`.
  - `Mismatch!`: Email in `token.json` differs from `meta.json`; auto-sync is blocked for safety.
  - `Rinnovabile`: Shown only in `--offline` mode (or when offline) if access token is expired and a `refresh_token` exists.
- **`ABBONAMENTO AI`**:
  - `Google AI Pro (Attivo)` / `Google AI Plus (Attivo)` / `Google AI Ultra (Attivo)`: Active subscription reported by the backend.
  - `Free (Nessun abb. attivo)`: Account is on `free-tier` (`Antigravity Starter Quota`).
  - `Scaduto -> Free (ex Pro)`: Account previously had a paid tier recorded in `meta.json` and is now on `free-tier`.
  - `(cache)`: Shown in `--offline` mode using the last recorded tier from `meta.json`.

---

Next: **[Security, Privacy & Google ToS](EN-Security-and-ToS)**
