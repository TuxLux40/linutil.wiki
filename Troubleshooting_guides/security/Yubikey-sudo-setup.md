# YubiKey Sudo (No Password)

Use YubiKey touch instead of typing password for `sudo`. Falls back to password if key missing.

## Quick Setup

Install `pam_u2f` first:

- Arch: `pam-u2f`
- Debian/Ubuntu: `libpam-u2f`
- Fedora/RHEL: `pam-u2f`

Then run the script:

Run the repo’s script. It will back up your current settings, add the PAM line, and enroll your YubiKey.

```fish
# Run the setup script
fish ~/Projects/TL40-Dots/scripts/yk-pam.sh
```

What you’ll see during enrollment:

- The LED on the YubiKey will blink.
- Touch the key when asked.
- The mapping file is written to `~/.config/Yubico/u2f_keys`.

You can optionally add a second backup YubiKey if you have one (the script will try once and skip silently if none is present).

---

---

4. What the script changes (exactly)

- Creates a backup at `~/pam_u2f_backup.tgz` containing:

  - `/etc/pam.d/sudo` (PAM sudo config)
  - `/etc/u2f_mappings` (if present)
- Appends this line to `/etc/pam.d/sudo`:

  `auth       sufficient   pam_u2f.so cue`
- Creates your per-user mapping file (owned by you):

  `~/.config/Yubico/u2f_keys`
- Sets secure permissions (`700` for the directory and `600` for the file).
- Optionally appends a second line for a backup YubiKey.

---

---

5. Manual enrollment (optional)

If you prefer to enroll manually or you’re on another machine without this repo, do:

```fish
# 1) Ensure the package is installed
# Arch/Manjaro:  pam-u2f
# Debian/Ubuntu: libpam-u2f
# Fedora/RHEL:   pam-u2f

# 2) Create the config directory with safe permissions
mkdir -p ~/.config/Yubico
chmod 700 ~/.config/Yubico

# 3) Enroll your primary key (touch the key when it blinks)
pamu2fcfg | tee ~/.config/Yubico/u2f_keys >/dev/null
chmod 600 ~/.config/Yubico/u2f_keys

# 4) (Optional) Enroll a second/backup key (touch that key now)
pamu2fcfg -n | tee -a ~/.config/Yubico/u2f_keys >/dev/null
```

Add the PAM rule for sudo:

```fish
# Append pam_u2f to sudo PAM. You will be asked for your password.
echo 'auth       sufficient   pam_u2f.so cue' | sudo tee -a /etc/pam.d/sudo >/dev/null
```

If you ran the above with `sudo` and want to create the mapping file for your login user instead of root, use:

```fish
set -l u $SUDO_USER
set -l h (eval echo ~$u)
mkdir -p $h/.config/Yubico
chmod 700 $h/.config/Yubico
sudo -u $u pamu2fcfg | sudo -u $u tee $h/.config/Yubico/u2f_keys >/dev/null
sudo -u $u pamu2fcfg -n | sudo -u $u tee -a $h/.config/Yubico/u2f_keys >/dev/null
chmod 600 $h/.config/Yubico/u2f_keys
```

---

---

6. How to test safely

```fish
# Forget cached sudo credentials (forces a fresh auth next time)
sudo -K

# Ask sudo to validate again
sudo -v
```

- You should see a prompt telling you to touch the YubiKey. Touch it.
- If you don’t touch or the key isn’t present, sudo should fall back to your password.

You can also run the included check script:

```fish
fish ~/Projects/TL40-Dots/scripts/sudo_diag.sh
```

---

---

7. Add a second (backup) YubiKey later

You can safely append another line for a second key any time:

```fish
pamu2fcfg -n | tee -a ~/.config/Yubico/u2f_keys >/dev/null
```

If you’re doing this while running `sudo`, see the “Manual enrollment” section for writing to the correct user’s home.

---

---

8. Recovery and rollback

If something goes wrong or you don’t like the change:

- Remove the last line you added to `/etc/pam.d/sudo`:

```fish
# Remove last line (the pam_u2f line) from the sudo PAM file
sudo sed -i '$ d' /etc/pam.d/sudo
```

- Restore the backup archive created by the script (if needed):

```fish
# Inspect what’s inside the backup
tar -tzf ~/pam_u2f_backup.tgz

# Restore (be careful: overrides current files)
sudo tar -C / -xzf ~/pam_u2f_backup.tgz
```

- You can also disable the feature just by temporarily moving your mapping file:

```fish
mv ~/.config/Yubico/u2f_keys ~/.config/Yubico/u2f_keys.disabled
```

---

---

9. Troubleshooting (common issues)

- “pamu2fcfg: command not found”

  - Install the right package: Arch `pam-u2f`, Debian/Ubuntu `libpam-u2f`, Fedora/RHEL `pam-u2f`.
