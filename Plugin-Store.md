# Plugin Store

One window for two plugin catalogs. Open it with `SUPER + ALT + P`, from the app menu ("Plugin Store"), the right-click menu (**Tools**), or `plugin-store`.

## Tabs

| Tab | |
| :--- | :--- |
| **Alle** | Everything |
| **DMS** | The 400+ plugins from the [official DankMaterialShell registry](https://github.com/duxlabs-dev/dux-plugin-registry). They run right away. |
| **Omarchy** | The 7,000+ plugins from [plugins.omarchy.org](https://plugins.omarchy.org/). Built for Omarchy's own shell, so they need porting first (see below). |
| **Installiert** | What you have, including your own local plugins |

Search covers name, author, description, tags and type. Filter by category, sort by recommended, name or stars. `Enter` in the search opens the first result, `Ctrl+R` reloads both catalogs, `Esc` closes. Catalogs are cached for 12 hours in `~/.cache/glut/plugin-store/`.

Open straight to a tab or search: `plugin-store omarchy spotify`.

## DMS plugins

- **Installieren** installs the plugin and switches it on.
- **Ausschalten / Einschalten** for anything installed, **Entfernen** for registry plugins.
- Bar widgets still need a place in the bar: DMS settings → Bar → widgets.

Every install and removal updates `~/.config/dms/plugins.lock.json` (exact versions). The nightly [[Sync]] puts it into the repo, and `install.sh` restores exactly those plugins on a new machine.

## Porting Omarchy plugins

Omarchy plugins are QML like DMS plugins, but they use Omarchy's own building blocks (`qs.Commons`, `qs.Ui`, the `omarchy` command). Copying one into DMS does nothing.

**Für DMS portieren** does this:

1. Clones the plugin into `~/Projekte/dms-ports/<id>/omarchy-original/`.
2. Writes a `PORTING.md` next to it: the goal, DMS plugins to learn from, the steps, and a license check.
3. Opens a terminal with [Claude Code](https://claude.com/claude-code) in that folder, which rebuilds the plugin as a DMS plugin and asks before switching anything on.

Ports with a license that allows redistribution can go into glut (`projects/`); without one they stay local. Example: *Blow off some steam*, see [[Shell Plugins|Shell-Plugins]].

Omarchy previews are WebP images and need `qt6-imageformats` (installed by glut).

Files: [`bin/plugin-store`](https://github.com/FL4REE/glut/blob/master/bin/plugin-store), [`apps/plugin-store/shell.qml`](https://github.com/FL4REE/glut/blob/master/apps/plugin-store/shell.qml).
