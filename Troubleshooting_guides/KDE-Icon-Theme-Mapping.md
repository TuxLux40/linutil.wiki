# KDE Icon Theme Mapping

How KDE resolves icons, how to find the right name for any app, and where to put icons to target specific UI areas (taskbar, Dolphin sidebar, Discover, System Settings).

---

## How Icon Lookup Works

KDE's icon loader searches all directories declared in the theme's `index.theme` by **filename**. The `Context=` tag is a hint for size preference — it does not filter lookups. If an icon with the right name exists anywhere in the theme at a matching size, it will be used.

**Inheritance chain:** Your theme → `breeze` → `hicolor`
Anything not in your theme falls back to Breeze automatically.

---

## Finding the Icon Name for Any App

The icon name is in the app's `.desktop` file under `Icon=`. The tricky part is finding which `.desktop` file belongs to the app.

### Step 1 — Find the .desktop file

```bash
# If the app is running, click the window after running one of these:
qdbus6 org.kde.KWin /KWin org.kde.KWin.queryWindowInfo   # Wayland
xprop WM_CLASS                                             # X11/XWayland

# Search by display name (works when you don't know the file name):
grep -rl "^Name=App Name" /usr/share/applications/
grep -rl "^Name=Firefox" /usr/share/applications/

# Browse all installed apps:
ls /usr/share/applications/

# Flatpaks have their own locations:
ls ~/.local/share/applications/
ls /var/lib/flatpak/exports/share/applications/
```

The `.desktop` filename is usually obvious (`org.kde.dolphin.desktop`, `firefox.desktop`), but the name search is the safe fallback.

### Step 2 — Get the icon name

```bash
grep ^Icon /usr/share/applications/appname.desktop

# All KDE apps at once:
grep ^Icon /usr/share/applications/org.kde.*.desktop | sort
```

The `Icon=` value (without extension) is the exact filename to put in the icon theme.

**KDE naming conventions:**
- Modern KDE apps: `org.kde.appname` (e.g. `org.kde.dolphin`, `org.kde.ark`, `org.kde.konsole`)
- Legacy/generic names: `system-file-manager`, `utilities-terminal`, `accessories-calculator`
- Worth adding both — some launchers use the generic name

---

## Where to Put Icons by UI Area

| UI Area | Directory | Size | Icon name source |
|---|---|---|---|
| Taskbar / app launcher | `apps/scalable/` | any (scalable) | `Icon=` in `.desktop` file |
| Dolphin sidebar (Places) | `places/48/` (+ `16/`, `22/`, `24/`) | 16–48px | Freedesktop place names (see below) |
| Discover category sidebar | `categories/32/` + `categories/symbolic/` | 32px + symbolic | `applications-*` names |
| System Settings sidebar | `apps/scalable/` (MinSize=16 serves all sizes) | 22px | `preferences-desktop-*`, `preferences-system-*` |
| Systray | `status/22/` | 16–22px | **Upstream limitation** — Plasma 6 forces monochrome tinting regardless |

> **Important:** `apps/scalable/` declares `MinSize=16, MaxSize=512`. Any icon placed there is served at any requested size. This is why `preferences-*` icons placed in `apps/scalable/` appear in System Settings without needing a separate `preferences/` folder.

---

## Dolphin Sidebar — Standard Place Names

```
user-home          → Home
user-desktop       → Desktop
folder-documents   → Documents
folder-download    → Downloads
folder-music       → Music
folder-pictures    → Pictures
folder-videos      → Videos
user-trash         → Trash (empty)
user-trash-full    → Trash (with items)
network-server     → Network
```

---

## Discover Categories — Standard Names

```
applications-all          applications-games
applications-accessories  applications-graphics
applications-development  applications-multimedia
applications-education    applications-internet
applications-network      applications-office
applications-system       applications-science
applications-utilities    applications-other
applications-addons
plasma                    → Plasma Add-ons (KDE-specific, no Windows equivalent)
```

Each should have a non-symbolic (`categories/32/name.svg`) and symbolic (`categories/symbolic/name-symbolic.svg`) variant.

---

## System Settings Sidebar — Key Names

```
preferences-desktop                   → Appearance (top-level)
preferences-desktop-font              → Fonts
preferences-desktop-theme-global      → Global Theme
preferences-desktop-display           → Display & Monitor
preferences-desktop-keyboard          → Keyboard
preferences-desktop-mouse             → Mouse
preferences-system-network            → Network
preferences-system-login              → Login Screen / Accounts
preferences-system-windows            → Window Management
preferences-system-disks              → Removable Storage
preferences-system                    → System Administration
preferences-security                  → Privacy & Security
preferences-desktop-user              → User Accounts
preferences-desktop-locale            → Regional Settings
```

All of these go in `apps/scalable/` — no separate folder needed.

---

## Adding or Replacing an Icon

### Simple replacement (new SVG):
```bash
cp myicon.svg ~/.local/share/icons/ThemeName/apps/scalable/icon-name.svg
kbuildsycoca6 --noincremental
```

### Alias / symlink (reuse an existing icon under a different name):
```bash
cd ~/.local/share/icons/ThemeName/apps/scalable/
ln -s existing-icon.svg new-name.svg
kbuildsycoca6 --noincremental
```

Restart the app (or Plasmashell for taskbar icons) to pick up the change.

### For NeoWin theme specifically:
Make changes in `~/Projects/NeoWin/icons/win11-kde/` and run `./install.sh install` — this copies to `~/.local/share/icons/NeoWin/` and rebuilds the cache automatically.

---

## Verifying an Icon is Found

```bash
# Check if a name resolves in a given theme (requires kiconthemes-dev or similar):
# Simplest check — does the file exist?
find ~/.local/share/icons/ThemeName/ /usr/share/icons/ThemeName/ \
  -name "icon-name.svg" -o -name "icon-name.png" 2>/dev/null

# Check inheritance fallback:
find ~/.local/share/icons/ThemeName/ /usr/share/icons/breeze/ /usr/share/icons/hicolor/ \
  -name "preferences-system.svg" 2>/dev/null
```

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Icon not updating after change | Cache stale | `kbuildsycoca6 --noincremental` |
| Taskbar icon still shows old icon | Running app has cached icon | Restart app or Plasmashell |
| Systray icon is wrong color / monochrome | Plasma 6 forces `-symbolic` + monochrome tint on systray | Known upstream limitation, not fixable via icon theme |
| Icon shows Breeze style instead of custom | Name mismatch — check `.desktop` `Icon=` value exactly | `grep ^Icon /usr/share/applications/appname.desktop` |
| Flatpak app shows wrong icon | Flatpak uses its own icon ID | Check `~/.local/share/applications/` and `/var/lib/flatpak/exports/share/applications/` |
