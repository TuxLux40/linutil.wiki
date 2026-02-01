# Config and Dotfile Management (GNU stow)

All dotfiles are organized as GNU stow packages under `dotfiles/`. Stow creates symlinks from the repo into your home directory.

## Preferred: via linutil

Use the built-in helper: System Setup → Dotfiles Management (GNU stow). It lists packages, backs up conflicts to `~/.config-backup-<timestamp>`, and then runs stow.

## Manual stow commands

```bash
cd dotfiles

# dry-run (no changes)
stow -n -v -t ~ kde

# stow specific packages
stow -t ~ fish starship ghostty

# stow everything
stow -t ~ */

# adopt existing files into the repo (use with care)
stow --adopt -t ~ kde

# unstow/remove
stow -D -t ~ kde
```

## Packages (examples)

- shell: `.bashrc`, `fish/`, `starship/`
- terminal: `ghostty/`
- tools: `fastfetch/`, `atuin/`, `aichat/` (contains secrets via env vars like `${OPENAI_API_KEY}`)
- system: `system.yaml` (blendOS only)

Notes:

- Stow uses symlinks; changes in `~` affect the repo files.
- For secrets, create a local `.env` (gitignored) and export needed vars before running tools.
- Use `stow --adopt` only if you intend to move existing local configs into the repo.
