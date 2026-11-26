# Wallpapers

## Wallpaper carousel

`SUPER + ALT + W` opens a full-screen carousel of your wallpapers. The folder is set in the plugin settings (DMS settings → Plugins → Wallpaper Carousel).

Right-click the desktop → **Wallpaper** for next, previous, random, or picking a file.

Every [[theme|Themes]] brings its own wallpaper; applying a theme sets it.

## Live wallpapers

Animated backgrounds from Steam's Wallpaper Engine, played with [linux-wallpaperengine](https://github.com/Almamu/linux-wallpaperengine). Requires Wallpaper Engine in your Steam library and its workshop items downloaded.

| Command | |
| :--- | :--- |
| `livewallpaper pick` | Search by title or tag, then pick from a list |
| `livewallpaper random` | A random one |
| `livewallpaper <workshop-id>` | A specific one |
| `livewallpaper` | Start the last one again (also runs at login) |
| `livewallpaper stop` | Back to the normal wallpaper |

All of these are also in the right-click menu under **Wallpaper → Live: …**. While a live wallpaper runs, the shell's own wallpaper is hidden.

## The wallpaper pack

The 136 theme wallpapers are not in the git repository; together they are about 500 MB. They live in the release [`wallpapers-v1`](https://github.com/FL4REE/glut/releases/tag/wallpapers-v1), which `install.sh` downloads and unpacks into `~/.local/share/theme-switcher/themes/`. Skip it with `GLUT_SKIP_WALLPAPERS=1`.

Wallpapers belong to their respective artists.
