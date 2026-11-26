# Bar and Dock

glut has a bar across the top (workspaces, media, clock, weather, tray, widgets) and an **app bar on the left** with your pinned apps. The left one can be swapped for a **macOS-style dock** at the bottom.

## Switching

| How | |
| :--- | :--- |
| `SUPER + ALT + B` | Toggle between left app bar and bottom dock |
| Right-click the desktop → **Tools → App-Leiste ↔ Dock unten** | Same |
| `dockmodus dock` / `dockmodus leiste` | Force one mode |
| `dockmodus status` | Prints the current mode |

The dock sits centered at the bottom and magnifies icons to 120 % on hover.

**Pinned apps move along.** Whichever side is active hands its pins to the other, so pinning an app in the dock and switching back shows it in the bar too.

When you switch, the shell restarts for about a second. The bar and dock switch live, but DankMaterialShell reads the pinned apps only at startup.

## Tweaking

- **Pinning:** right-click an app in the bar or dock.
- **Magnification:** in `~/.config/dms/settings.json`, entry `dockConfigs` → `magnification` (on/off) and `magnificationScale` (percent).
- **Everything else** (size, auto-hide, spacing, widgets): DMS settings (`SUPER + comma`) → Dock, or Bar.

`dockmodus` works on the bar with the id `leftDock` and the dock with the id `dock`. If you rename or delete either in the DMS settings, it stops with an error message.
