# Config and Dotfile Management (GNU stow)

All dotfiles are organized as GNU stow packages under `dotfiles/`. Stow creates symlinks from the repo into your home directory, providing a centralized, version-controlled configuration management system.

## What is GNU Stow?

GNU stow is a symlink farm manager that makes it easy to manage your dotfiles. Instead of copying configuration files around, stow creates symbolic links from your home directory to files in the repository.

**Benefits:**

- Single source of truth for all configurations
- Changes in `$HOME` automatically reflect in the repo
- Easy to version control with git
- Simple to deploy configs to new systems
- No manual file copying or syncing needed

## How Stow Packages Work

Each subdirectory under `dotfiles/` is a separate **stow package**:

```
dotfiles/
├── starship/          ← Package "starship"
│   └── .config/
│       └── starship.toml
├── fish/              ← Package "fish"
│   └── .config/
│       └── fish/
│           └── config.fish
└── ghostty/           ← Package "ghostty"
    └── .config/
        └── ghostty/
            └── config
```

When stowed, the directory structure is mirrored to `$HOME`:

- `dotfiles/starship/.config/starship.toml` → `$HOME/.config/starship.toml`
- `dotfiles/fish/.config/fish/config.fish` → `$HOME/.config/fish/config.fish`

## Using the Linutil Script

**Preferred method:** Use the built-in helper via the TUI:

```
System Setup → Dotfiles Setup
```

The script will:

1. Check if GNU stow is installed (installs if missing)
2. Automatically stow all packages from `dotfiles/` to `$HOME`
3. Create symlinks for each configuration file

**Note:** The script stows ALL packages automatically. Existing files will cause stow to abort with a warning to prevent data loss.

## Manual Stow Commands

For more control, use stow directly from the command line:

```bash
cd dotfiles

# Dry-run (preview changes without making them)
stow -n -v -t ~ starship

# Stow specific packages
stow -t ~ fish starship ghostty

# Stow everything
stow -t ~ */

# Adopt existing files into the repo (use with care!)
stow --adopt -t ~ starship

# Unstow/remove symlinks
stow -D -t ~ starship

# Restow (useful after updating package contents)
stow -R -t ~ fish
```

## Available Packages

Current packages in the repository:

- **aichat** - AI chat CLI configuration
- **atuin** - Shell history sync tool
- **clamav** - Antivirus configuration
- **fastfetch** - System information tool
- **fish** - Fish shell configuration
- **ghostty** - Terminal emulator settings
- **starship** - Cross-shell prompt

## Adding New Dotfiles

To add a new configuration to the repository:

1. **Create a new package directory:**

   ```bash
   mkdir dotfiles/neovim
   ```

2. **Mirror the target structure:**

   ```bash
   # For ~/.config/nvim/init.lua:
   mkdir -p dotfiles/neovim/.config/nvim
   cp ~/.config/nvim/init.lua dotfiles/neovim/.config/nvim/
   ```

3. **Remove the original and stow:**

   ```bash
   rm -rf ~/.config/nvim
   cd dotfiles && stow -t ~ neovim
   ```

4. **Commit to git:**
   ```bash
   git add dotfiles/neovim
   git commit -m "Add neovim configuration"
   ```

The linutil script will automatically detect and stow any new packages on next run!

## Handling Conflicts

**Problem:** Stow refuses to create symlinks if files already exist.

```
WARNING! stowing starship would cause conflicts:
  * existing target is not owned by stow: .config/starship.toml
```

**Solutions:**

1. **Backup and remove** (safest):

   ```bash
   mv ~/.config/starship.toml ~/.config/starship.toml.backup
   stow -t ~ starship
   ```

2. **Adopt existing files** (advanced):

   ```bash
   # Moves existing files INTO the repo, replacing repo versions
   stow --adopt -t ~ starship
   git diff  # Check what changed!
   ```

   ⚠️ Warning: `--adopt` overwrites repo files with your local versions. Review changes before committing.

3. **Force overwrite** (dangerous):
   ```bash
   # Deletes existing files and creates symlinks
   stow --override='.*' -t ~ starship
   ```
   ⚠️ Warning: This will delete your existing files!

## Important Notes

- **Symlinks = Live editing:** Changes made to files in `$HOME` directly modify the repo files
- **Secrets:** For config files with API keys (like aichat), use environment variables: `${OPENAI_API_KEY}`
- **Not for everything:** Don't stow binary files, caches, or generated content
- **Check before committing:** Always review changes before pushing to git
- **Unstowing:** Removes symlinks but does NOT create copies - files only exist in the repo

## Troubleshooting

**Symlink shows up broken:**

- Verify the repo path is correct
- Check file permissions

**Stow says "BUG in find_stowed_path":**

- This is a harmless stow warning, ignored by the script

**Want to use config on new machine:**

```bash
git clone <repo>
cd linutil
./core/tabs/system-setup/dotfiles-setup.sh
```

**Undo everything:**

```bash
cd dotfiles
stow -D -t ~ */  # Removes all symlinks
```
