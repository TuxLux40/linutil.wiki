# Recovering Lost Steam Save Games on Linux (Proton/Wine)

This guide explains how to recover Steam save games that were lost after moving a game between Steam Libraries on Linux when using Proton or Wine. It covers the root cause, how to find save files across multiple Steam Libraries, and how to restore the correct (newer) save.

---

## The Problem

Steam on Linux stores Proton/Wine game saves inside `compatdata` directories — one per Steam Library. If you move a game between Steam Libraries (e.g., from an NVMe to an SSD), Steam moves the game files but does **not** move the `compatdata` directory containing your saves. The new library then has old or empty save data, which Steam Cloud helpfully syncs up to the cloud — destroying the cloud copy of your newer saves in the process.

**Symptoms:**

- You launch a game and your progress is gone (hours/days reverted)
- You recently moved a game between drives/libraries
- Steam Cloud shows a sync event, but even the cloud version is old

**Root cause chain:**

1. Game was originally installed in Library A (e.g., `/home/.../Steam/steamapps/`) with up-to-date saves in `compatdata/<AppID>/`
2. Game was moved to Library B (e.g., `/mnt/steam-ssd/SteamLibrary/steamapps/`)
3. The `compatdata/<AppID>/` in Library A was **not moved** — it stayed behind with the newest saves
4. Library B either has no `compatdata` (Steam creates a fresh one) or has an **old** `compatdata` leftover from a previous installation
5. Steam now sees the old/empty saves on Library B as the current state and **uploads them to Steam Cloud**, overwriting the newer cloud saves
6. Result: both the active library and the cloud now have old saves. Your newest saves only survive in the orphaned `compatdata` on Library A, which Steam ignores entirely

---

## Understanding Steam's Save File Locations on Linux

### The `compatdata` Structure

Each Proton game stores its Windows filesystem (Wine prefix) under:

```
<Steam Library>/steamapps/compatdata/<AppID>/pfx/drive_c/
```

This mirrors a Windows `C:\` drive. Save files can be in various locations depending on the game:

| Windows Path     | Linux Equivalent (inside prefix)               |
| ---------------- | ---------------------------------------------- |
| `%LOCALAPPDATA%` | `pfx/drive_c/users/steamuser/AppData/Local/`   |
| `%APPDATA%`      | `pfx/drive_c/users/steamuser/AppData/Roaming/` |
| `My Documents`   | `pfx/drive_c/users/steamuser/Documents/`       |
| `Saved Games`    | `pfx/drive_c/users/steamuser/Saved Games/`     |

### Multiple Steam Libraries = Multiple `compatdata` Copies

If you have multiple Steam Libraries configured (check `~/.local/share/Steam/steamapps/libraryfolders.vdf`), each one can have its own `compatdata` directory:

```bash
# List all configured Steam Libraries
cat ~/.local/share/Steam/steamapps/libraryfolders.vdf
```

Example output:

```
"0"  { "path" "/home/user/.local/share/Steam" }
"1"  { "path" "/mnt/steam-ssd/SteamLibrary" }
"2"  { "path" "/mnt/steam-nvme/SteamLibrary" }
```

Each of these can contain `steamapps/compatdata/<AppID>/` with potentially different versions of your saves.

### Steam Cloud Logs

Steam logs every Cloud Sync operation:

```bash
cat ~/.local/share/Steam/logs/cloud_log.txt
```

Look for lines containing your AppID. A download event looks like:

```
[2026-03-10 20:27:35] [AppID 990080] Download from Cloud: SaveGames/1331516600/HL-00-14.sav
```

This tells you when Steam synced files. Look for both upload and download events — if old saves were uploaded after a library move, that's when the cloud copy was corrupted.

---

## Step-by-Step Recovery

### Step 1 — Identify the Game's AppID

Find the AppID by searching for the game's manifest file:

```bash
find /mnt/ ~/.local/share/Steam/steamapps/ -maxdepth 3 -name "appmanifest_*.acf" \
  -exec grep -l "Game Name" {} \; 2>/dev/null
