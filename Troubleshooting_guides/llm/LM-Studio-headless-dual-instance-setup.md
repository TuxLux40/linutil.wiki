# LM Studio: fixing a broken `lms` CLI and running it headless across both CachyOS instances

This guide covers running LM Studio's OpenAI-compatible API server (`:1234`) as a true background service on the gaming PC — no GUI window, starts at boot, and shared between the `os93-pc` and `os93-steam-pc` CachyOS installs so models/conversations aren't duplicated across NVMes.

## Key Concepts

- **`lms`**: LM Studio's CLI, a `bun build --compile` binary with the app embedded. `lms server start` boots the inference backend headlessly (`--run-as-service`), independent of the GUI window.
- **AUR `lmstudio-beta`**: the package this was installed from. Its shipped `lms` binary was defective — see below.
- **Home pointer vs. models directory**: LM Studio has exactly one relocation primitive, `~/.lmstudio-home-pointer` (plain text file with a path), which moves the *entire* managed home (models + conversations + settings + credentials). There's no separate "just models" directory setting.
- **System-level vs. user systemd unit**: a `systemctl --user` unit needs either an active login session or `loginctl enable-linger` to survive to boot without login. On this box, `enable-linger` is a known trap on the gamescope instance (see the Gamescope DRM-master article) — so this uses a real `/etc/systemd/system/` unit instead, which never touches login-session machinery.

## The Broken CLI (aur/lmstudio-beta)

Every `lms` subcommand failed:

```
$ lms server start
error: Script not found "server"
```

`lms --help` printed **Bun's own** generic CLI help, not LM Studio's — the tell that the binary is just bare `bun` with no app embedded. Confirm with:

```bash
strings ~/.lmstudio/bin/lms | grep -ci lmstudio   # 0 = broken, ~100 = real
```

Worse: the app **re-copies** `~/.lmstudio/bin/lms` from `/opt/LM-Studio/resources/app/.webpack/lms` on every launch (its own bootstrap/self-heal), and that vendor copy was the same broken binary — so patching only the user copy reverts itself.

### Fix — extract the real binary from the official AppImage

```bash
# 1. Get the official AppImage (works headless, no display needed for extraction)
curl -L -o lmstudio.AppImage "https://lmstudio.ai/download/latest/linux/x64?format=AppImage"
chmod +x lmstudio.AppImage
./lmstudio.AppImage --appimage-extract

# 2. Verify it's real (should be ~100, not 0)
strings squashfs-root/resources/app/.webpack/lms | grep -ci lmstudio

# 3. Patch BOTH copies — the user one AND the vendor one it self-heals from
cp squashfs-root/resources/app/.webpack/lms ~/.lmstudio/bin/lms
chmod +x ~/.lmstudio/bin/lms
sudo cp squashfs-root/resources/app/.webpack/lms /opt/LM-Studio/resources/app/.webpack/lms
sudo chmod +x /opt/LM-Studio/resources/app/.webpack/lms
```

Skipping the vendor copy means the fix silently reverts next time the app/service (re)launches.

## Running It Headless

`lms server start` needs **no display server at all** — confirmed with a fully stripped environment:

```bash
env -i HOME=/home/oliver PATH="/home/oliver/.lmstudio/bin:/usr/bin" \
  /home/oliver/.lmstudio/bin/lms server start
# → Success! Server is now running on port 1234
```

No `DISPLAY`, `WAYLAND_DISPLAY`, `DBUS_SESSION_BUS_ADDRESS`, or `XDG_RUNTIME_DIR` needed — safe to run as a true system service.

### systemd unit (`/etc/systemd/system/lmstudio-server.service`)

```ini
[Unit]
Description=LM Studio local API server
After=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
User=oliver
ExecStart=/home/oliver/.lmstudio/bin/lms server start
ExecStop=/home/oliver/.lmstudio/bin/lms server stop

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now lmstudio-server.service
```

`Type=oneshot` + `RemainAfterExit=yes` because `lms server start` is a controller command that forks the real backend and exits immediately — it's not itself the long-running process, so `Type=forking` mistracks it.

**Do not** use `loginctl enable-linger` + a user unit for this. It works, but it's the exact mechanism that caused the gamescope DRM boot-loop on `os93-steam-pc` previously (seatless session denied DRM master). A system-level unit with `User=` sidesteps login-session/linger entirely.

