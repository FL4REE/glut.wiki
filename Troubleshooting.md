# Troubleshooting

### pacman: "404" or "could not download" during installs

Your local package database is out of date: the mirror has newer versions and has already removed the old files. Do a full update together with the install:

```sh
sudo pacman -Syu <packages>
```

Never use `pacman -Sy <package>` without `u`; that is a partial upgrade and can break programs. If one mirror keeps failing (for example missing `.sig` files), re-rank them with `sudo cachyos-rate-mirrors`.

### Dictation is slow, or `nvidia-smi` says "Driver/library version mismatch"

A kernel or NVIDIA driver update was installed but the machine has not been rebooted yet. Until then the GPU is unavailable and whisper falls back to the CPU (~30 s instead of ~2 s). Reboot.

### Omarchy plugins in the Plugin Store show only letters instead of pictures

Qt cannot show WebP images without `qt6-imageformats`: `sudo pacman -S --needed qt6-imageformats`.

### After switching bar/dock, the dock is empty

DankMaterialShell reads pinned apps only at startup. `dockmodus` restarts the shell for you; if you changed things by hand, run `dms restart`.

### A shortcut does nothing

1. `hyprctl configerrors` shows mistakes in the Hyprland config.
2. `dms keybinds show hyprland` lists what is really bound.
3. Commands are looked up in `~/.local/bin`; check the tool is linked there (`ls -l ~/.local/bin`).

### The Claude usage widget shows 0 %

Its folder must be named exactly `claudeCodeUsage` in `~/.config/dms/plugins/`. If it is, the login token may have expired: run `claude` once.

### A theme change did not recolor something

Check that the target is switched on in `~/.config/theme-switcher/config.toml` (`[targets]`), and see [[Themes]] for which targets exist. Re-apply with `themectl apply $(themectl current)`.

### confsync refuses to commit

It found something that looks like a secret. The notification names the file and the field, never the value. Either remove the secret from that file or add the file to `config/exclude.txt`, then run `confsync update --push`. Until then nothing is synced. DankMaterialShell's `plugin_settings.json` is excluded for this reason: it stores plugin API keys in plain text.
