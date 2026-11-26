# Terminal

| | |
| :--- | :--- |
| Terminal | [Ghostty](https://ghostty.org), `SUPER + Return` |
| Shell | [Fish](https://fishshell.com) |
| Prompt | [Starship](https://starship.rs), colored by the [[theme|Themes]] |
| Editor | [Neovim](https://neovim.io) with [AstroNvim](https://astronvim.com), colored by the theme |

## A Pokémon that matches the theme

Every new Fish shell greets you with [pokefetch](https://github.com/Yanzz231/PokeFetch): a Pokémon sprite next to a short system summary.

The Pokémon is not random. When a theme is applied, `themectl` reads the real sprite colors of every Pokémon (once, then cached) and keeps the 40 whose main color is closest to the theme's accent. A green theme gets green Pokémon, a black-and-white theme gets grey ones. Each new shell picks one of those 40.

- **Turn the matching off:** right-click the desktop → **System → Pokémon an Theme anpassen**. Then any Pokémon can appear.
- **Pick by color yourself:** `pokefetch-color blau` prints a random blue Pokémon. Colors: rot, orange, gelb, grün, blau, lila, pink, braun, grau, weiß, schwarz. `pokefetch-color --list` shows how many there are per color, `--show blau` lists them all.

## Files

| | |
| :--- | :--- |
| `~/.config/ghostty/` | Ghostty config |
| `~/.config/fish/` | Fish config and functions (the greeting is in `config.fish`) |
| `~/.config/starship.toml` | Prompt |
| `~/.config/nvim/` | Neovim |
| `~/.config/pokefetch/` | pokefetch settings |