```

Or search by name:

```bash
grep -rl "Hogwarts Legacy" ~/.local/share/Steam/steamapps/appmanifest_*.acf \
  /mnt/*/SteamLibrary/steamapps/appmanifest_*.acf 2>/dev/null
```

The filename `appmanifest_<AppID>.acf` contains the AppID. Verify with:

```bash
cat /path/to/appmanifest_990080.acf | grep -E "appid|name"
```

### Step 2 — Find ALL `compatdata` Copies

Search across all Steam Libraries for the game's `compatdata`:

```bash
APPID=990080  # Replace with your AppID

# Search all mounted filesystems
find / -path "*/compatdata/$APPID" -type d 2>/dev/null
```

Or check known Steam Library paths:

```bash
APPID=990080

for lib in \
  "$HOME/.local/share/Steam/steamapps" \
  "/mnt/steam-ssd/SteamLibrary/steamapps" \
  "/mnt/steam-nvme/SteamLibrary/steamapps"; do
  if test -d "$lib/compatdata/$APPID"; then
    echo "Found: $lib/compatdata/$APPID"
  fi
done
```

### Step 3 — Find Where Saves Are Stored

Each game stores saves in different locations within the prefix. Search recursively:

```bash
APPID=990080
COMPAT="/path/to/steamapps/compatdata/$APPID/pfx/drive_c/users/steamuser"

# List all files with timestamps, sorted by modification time
find "$COMPAT" -type f -name "*.sav" -o -name "*.dat" -o -name "savegame*" \
  | xargs ls -lt 2>/dev/null | head -30
```

Common save file patterns by game:

| Game                         | Save Location (inside prefix)                              | File Pattern   |
| ---------------------------- | ---------------------------------------------------------- | -------------- |
| Hogwarts Legacy              | `AppData/Local/Hogwarts Legacy/Saved/SaveGames/<SteamID>/` | `HL-00-*.sav`  |
| Tomb Raider IV-VI Remastered | `AppData/Roaming/TRX2/<SteamID>/`                          | `savegame.dat` |
| Tomb Raider I-III Remastered | `AppData/Roaming/TRX/<SteamID>/`                           | `savegame.dat` |
| Generic Unreal Engine        | `AppData/Local/<GameName>/Saved/SaveGames/`                | `*.sav`        |

> **Tip:** If you can't find the save files, check [PCGamingWiki](https://www.pcgamingwiki.com/) for the game's save location under the "Save game data location" section and translate the Windows path.

### Step 4 — Compare Saves Across Libraries

Once you've found `compatdata` copies in multiple locations, compare them:

```bash
# Set paths (adjust for your setup)
A="$HOME/.local/share/Steam/steamapps/compatdata/$APPID/pfx/drive_c/users/steamuser/AppData/Local/Hogwarts Legacy/Saved/SaveGames/1331516600"
B="/mnt/steam-ssd/SteamLibrary/steamapps/compatdata/$APPID/pfx/drive_c/users/steamuser/AppData/Local/Hogwarts Legacy/Saved/SaveGames/1331516600"

# Compare timestamps and sizes
echo "=== Location A ===" && ls -la "$A"
echo ""
echo "=== Location B ===" && ls -la "$B"
```

The location with **newer timestamps** and typically **larger file sizes** (more game progress = bigger save) is the one you want.

For a definitive comparison:

```bash
# Check exact byte sizes and modification times
stat --format='%n  %s bytes  %y' "$A"/savegame.dat "$B"/savegame.dat

# Verify files are actually different (not just different timestamps)
sha256sum "$A"/savegame.dat "$B"/savegame.dat
```

### Step 5 — Kill Steam

**Critical:** Steam must not be running during the restore, or it may overwrite your changes.

```bash
# Check if Steam is running
pgrep -a steam