- LED never blinks / no touch prompt

  - Reinsert the YubiKey and try again.
  - Ensure `pam_u2f` is actually listed in `/etc/pam.d/sudo`.
  - Some desktop environments or remote sessions can swallow prompts; try from a plain terminal.
- Sudo still asks for a password only, never for touch

  - Confirm this line exists (exactly) in `/etc/pam.d/sudo`:
    - `auth       sufficient   pam_u2f.so cue`
  - And confirm your `~/.config/Yubico/u2f_keys` file exists and is readable by your user.
- “Permission denied” writing `u2f_keys`

  - Make sure the directory exists and has the right permissions:
    - `mkdir -p ~/.config/Yubico && chmod 700 ~/.config/Yubico`
  - When running commands under `sudo`, write the file as your real user (see the manual section using `sudo -u` + `tee`).
- I get locked out of `sudo`

  - With `sufficient`, you should still be able to use your password if the key isn’t present.
  - If you must, remove the `pam_u2f` line from `/etc/pam.d/sudo` (see rollback above).

---

---

## PAM control flags and what they do:

**Question**: I added `pam_u2f` as "`sufficient`" at the first position in `pam.d/sddm`, while `pam_unix` still has the default "`required`" value. Why did I still have to touch the YubiKey even though I already entered my password? I.e. why didn't `pam_unix` succeed and skip `pam_u2f` since the latter is set to `sufficient`?

**Explanation**: The behavior is determined by the **order and meaning of PAM control flags**:

- **`sufficient`** means: If this module succeeds, authentication is *immediately* considered successful and the remaining `auth` modules are *skipped*. If it fails, execution simply continues to the next module.
- **`required`** means: This module _must_ succeed, but even after success, the *next modules are still checked*. A failure results in overall failure at the end, even if other modules succeeded.
- `requisite`: Like required, but aborts immediately if it fails (fast hard fail).
- `optional`: The result does not matter; it only counts if no other module in the chain determines the status. Often used for convenience features (e.g., `pam_kwallet`).

**In this case:**

```pam
auth sufficient pam_u2f.so
auth required   pam_unix.so
```

- **If you touch the YubiKey first:** → `pam_u2f` succeeds (sufficient) → authentication is immediately successful, `pam_unix` is skipped.
- **If you only enter your password:**
  → SDDM still calls `pam_u2f` first because it's at the top of the stack.
  → `pam_u2f` waits for the YubiKey touch (because it doesn't simply "skip", but waits for success or failure).
  → Only after touching the YubiKey (or timeout/failure) does execution continue to `pam_unix`.

**In short:**
The first module is always _executed_ – and with `pam_u2f`, that means: It waits for the YubiKey, even if you've already entered your password. Only when `pam_u2f` fails or times out does `pam_unix` get a turn.

**Solution:**
If you want the password to work _without_ the YubiKey, set `pam_u2f` to `optional` or place `pam_unix` first with `sufficient`/`required` and `pam_u2f` afterward as `optional`.

**Example for "either password or YubiKey":**

```pam
auth sufficient pam_unix.so
auth sufficient pam_u2f.so
```

→ The first successful module is enough, but both are tried in sequence.

**Example for "password required, YubiKey optional":**

```pam
auth required pam_unix.so
auth optional pam_u2f.so
```

→ Password is required, YubiKey is optional.

## FAQ

### Per-user vs system-wide mapping?

This guide uses a per-user mapping at `~/.config/Yubico/u2f_keys`. System-wide is also possible with `authfile=/etc/security/u2f_keys` in the PAM line, but then you must manage that file for all users. Per-user is simpler.

### Is the `u2f_keys` file sensitive?

It doesn’t contain your private key, but it does identify which security keys are allowed. Keep it owned by you with `600` permissions to avoid tampering.

### Does this work for `su`, login manager, SSH, etc.?

This guide only changes `sudo`. Other services can also use `pam_u2f`, but they need their own PAM config lines.

---

## Uninstall / revert completely

1. Remove the `pam_u2f` line from `/etc/pam.d/sudo`:

```fish
sudo sed -i '/pam_u2f\.so/d' /etc/pam.d/sudo
```

2. Optionally delete your mapping file:

```fish
rm -f ~/.config/Yubico/u2f_keys
rmdir ~/.config/Yubico ^/dev/null; and true
```

## References

- [Yubico Guide on pam-u2f](https://developers.yubico.com/pam-u2f/)
- [Arch Linux Wiki](https://wiki.archlinux.org/title/PAM)
- [What to do when locked out due to too many failed attempts](https://wiki.archlinux.org/title/Security#Lock_out_user_after_three_failed_login_attempts)
- [PAM Project GitHub](https://github.com/linux-pam/linux-pam)
