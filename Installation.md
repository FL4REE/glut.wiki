# Installation

## Requirements

- A fresh [CachyOS](https://cachyos.org) install, or Arch Linux with the CachyOS repositories
- Your normal user account (not root), with `sudo`
- About 2 GB of downloads with everything enabled

## Install

```sh
sudo pacman -S --needed git github-cli
git clone https://github.com/FL4REE/glut ~/glut
~/glut/install.sh
```

Reboot, pick Hyprland on the login screen, done. Running `install.sh` again is safe: anything it would replace is first moved to `~/.glut-backup-<date>/`.

## Options

Set these as environment variables in front of `install.sh`, for example `GLUT_SKIP_SDDM=1 ~/glut/install.sh`.

| Variable | Effect |
| :--- | :--- |
| `GLUT_SKIP_WALLPAPERS=1` | Skip the wallpaper pack (~500 MB). Themes still work, without images. |
| `GLUT_SKIP_WHISPER=1` | Skip the speech-to-text model (~550 MB). [[Dictation]] will not work until it is there. |
| `GLUT_SKIP_SDDM=1` | Keep your current login screen. |
| `GLUT_PRIVATE_REPO=owner/repo` | Your own private overlay, see below. |

## What the installer does

1. **Packages.** A full `pacman -Syu` first, then `paru` built from source (the prebuilt `paru-bin` breaks on CachyOS' libalpm). Installs everything in `packages/pacman.txt`, `aur.txt` and `flatpak.txt`.
2. **Drivers.** `chwd -a` picks GPU drivers and microcode for *your* hardware. Nothing hardware-specific is copied from the original machine.
3. **Configs.** Symlinks `config/*` into `~/.config`, so a later `git pull` updates the desktop in place. Absolute paths are rewritten for your username.
4. **Tools.** Links everything in `bin/` into `~/.local/bin` and adds the Plugin Store to the app menu.
5. **Shell plugins.** Links the plugins in `projects/` and restores third-party plugins from `config/dms/plugins.lock.json`, at their pinned commits.
6. **Themes.** Installs `themectl`, pokefetch, the 136 palettes and the wallpaper pack, then applies the current theme.
7. **Login screen.** SDDM with the animated [Gargantua](https://github.com/FL4REE/sddm-gargantua) theme.
8. **Services.** DankMaterialShell, the calendar daemon and the Hyprland session target.
9. **Speech-to-text model** for [[Dictation]].
10. **Private overlay**, if your `gh` login can see it.

## Private overlay

Some things only make sense for one person: editor and AI-tool settings, a notes vault, sync pairings. glut keeps those out of the public repo. At the end, `install.sh` clones the repository named in `GLUT_PRIVATE_REPO` and runs its `install.sh`, but only if the logged-in `gh` user can see it. Otherwise this step is skipped without a word.

To use it yourself: create a private repo with an executable `install.sh`, log in with `gh auth login`, and run `GLUT_PRIVATE_REPO=you/your-private ~/glut/install.sh`.

The nightly [[Sync]] timer is only enabled on machines that have access to the private overlay, so a fork does not try to push into someone else's repo.

## After installing

- Log into Claude Code, Syncthing and so on yourself; the installer never handles credentials.
- [[Dictation]] runs on the CPU without an NVIDIA GPU: it works, but takes a lot longer.
- The installer has not yet been run end to end on a completely fresh machine. If a step fails, it prints a warning and carries on; please open an issue.
