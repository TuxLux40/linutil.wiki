# KDE Plasma NTFY Notification Setup & Troubleshooting

## Overview
This guide documents how to properly set up NTFY push notifications in KDE Plasma with kunifiedpush-distributor, including troubleshooting common issues.

## Prerequisites
- KDE Plasma 6.x (tested on 6.6.4)
- ntfy server (e.g., https://ntfy.olips.cloud)
- Access to server credentials

## Installation

### Step 1: Install Required Packages

```bash
# Install ntfy CLI client
sudo pacman -S ntfy --noconfirm

# Install kunifiedpush-distributor (usually part of plasma-workspace)
sudo pacman -S kunifiedpush-distributor --noconfirm

# Install notification daemon (CRITICAL - often forgotten)
sudo pacman -S notification-daemon --noconfirm
```

### Step 2: Configure NTFY in KDE Notification Settings

1. Open **System Settings** → **Notifications** → **Configure Event Source**
2. In the sidebar, look for **Push Notifications** or **kunifiedpush**
3. Select **NTFY** as the push provider
4. Configure:
   - **URL**: Your ntfy server (e.g., `https://ntfy.olips.cloud`)
   - **Username**: Your server username
   - **Password**: Your server password
   - **Auth Method**: Basic

Configuration is stored in: `~/.config/KDE/kunifiedpush-distributor.conf`

### Step 3: Verify Configuration

```bash
# Check configuration file
cat ~/.config/KDE/kunifiedpush-distributor.conf

# Expected output should show:
[Ntfy]
AuthMethod=Basic
Secret=<your_password>
Url=https://ntfy.olips.cloud
Username=admin

[PushProvider]
Type=Ntfy
```

## Testing NTFY Connectivity

### Test Direct curl (without D-Bus)

```bash
# Test with proper authentication
curl -u username:password -d "Test message" https://your-ntfy-server.com/topic-name

# Example:
curl -u admin:'Neatness3-Mule1-Kept2' -d "Test notification" https://ntfy.olips.cloud/test
```

### Test via notify-send (D-Bus)

```bash
# Send test notification
notify-send "Test Title" "Test Body"

# Check if it appears
```

## Troubleshooting

### Issue 1: "Test Notification" Fails in System Settings

**Symptom:**
```
QDBusConnection: couldn't handle call to Notify, no slot matched
Could not find slot NotificationsAdaptor::Notify
```

**Root Cause:**
The `notification-daemon` package is NOT installed. While KDE Plasma has partial notification support, it lacks the complete `org.freedesktop.Notifications` D-Bus interface.

**Solution:**
```bash
sudo pacman -S notification-daemon --noconfirm
# Then restart your session or:
kill <plasmashell_pid>  # Plasmashell will auto-restart
```

### Issue 2: "403 Forbidden" Error When Publishing to NTFY

**Symptom:**
```json
{"code":40301,"http":403,"error":"forbidden"}
```

**Root Cause:**
- Server requires authentication
- Credentials not properly configured
- Username/password incorrect

**Solution:**
1. Verify credentials: `curl -u username:password https://your-server.com/test`
2. Update kunifiedpush config with correct credentials
3. Restart kunifiedpush-distributor:
   ```bash
   systemctl --user restart kunifiedpush-distributor
   ```

### Issue 3: kunifiedpush-distributor Not Running

**Symptom:**
- Notifications don't arrive
- Cannot connect to ntfy server
- D-Bus errors about kunifiedpush

**Solution:**
```bash
# Check if running
systemctl --user status kunifiedpush-distributor

# Start it
systemctl --user start kunifiedpush-distributor

# Enable on login
systemctl --user enable kunifiedpush-distributor

# Check status/errors
dbus-send --session --print-reply --dest=org.unifiedpush.Distributor.kde \
  /org/unifiedpush/Distributor \
  org.kde.kunifiedpush.Management.status

# Check error message
dbus-send --session --print-reply --dest=org.unifiedpush.Distributor.kde \
  /org/unifiedpush/Distributor \
  org.kde.kunifiedpush.Management.errorMessage
```

### Issue 4: D-Bus Interface Methods Don't Work

**Symptom:**
```
Error: org.freedesktop.DBus.Error.UnknownMethod: No such method 'Notify'
```

**Diagnosis:**

Test D-Bus methods directly:
```bash
# Test GetCapabilities (usually works)
dbus-send --session --print-reply \
  --dest=org.freedesktop.Notifications /org/freedesktop/Notifications \
  org.freedesktop.Notifications.GetCapabilities

# Test Notify (fails without notification-daemon)
dbus-send --session --print-reply \
  --dest=org.freedesktop.Notifications /org/freedesktop/Notifications \
  org.freedesktop.Notifications.Notify \
  string:"test" uint32:0 string:"" string:"Title" string:"Body" \
  array:string: dict:string:string: int32:5000
```

**Solution:**
- If GetCapabilities works but Notify fails → install `notification-daemon`
- If GetCapabilities fails → restart plasmashell and systemd user session

## Service Verification

### Check Installed Packages

```bash
# Verify all required packages
pacman -Q | grep -E "notification|plasma-workspace|knotif|kunified"

# Expected output:
knotifications 6.25.0-1.1
kunifiedpush-distributor <version>
notification-daemon 3.20.0-7.2
ntfy 2.7.1
plasma-workspace 6.6.4-1.1
```

### Check D-Bus Services

```bash
# List active D-Bus services
dbus-send --session --print-reply --dest=org.freedesktop.DBus \
  /org/freedesktop/DBus org.freedesktop.DBus.ListNames

# Should include:
# org.freedesktop.Notifications
# org.unifiedpush.Distributor.kde
# org.kde.kunifiedpush.Management
```

### Check Systemd Services

```bash
# List user services
systemctl --user list-units --type=service

# Should include:
# kunifiedpush-distributor.service (running)

# Check logs
journalctl --user -u kunifiedpush-distributor -n 50
```

## Advanced Configuration

### Enable Debug Logging

```bash
# Set KDE logging rules
export QT_LOGGING_RULES="org.kde.kunifiedpush.*=true"

# Run kunifiedpush with debug
kunifiedpush-distributor

# Check logs
journalctl --user | grep kunified
```

### Manual NTFY Publishing

```bash
# Publish directly to ntfy server
ntfy publish -t "My Title" "https://ntfy.olips.cloud/my-topic" "Message body"

# Or use curl
curl -H "Title: My Title" \
     -d "Message body" \
     https://ntfy.olips.cloud/my-topic
```

### Configuration Files

| File | Purpose |
|------|---------|
| `~/.config/KDE/kunifiedpush-distributor.conf` | kunifiedpush config |
| `/etc/xdg/plasmanotifyrc` | Default plasma notification settings |
| `~/.config/plasmanotifyrc` | User plasma notification settings |

## Reference

### D-Bus Interfaces

- **org.freedesktop.Notifications**: Standard notification interface (provided by notification-daemon)
- **org.kde.kunifiedpush.Management**: kunifiedpush configuration interface
- **org.unifiedpush.Distributor1**: UnifiedPush standard interface

### Package Sources

- `notification-daemon`: Provides complete D-Bus Notifications interface
- `ntfy`: ntfy.sh client tool
- `kunifiedpush-distributor`: KDE unified push provider
- `knotifications`: KDE notification framework
- `plasma-workspace`: KDE Plasma workspace

## Related Issues

- **Missing `notification-daemon`**: Most common cause of test notification failure
- **Wrong credentials**: 403 errors from ntfy server
- **Service not started**: kunifiedpush-distributor not in PATH or not started
- **Wayland issues**: Some notification methods don't work on Wayland (try X11)

## See Also

- [KDE Notifications Documentation](https://develop.kde.org/frameworks/knotifications/)
- [NTFY.sh Official Documentation](https://docs.ntfy.sh/)
- [UnifiedPush Specification](https://unifiedpush.org/)
- [D-Bus Specification](https://dbus.freedesktop.org/doc/dbus-daemon.1.html)