# Kill Steam and all related processes
pkill -9 steam
pkill -9 steamwebhelper

# Verify it's stopped
pgrep -a steam  # Should return nothing
```

### Step 6 — Backup the Active (Old) Save

Always back up before overwriting:

```bash
BACKUP="$HOME/game_save_backup_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$BACKUP"

# Copy the old active save to backup
rsync -a "$B/" "$BACKUP/"
echo "Backup created at: $BACKUP"
ls -la "$BACKUP"
```

### Step 7 — Restore the Newer Save

Use `rsync` to copy the newer save to the active location:

```bash
# For a single-file save (e.g., Tomb Raider):
rsync -a "$A/savegame.dat" "$B/savegame.dat"

# For a multi-file save directory (e.g., Hogwarts Legacy):
rsync -a --delete --info=stats1 "$A/" "$B/"
```

> **Note:** The `--delete` flag removes files in the destination that don't exist in the source. Only use this for directory syncs where you want an exact mirror.

### Step 8 — Verify the Restore

```bash
# Compare sizes and timestamps
stat --format='%s bytes  %y' "$A/savegame.dat" "$B/savegame.dat"

# Verify file integrity
sha256sum "$A/savegame.dat" "$B/savegame.dat"
# Both hashes should be identical
```

### Step 9 — Handle Steam Cloud Conflict

When you start Steam after the restore, it will detect that local files differ from the cloud version. **This is the most critical step:**

1. Steam will show a **Cloud Sync Conflict** dialog
2. Select **"Keep local files"** (or "Upload to Steam Cloud")
3. **Do NOT select** "Download from Cloud" — this would overwrite your restored save again

> **Warning:** If Steam auto-syncs without showing a dialog, you can disable Cloud Sync per game:
> Right-click game → Properties → General → Uncheck "Keep game saves in the Steam Cloud"

---

## Preventing Future Data Loss

### 1. Automated Save Backups

Create a cron job or systemd timer that periodically backs up save files:

```bash
#!/bin/bash
# save-backup.sh — Run via cron: */30 * * * * /path/to/save-backup.sh

BACKUP_DIR="$HOME/steam-save-backups/$(date +%Y-%m-%d)"
mkdir -p "$BACKUP_DIR"

# Add your game save paths here
GAMES=(
  "$HOME/.local/share/Steam/steamapps/compatdata/990080"
  "/mnt/steam-ssd/SteamLibrary/steamapps/compatdata/990080"
)

for game in "${GAMES[@]}"; do
  if [ -d "$game" ]; then
    name=$(basename $(dirname $(dirname "$game")))_$(basename "$game")
    rsync -a "$game/pfx/drive_c/users/steamuser/" "$BACKUP_DIR/$name/" 2>/dev/null
  fi
done

# Keep only last 7 days of backups
find "$HOME/steam-save-backups/" -maxdepth 1 -type d -mtime +7 -exec rm -rf {} \;
```

### 2. Snapper for Btrfs Home Subvolumes

If your `/home` is on a separate btrfs subvolume (common on Arch-based distros), snapper's root config does **not** cover it. Create a dedicated config:

```bash
# Check your home subvolume
findmnt /home

# Create a snapper config for home
sudo snapper -c home create-config /home