## Shared Home Across Both CachyOS Instances

`os93-pc` and `os93-steam-pc` are two separate CachyOS installs on the same physical box, each with its own `/home` and NVMe. To avoid downloading the same multi-GB models twice and to keep one consistent LM Studio "brain" (models, conversations, settings) regardless of which OS boots:

```bash
# consolidate the WHOLE ~/.lmstudio home onto shared storage (not just models/)
mkdir -p /mnt/ssd1tb/lmstudio-home
rsync -a ~/.lmstudio/ /mnt/ssd1tb/lmstudio-home/

# kill any live backend FIRST — it actively rewrites .internal/* and will
# fight rm -rf, recreating files mid-delete
pkill -9 -f "lmstudio-beta|/opt/LM-Studio"

rm -rf ~/.lmstudio
ln -s /mnt/ssd1tb/lmstudio-home ~/.lmstudio
```

fstab entry on **both** instances (`nofail` so boot never hangs if the drive's briefly unavailable):

```
UUID=<shared-ssd-uuid> /mnt/ssd1tb ext4 defaults,nofail 0 2
```

A plain symlink of the whole home dir — not the `~/.lmstudio-home-pointer` mechanism — because the pointer only supports relocating everything at once, which happens to be exactly what's wanted here anyway. Same idea as `OLLAMA_MODELS`, just applied to the whole app directory instead of one env var.

### Provisioning the second instance without booting into it

`os93-steam-pc` didn't have LM Studio installed and wasn't currently booted. No `arch-chroot` needed — mounting its root partition directly and writing files onto it works fine, since nothing needs to *execute* there, only exist on disk for the next boot:

```bash
sudo mount /dev/nvme1n1p2 /mnt/instance2                       # its root fs, offline
sudo rsync -a /opt/LM-Studio/ /mnt/instance2/opt/LM-Studio/     # the fixed install, ~2.3G
sudo ln -s /mnt/ssd1tb/lmstudio-home /mnt/instance2/home/oliver/.lmstudio
# + same fstab entry and systemd unit file, written to /mnt/instance2/etc/... directly,
# + manually symlinked into /mnt/instance2/etc/systemd/system/multi-user.target.wants/
sudo umount /mnt/instance2
```

Both instances have UID 1000 for `oliver`, so the shared-home permissions just work with no extra `chown`.

## Verification

```bash
systemctl status lmstudio-server.service     # active (exited), enabled
curl -s http://localhost:1234/v1/models      # 200, lists local models
lms ls                                       # models visible through the symlink
```

## Troubleshooting Checklist

- `lms <anything>` says `Script not found "X"` and `lms --help` looks like generic Bun help → broken binary, re-extract from the official AppImage (see above). Don't just patch `~/.lmstudio/bin/lms` — also patch `/opt/LM-Studio/resources/app/.webpack/lms`, or it reverts.
- `rm -rf ~/.lmstudio` fails with "Directory not empty" and files keep reappearing → a live backend process (`lmstudio-beta`, `/opt/LM-Studio/...`) is still running and rewriting its state directory. `pkill -9` it first.
- Server works interactively but not at boot → check the unit is a *system* unit (`/etc/systemd/system/`), not a user unit relying on `loginctl enable-linger` (known to break gamescope on this box).
- Models "missing" after moving to shared storage → check the symlink target (`ls -la ~/.lmstudio`) and that `/mnt/ssd1tb` is actually mounted (`df -h /mnt/ssd1tb`); the `nofail` fstab option means a missing drive won't block boot, but LM Studio will show zero models if it's not mounted.

## Quick Commands

```bash
# Server lifecycle
lms server start
lms server stop
lms server status

# Models
lms ls
lms get <model>

# Service
sudo systemctl status lmstudio-server.service
sudo systemctl restart lmstudio-server.service
journalctl -u lmstudio-server.service -n 50 --no-pager
```

---

Fixed and validated 2026-07-10 on `os93-pc` (system unit + shared home confirmed working with a fully stripped environment) and provisioned onto `os93-steam-pc` via direct offline mount (untested until that instance is next booted, but mechanically identical to the validated setup).
