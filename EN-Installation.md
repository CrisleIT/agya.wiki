# Installation & Setup

🌐 **Language:** **English** · [Italiano](IT-Installazione)

---

## Requirements

- **OS:** Linux (with `bash`, `realpath`, `getent`)
- **Antigravity CLI:** Official `agy` already installed on the system
- **Python 3:** Standard library only (no `pip` dependencies required)

---

## Standard Installation

```bash
git clone https://github.com/crisleit/agya.git
cd agya
chmod +x agy-account agy-wrapper
./agy-account install
source ~/.bashrc
```

### What `./agy-account install` performs

1. **Preserves the native binary as `agy-bin`**:
   - Searches `~/.local/bin`, `/usr/local/bin`, `/usr/bin`, `~/.gemini/antigravity-cli/bin`, and `$PATH` for the native `agy` / `agy-bin` executable.
   - Moves or copies the original executable to `~/.local/bin/agy-bin` without modifying it.
2. **Installs the wrapper & CLI commands**:
   - Copies `agy-wrapper` to `~/.local/bin/agy`.
   - Symlinks `agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, and `agy-as` to `agy-account`.
   - When run with write access to `/usr/local/bin` (e.g., as `root` or via `sudo`), also creates symlinks in `/usr/local/bin/`.
3. **Unifies existing local sessions (`repair_all_conversations`)**:
   - Migrates any previously isolated conversation databases from profile sub-homes into `~/.gemini/antigravity-cli/` and ensures unified symlinks exist.
4. **Configures Bash tab completion**:
   - Updates `~/.bashrc` idempotently using `# >>> agya completion >>>` / `# <<< agya completion <<<` markers.

---

## Installing as a Standard User vs `root`

- **Standard user (recommended for personal workstations):**
  - Run `./agy-account install` without `sudo`. Everything installs cleanly into `~/.local/bin/`.
  - Make sure `~/.local/bin` is in your `PATH`:
    ```bash
    export PATH="$HOME/.local/bin:$PATH"
    ```
- **System-wide / `root`:**
  - Running as `root` (or with `sudo`) installs into both `$REAL_HOME/.local/bin/` and `/usr/local/bin/`.

---

## Updating

Pull the latest version from GitHub and re-run `install`:

```bash
cd /path/to/agya
git pull
./agy-account install
```

Check your installed version anytime:

```bash
agya version
```

---

## Uninstalling

1. Restore the original native binary:
   ```bash
   mv ~/.local/bin/agy-bin ~/.local/bin/agy
   ```
2. Remove the symlinks (`agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as`) from `~/.local/bin/` (and `/usr/local/bin/` if created there).
3. Optionally remove stored profiles (`~/.agy-accounts/`) and the `# >>> agya completion >>>` block in `~/.bashrc`.

---

Next: **[Commands & `agyas` Guide](EN-Commands)**
