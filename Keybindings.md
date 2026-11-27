# Keybindings

`SUPER` is the Windows/Command key.

**See them all on screen:** `SUPER + ß` (the `?` key on a German keyboard), `SUPER + F1`, or `SUPER + SHIFT + /`. The overlay lists every bind by category and runs one when you click it. **Type `glut` into its search** to see only the shortcuts glut adds; all of them have descriptions starting with "glut ·".

## Added by glut

| Keys | Action | More |
| :--- | :--- | :--- |
| `SUPER + Return` | Terminal (Ghostty) | [[Terminal]] |
| `SUPER + C` | Close window | |
| `SUPER + ß` / `SUPER + F1` | Keybinding overview | |
| `SUPER + ALT + T` | Pick a theme | [[Themes]] |
| `SUPER + ALT + N` | Next theme | [[Themes]] |
| `SUPER + ALT + W` | Wallpaper carousel | [[Wallpapers]] |
| `SUPER + ALT + B` | Left app bar ↔ dock at the bottom | [[Bar and Dock|Bar-and-Dock]] |
| `SUPER + ALT + F` | Title bars on all windows on/off | [[Title Bars|Title-Bars]] |
| `SUPER + ALT + D` | Dictation: start / stop | [[Dictation]] |
| `SUPER + ALT + SHIFT + D` | Dictation: discard | [[Dictation]] |
| `SUPER + ALT + O` | Area: copy text (OCR) | [[Area Tools|Area-Tools]] |
| `SUPER + ALT + G` | Area: search with Google Lens | [[Area Tools|Area-Tools]] |
| `SUPER + ALT + U` | Area: translate | [[Area Tools|Area-Tools]] |
| `SUPER + ALT + R` | Area: record video (again to stop) | [[Area Tools|Area-Tools]] |
| `SUPER + ALT + SHIFT + R` | Area: record video with sound | [[Area Tools|Area-Tools]] |
| `SUPER + ALT + S` | Which song is playing? | [[Song Recognition|Song-Recognition]] |
| `SUPER + ALT + P` | Plugin Store | [[Plugin Store|Plugin-Store]] |

`SUPER + SHIFT + V` is also bound (download a video link from the clipboard with voe-dl), but voe-dl is a personal tool and not installed by glut.

## The most useful DankMaterialShell defaults

| Keys | Action |
| :--- | :--- |
| `SUPER + Space` | Launcher (type `~` to search themes) |
| `SUPER + V` | Clipboard history |
| `SUPER + Tab` or `SUPER + O` | Overview of all workspaces |
| `SUPER + N` | Notifications |
| `SUPER + SHIFT + N` | Notepad |
| `SUPER + M` | Process list |
| `SUPER + Y` | Dashboard (clock, calendar, weather, media) |
| `SUPER + comma` | Settings |
| `SUPER + X` | Power menu |
| `SUPER + ALT + L` | Lock |
| `SUPER + F` / `SUPER + SHIFT + F` | Maximize / fullscreen |
| `SUPER + SHIFT + T` | Toggle floating |
| `SUPER + W` | Toggle window group |
| `SUPER + H J K L` or arrows | Move focus; with `SHIFT` move the window |
| `SUPER + 1…9` | Go to workspace; with `SHIFT` send the window there |
| `SUPER + CTRL + arrows` | Focus another monitor |
| `SUPER + SHIFT + E` | Quit Hyprland |

## Changing them

Your own binds live in `~/.config/hypr/dms/binds-user.lua` (Hyprland's Lua config):

```lua
hl.bind("SUPER + ALT + X", hl.dsp.exec_cmd("mycommand"), { description = "glut · What it does" })
```

Then `hyprctl reload`. Commands in `~/.local/bin` can be called without a path. Keep the `glut ·` prefix if you want the bind to show up in the `glut` search of the overview.
