# Security, Privacy & Google Terms of Service

🌐 **Language:** **English** · [Italiano](IT-Sicurezza-e-ToS)

---

## Local Credential Security

- **Restrictive permissions:** `~/.agy-accounts` and `~/.agy-accounts/profiles` are created with `0700` permissions; every `token.json` is written atomically and protected with `0600` (`rw-------`).
- **Profile name validation:** All commands accepting profile names enforce `[A-Za-z0-9._-]+` (disallowing `.` and `..`) to prevent path traversal.
- **Anti-corruption email check:** Both `safe_sync_token` (`agy-account`) and `sync_on_exit` (`agy-wrapper`) refuse to overwrite a profile's `token.json` unless the email in the token matches `meta.json`.
- **Safe temporary workspaces:** `agya login` creates a private `mktemp -d` directory (`0700`) with signal cleanup traps, and `agya list` probes `agy-bin acp` inside disposable `mktemp -d` directories without polluting shared conversations.

---

## Compliance with Google Terms of Service

**Antigravity CLI Accounts (`agya`)** is built strictly as a **local profile management utility**:

1. **Official binary & documented interface only:**
   - Never patches, modifies, or decompiles `agy-bin`.
   - Never extracts Google OAuth client secrets or calls private backend APIs outside `agy-bin`.
   - Never acts as an OAuth bridge, proxy, or API wrapper for non-Google third-party harnesses/clients.
2. **Using the right account for each project (no quota circumvention):**
   - `agya` is **not** intended to bypass or evade usage limits, rolling caps, or quotas. It is designed solely to help users switch cleanly between separate legitimate accounts depending on context—for example, using a **company account** for business/corporate development and a **personal account** for personal projects.
   - **Prohibited use:** Do **not** use multiple accounts or external automation to evade rate limits, rolling usage caps, or `429` (`RESOURCE_EXHAUSTED`) quotas. Quota circumvention can violate the *Google Terms of Service* and *Google Antigravity Additional Terms of Service*, risking account suspension (`403 PERMISSION_DENIED`).

---

## Developer & License

- **Name:** Cristian Salvo Leonardi
- **Website:** [https://www.crisle.it](https://www.crisle.it)
- **Development:** Developed using Artificial Intelligence (AI) systems
- **License:** Apache License 2.0 (`LICENSE` / `NOTICE` in the repository — applies solely to `agya`'s files; Google Antigravity CLI remains subject to Google's Terms of Service)

---

> [!CAUTION]
> **⚠️ Disclaimer — No Automatic Account Rotation**
>
> **Antigravity CLI Accounts (`agya`)** will **never implement automatic account rotation** (nor automatic failover upon hitting usage limits, rate limits, or `429` errors), as doing so would violate the Terms of Service of the original software (**Google Antigravity**).
>
> All profile switching is strictly manual and initiated by the user.
