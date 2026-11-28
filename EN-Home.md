# Overview & Architecture

🌐 **Language:** **English** · [Italiano](IT-Home)

**Antigravity CLI Accounts (`agya`)** lets you manage multiple Google accounts cleanly on Linux for **Google Antigravity CLI (`agy`)**, while keeping your local conversations unified across all profiles.

> **Development Note:** This project was developed by Cristian Salvo Leonardi using Artificial Intelligence (AI) systems.

---

## Why `agya` exists

`agya` is **not** designed to circumvent usage quotas or rate limits. Its goal is to let developers cleanly use the **right Google account for each project**—for example, working on corporate software with a **company account** and working on personal projects with a **personal account**.

By default, `agy` stores a single OAuth token at:

```text
~/.gemini/antigravity-cli/antigravity-oauth-token
```

If you work with separate Google accounts on the same machine (for example, a personal account and a work or client account), switching manually by logging out and logging back in overwrites credentials and loses quick visibility over which account and Google AI plan are active.

`agya` solves this without altering `agy-bin`:

1. **Isolated profile storage (`~/.agy-accounts/profiles/<name>/`)**:
   - `token.json` (`chmod 600`) stores that profile's OAuth token.
   - `meta.json` stores the profile's registered Google email and cached subscription tier (`tier_id`, `tier_name`, `tier_checked_at`).
   - `home/` provides an isolated `$HOME` environment used by `agyas` and `agya shell`.
2. **Unified local sessions**:
   - Conversations (`conversations/`), `brain/`, `history.jsonl`, `settings.json`, `conversation_summaries.db`, and related state remain centralized in `~/.gemini/antigravity-cli/` and symlinked into each profile's `home/`.
   - Any local conversation can be inspected with `agya resume` and resumed with `agy --resume=<ID>` or `agyas <profile> --resume=<ID>`.
3. **Live verification & tier check (`agya list`)**:
   - Launches the official `agy-bin acp` server in an isolated temporary directory (so no phantom conversations are created).
   - Automatically refreshes expired OAuth access tokens if the `refresh_token` is valid, or reports `Scaduto (login)` if re-authentication is required.
   - Queries the active Google AI tier (`Google AI Pro`, `Google AI Plus`, `Google AI Ultra`, `Free`) directly from the official client response.
4. **Strict anti-corruption guard (`safe_sync_token`)**:
   - Before syncing any token file back into a profile, `agya` and the `agy` wrapper verify that the email inside the token strictly matches the email stored in `meta.json`. Cross-account overwrites are blocked.

---

Next: **[Installation & Setup](EN-Installation)** · **[Commands & `agyas` Guide](EN-Commands)**
