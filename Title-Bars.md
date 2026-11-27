# Title Bars

Hyprland windows have no title bars by default. glut can add them to every window and take them away again.

| How | |
| :--- | :--- |
| `SUPER + ALT + F` | Toggle title bars |
| Right-click the desktop → **System → Fenster-Titelleisten an/aus** | Same |
| `fensterleisten an` / `fensterleisten aus` | Force on / off |
| `fensterleisten status` | Prints `an` or `aus` |

## What they look like

- macOS-style buttons on the left: **red** closes the window, **green** maximizes it (again to restore).
- The window title in the middle.
- **Double-click** the bar to maximize.
- Colors follow the current [[theme|Themes]]: the bar is a shade lighter than the theme background, the title uses its text color. Switching themes recolors the bars.

Your choice is remembered: after logging in again, title bars are on if they were on before.

## How it works

The bars come from the Hyprland plugin [hyprbars](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprbars) (package `hyprland-plugin-hyprbars`). On means the plugin is loaded, off means it is unloaded; nothing else changes.

Its settings are written to `~/.config/hypr/glut-titlebars.lua`, which `hyprland.lua` loads on every config reload, so a reload never resets them. The file is regenerated on every theme change; edit the template in `bin/fensterleisten` rather than the file itself.

The plugin must match the running Hyprland version exactly. If Hyprland is updated before the plugin package, the bars simply stay off until the plugin catches up.
