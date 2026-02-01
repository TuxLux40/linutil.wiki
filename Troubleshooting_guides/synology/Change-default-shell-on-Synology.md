# How to Change the Default Shell in the Synology NAS CLI

## 1. Connect via SSH and Verify the Current State

- Connect to your NAS via SSH: `ssh your-user@your-nas-ip` (e.g., `ssh admin@192.168.1.100`).
- Check if Fish is installed:

```bash
which fish
```

- Expected output: `/usr/local/bin/fish`. If not, install Fish first (e.g., via Entware or Package Center). Happy to help if needed.
- Check your current shell:

```bash
echo $SHELL
```

- Typically `/bin/sh` or `/bin/bash` on Synology.
- Inspect the contents of `~/.profile`:

```bash
cat ~/.profile
```

- Look for lines with `export` or `exec`. Remove broken entries like `export SHELL= `/usr/local/bin/fish`` (with backticks) or typos.

## 2. Fix the Configuration

- Edit `~/.profile` with an editor (nano is easy if installed; otherwise use vi or edit via WinSCP/File Station):

```bash
nano ~/.profile
```

- Delete any broken lines (e.g., with backticks or invalid characters).
- Add these correct lines instead (to set Fish as the default shell):

  ```bash
  export SHELL=/usr/local/bin/fish
  exec /usr/local/bin/fish
  ```

  - Explanation:
  - `export SHELL=...`: Sets the `$SHELL` environment variable to Fish (useful for scripts/tools).
  - `exec /usr/local/bin/fish`: Replaces the current login shell process with Fish. Happens automatically on each login (e.g., SSH).
  - Important: No backticks and no quotes around the path (unless it contains spaces, which it does not). Save and exit (nano: Ctrl+O, Enter, Ctrl+X).

- If `~/.profile` does not exist, create it with `touch ~/.profile` and edit it.
- Alternative: Add to `~/.bashrc` (if `.profile` is not sourced):
  Same idea, but in `~/.bashrc`:

  ```bash
  nano ~/.bashrc
  ```

  Add at the end:

  ```bash
  if [ "$SHELL" != "/usr/local/bin/fish" ]; then
    exec /usr/local/bin/fish
  fi
  ```

  This prevents infinite loops.

## 3. Apply and Test the Changes

- Reload the configuration (without reboot):

  ```bash
  source ~/.profile
  ```

  - Or log out and log back in: `exit` and reconnect via SSH.

- Test Fish: After login the prompt should look like Fish (e.g., colors and `>` prompt). Check:

  ```bash
  echo $SHELL
  ```

- It should print `/usr/local/bin/fish`.
- `fish --version` should work without "command not found".
- If it still fails:
- Start a manual Fish session: `/usr/local/bin/fish` (should start without errors).
- Check for syntax errors in the file: `sh -n ~/.profile` (reports errors without executing).
- Synology-specific: DSM sometimes loads only `~/.bash_profile` or `~/.cshrc`. Try:

  ```bash
  nano ~/.bash_profile
  ```

  And add the same two lines there.
