# YubiKey PAM (sudo + polkit)

Use YubiKey touch instead of typing a password for `sudo` **and** for polkit GUI privilege dialogs (KDE/GNOME "Authentication required"). Password remains a fallback if the key is missing or you do not touch it.

## Why polkit matters

| Path | What prompts | Needs pam_u2f? |
|------|----------------|----------------|
| Terminal `sudo` | `/etc/pam.d/sudo` | Yes |
| KDE/GNOME admin dialogs | polkit → `/etc/pam.d/polkit-1` | Yes |

Many distros ship polkit PAM only as a **vendor** file under `/usr/lib/pam.d/polkit-1`. Without an `/etc/pam.d/polkit-1` override, GUI dialogs keep asking for a password even when YubiKey sudo already works.

## Quick setup (linutil)

1. Install `pam-u2f` (script does this if missing):
   - Arch/CachyOS: `pam-u2f`
   - Debian/Ubuntu: `libpam-u2f`
   - Fedora/RHEL: `pam-u2f`
2. Plug in the YubiKey.
3. Linutil → **Security** → **YubiKey PAM**  
   or from a checkout:

```sh
# From core/tabs/security after linutil extracts tabs, or in the repo:
./yk-pam.sh
# equivalent:
./security-hardening.sh yubikey
```

What the script does:

- Installs pam-u2f (+ pcscd stack where useful)
- Enrolls key to `~/.config/Yubico/u2f_keys` (keeps existing mapping unless you re-enroll)
- Optional second/backup key
- Ensures `/etc/pam.d/polkit-1` exists (copies from `/usr/lib/pam.d/polkit-1` when needed)
- Inserts (idempotent) into **both**:
  - `/etc/pam.d/sudo`
  - `/etc/pam.d/polkit-1`  
  ```
  auth sufficient pam_u2f.so authfile=$HOME/.config/Yubico/u2f_keys cue [prompt=Touch your YubiKey]
  ```
- Backs up patched files as `*.linutil.bak`

## Manual polkit-only fix

If sudo already works with YubiKey but GUI dialogs do not:

```sh
# Create override if missing
sudo cp /usr/lib/pam.d/polkit-1 /etc/pam.d/polkit-1   # Arch-style vendor path

# Or write a minimal stack, then insert pam_u2f after #%PAM-1.0:
sudo tee /etc/pam.d/polkit-1 <<'EOF'
#%PAM-1.0
auth       sufficient   pam_u2f.so authfile=/home/YOURUSER/.config/Yubico/u2f_keys cue [prompt=Touch your YubiKey]
auth       include      system-auth
account    include      system-auth
password   include      system-auth
session    include      system-auth
EOF
```

Replace `YOURUSER` with the login user that owns `~/.config/Yubico/u2f_keys`.

## Manual enrollment (optional)

```sh
mkdir -p ~/.config/Yubico
chmod 700 ~/.config/Yubico
pamu2fcfg | tee ~/.config/Yubico/u2f_keys >/dev/null
chmod 600 ~/.config/Yubico/u2f_keys
# optional backup key:
pamu2fcfg -n | tee -a ~/.config/Yubico/u2f_keys >/dev/null
```

## Test safely

```sh
# sudo
sudo -K
sudo -v    # touch key when prompted

# polkit — any action that needs admin, e.g. managing a system unit
# Prefer touch over password in the KDE/GNOME dialog
```

## Revert

Restore backups or remove the `pam_u2f` lines:

```sh
sudo cp /etc/pam.d/sudo.linutil.bak /etc/pam.d/sudo
sudo cp /etc/pam.d/polkit-1.linutil.bak /etc/pam.d/polkit-1
# or delete /etc/pam.d/polkit-1 to fall back to the vendor file under /usr/lib/pam.d/
```

## Notes

- Non-interactive `sudo` (no TTY) cannot prompt for a touch; it falls through to password and may fail.
- Single-user desktops commonly pin `authfile=` to that user's `u2f_keys`. Multi-user hosts may prefer a shared mapping layout; not covered here.