# Take manual snapshots before risky operations
sudo snapper -c home create --description "Before Steam sync"
```

### 3. Disable Steam Cloud for Problematic Games

If a game has repeated sync issues:

1. Right-click the game in Steam → **Properties**
2. Go to **General**
3. Uncheck **"Keep game saves in the Steam Cloud for [game name]"**

This prevents Steam from downloading potentially outdated saves.

---

## Diagnosing Cloud Sync Issues

### Reading the Cloud Log

The cloud log at `~/.local/share/Steam/logs/cloud_log.txt` contains detailed sync history:

```bash
# Show recent sync events for a specific AppID
grep "990080" ~/.local/share/Steam/logs/cloud_log.txt | tail -30
```

Key things to look for:

- **"Uploading"** entries — Steam pushed local files to the cloud. After a library move, this is often where the damage happens: old saves from the new library get uploaded and overwrite the newer cloud version
- **"Downloading"** entries — Steam pulled files from the cloud. If the cloud was already corrupted by an upload of old saves, this just propagates the old data
- **Change numbers** — Sequential; a sudden upload of old data followed by a new change number indicates the cloud was overwritten
- **Timestamps** — Compare the sync timestamp with your last play session and the library move date

### Checking the Remote Cache

```bash
# This file tracks what Steam thinks is in the cloud
cat ~/.local/share/Steam/userdata/<UserID>/<AppID>/remotecache.vdf
```

### Finding Your Steam User ID

```bash
# Look for numeric directories
ls ~/.local/share/Steam/userdata/
# Usually a 10-digit number like 1331516600

# Or check from Steam's loginusers.vdf
grep -A2 "users" ~/.local/share/Steam/config/loginusers.vdf
```

---

## Real-World Example

**Scenario:** Hogwarts Legacy — 20 hours of progress lost after moving the game between Steam Libraries.

**Setup:**

- OS: CachyOS (Arch-based), btrfs root + btrfs `/home` (separate `@home` subvolume), ext4 on `/mnt/steam-ssd`
- Game installed on `/mnt/steam-ssd/SteamLibrary/`
- Originally installed on the home Steam Library, then moved to steam-ssd

**What happened:**

1. Game was moved from home library to steam-ssd library
2. `compatdata/990080` on home was left behind with the newest saves (from March 8)
3. The steam-ssd library now had old `compatdata` with saves from February
4. Steam saw these old saves as the current state and **uploaded them to Steam Cloud**, overwriting the newer cloud version
5. From this point on, both the active library and the cloud only had the old February saves
6. Game launched with February save — 20 hours of progress gone

**Recovery:**

1. Found the newer saves in the orphaned `~/.local/share/Steam/steamapps/compatdata/990080/` (home library, March 8)
2. Active saves on `/mnt/steam-ssd/SteamLibrary/steamapps/compatdata/990080/` only had February data
3. Backed up the old saves, rsync'd the newer ones to the active path
4. Launched Steam, selected "Keep local files" on cloud conflict to push the restored saves back to the cloud
5. All 20 hours of progress restored

**Same issue affected** Tomb Raider IV-VI Remastered (AppID 2525380) — saves were 2 months old on the active library. The save was in `AppData/Roaming/TRX2/` instead of `AppData/Local/`, making it harder to find manually.

---

## Quick Reference

```bash
# 1. Find AppID
grep -rl "Game Name" ~/.local/share/Steam/steamapps/appmanifest_*.acf

# 2. Find all compatdata copies
find / -path "*/compatdata/<APPID>" -type d 2>/dev/null

# 3. Compare saves
ls -laR /path/A/pfx/drive_c/users/steamuser/AppData/
ls -laR /path/B/pfx/drive_c/users/steamuser/AppData/

# 4. Kill Steam
pkill -9 steam; pkill -9 steamwebhelper

# 5. Backup old save
rsync -a /active/save/path/ ~/backup_$(date +%Y%m%d)/

# 6. Restore newer save
rsync -a --delete /newer/save/path/ /active/save/path/

# 7. Verify
sha256sum /active/save/path/file /newer/save/path/file

# 8. Start Steam → "Keep local files" on conflict dialog
```

---

## References

- [Valve Developer Wiki — Steam Cloud](https://partner.steamgames.com/doc/features/cloud)
- [PCGamingWiki — Save game locations](https://www.pcgamingwiki.com/)
- [ProtonDB — Game compatibility reports](https://www.protondb.com/)
- [Arch Wiki — Steam/Troubleshooting](https://wiki.archlinux.org/title/Steam/Troubleshooting)
- [Arch Wiki — Snapper](https://wiki.archlinux.org/title/Snapper)
