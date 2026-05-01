# KDE NTFY Quick Fix Checklist

## One-Liner Installation

```bash
sudo pacman -S ntfy kunifiedpush-distributor notification-daemon --noconfirm
```

## Verify Installation

```bash
# Check packages installed
pacman -Q | grep -E "notification|ntfy|kunified"

# Expected output (at minimum):
# kunifiedpush-distributor <version>
# notification-daemon 3.20.0-7.2
# ntfy 2.7.1
```

## Quick Test

```bash
# Direct ntfy server test (most reliable)
curl -u admin:password -d "Test" https://ntfy.olips.cloud/test

# D-Bus notification test
notify-send "Test Title" "Test Body"

# Check D-Bus service
dbus-send --session --print-reply --dest=org.freedesktop.Notifications \
  /org/freedesktop/Notifications \
  org.freedesktop.Notifications.GetCapabilities
```

## If Tests Fail

| Problem | Command to Check | Solution |
|---------|------------------|----------|
| `notification-daemon` missing | `pacman -Q \| grep notification-daemon` | `sudo pacman -S notification-daemon` |
| `Notify` method not found | `dbus-send ... GetCapabilities` | Restart KDE session |
| 403 Forbidden from server | `curl -u user:pass ...` | Check credentials in config |
| kunifiedpush not responding | `systemctl --user status kunifiedpush-distributor` | `systemctl --user restart kunifiedpush-distributor` |

## Configuration Files

- **kunifiedpush**: `~/.config/KDE/kunifiedpush-distributor.conf`
- **Plasma notifications**: `~/.config/plasmanotifyrc`

## Most Common Issue

**Symptom**: "Could not find slot NotificationsAdaptor::Notify"

**Fix**: 
```bash
sudo pacman -S notification-daemon
```

---

See [KDE-Plasma-NTFY-Notification-Setup.md](KDE-Plasma-NTFY-Notification-Setup.md) for full documentation.
