# Themes

A glut theme is a palette plus a wallpaper. Applying one recolors the whole desktop at once: the shell (launcher, panels, menus), window borders, Starship prompt, Neovim, the icon theme, and the [[Terminal]] Pokémon. The engine is [`themectl`](https://github.com/FL4REE/theme-switcher); colors reach the shell through DankMaterialShell and matugen.

**Except the bars.** The top bar, the left app bar and the dock keep a fixed neutral grey (`#202125`, the grey of the Windows 11 taskbar) with slightly lighter widget islands (`#2d2e32`), no matter which theme is active. Only the active workspace marker uses the theme's accent. Set in `~/.config/dms/settings.json`: `surfaceColor = "custom"` and `surfaceCustomColor` per bar and dock, `widgetBackgroundColor = "custom"` and `widgetBackgroundCustomColor` for the islands. Set `surfaceColor` back to `"default"` to let the theme color them again.

glut ships 136 themes. Their palettes are in the repo (`themes/`), their wallpapers come from the [release pack](https://github.com/FL4REE/glut/releases/tag/wallpapers-v1).

## Switching themes

| How | |
| :--- | :--- |
| `SUPER + ALT + T` | Search themes in the launcher |
| `SUPER + Space`, then type `~` | Same, from the normal launcher |
| `SUPER + ALT + N` | Next theme |
| Theme gallery | See below |
| Desktop right-click → **Theme** | Pick, next, gallery, light/dark |
| `themectl apply <name>` | From a terminal |
| `themectl random` | A random theme, never the current one |
| `themectl current` / `themectl list` | Show the active / all themes |

## Theme gallery

Open the gallery window from the right-click menu (**Theme → Theme Galerie…**) or with `themectl gallery`. The theme widget in the top bar is a smaller version of it: click it for a pop-out with all themes, click one to apply.

- **My themes**: every theme as a preview card with its colors. Click to apply. `Ctrl+F` filters, `Ctrl+R` applies a random one.
- **Online**: browse and import themes from several sources: Omarchy community themes (searches GitHub), the official Omarchy themes, 400+ terminal color schemes, Base16 and Base24.

## Saving your own

**The desktop as it looks right now** (colors, wallpaper, icon theme):

- Right-click the desktop → **Theme → Aktuelles speichern…**, enter a name, or
- `themectl save mytheme`

Options: `--wallpaper <image>` uses a different picture, `--icons <theme>` a different icon theme, `-f` overwrites an existing theme of that name.

**From a wallpaper**, letting [aether](https://github.com/bjarneo/aether) pick 16 colors from the image:

```sh
themectl create mytheme --colors "$(aether --extract-palette ~/Pictures/x.jpg)" --wallpaper ~/Pictures/x.jpg --apply
```

aether refuses very large images (beyond about 4K). Make a smaller copy for the extraction, e.g. `magick x.jpg -resize 3840x small.jpg`.

**From your own colors:**

```sh
themectl create nightblue --bg "#0f1018" --fg "#e4e4ef" --accent "#89ddff" --wallpaper ~/Pictures/x.png --apply
```

Themes are stored in `~/.local/share/theme-switcher/themes/<name>/`. Edit one with `themectl edit <name>`, delete it with `themectl delete <name>`, share it with `themectl export` / `themectl import`.

## What gets themed

Configured in `~/.config/theme-switcher/config.toml` under `[targets]`:

| Target | |
| :--- | :--- |
| `dms` | Shell colors; through matugen also the Hyprland window borders |
| `wallpaper` | Sets the theme's wallpaper |
| `starship` | Prompt palette |
| `nvim` | Neovim color scheme |
| `icons` | Icon theme (GTK, DMS, Qt) |
| `pokefetch` | The Pokémon in new terminals, see [[Terminal]] |
| `hyprland`, `ghostty` | Off in glut; DMS and matugen already cover them |

Commands to run after every theme change go under `[hooks] post_apply`.
