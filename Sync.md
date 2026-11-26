# Sync

glut is not a set of dotfiles that drift away from the real machine. The repository **mirrors the live desktop** and updates itself every night.

```
 live desktop ──(nightly timer)──▶ confsync ──▶ config/, themes/, projects/
                                   pkgsync  ──▶ packages/*.txt
                                      │
                         secret check, commit, pull --rebase, push
                                      ▼
                                github.com/FL4REE/glut
                                      │
                      git clone && ./install.sh  (any new machine)
```

## confsync: configs

Copies the live configuration into the repo. What is mirrored is listed in [`config/manifest.txt`](https://github.com/FL4REE/glut/blob/master/config/manifest.txt) (one line per path: where it is on the machine, where it goes in the repo). What is skipped is in [`config/exclude.txt`](https://github.com/FL4REE/glut/blob/master/config/exclude.txt): backups, per-machine state like monitor layouts, generated files, wallpapers.

Before every commit, confsync checks the changes for anything that looks like an API key, token or private key. If it finds one, it commits nothing and sends a notification.

```sh
confsync            # show what would change
confsync update     # copy into the repo
```

## pkgsync: packages

Keeps `packages/pacman.txt`, `aur.txt` and `flatpak.txt` in line with what is really installed.

- Newly installed packages are appended under a "Neu erfasst (pkgsync)" heading, to be sorted in by hand later.
- Packages that moved between the official repos and the AUR change files.
- Packages listed but not installed are **reported, never removed**.
- [`packages/ignore.txt`](https://github.com/FL4REE/glut/blob/master/packages/ignore.txt) keeps out what must not be copied to other machines: drivers, kernels, microcode, CachyOS base packages.

## The timer

`pkgsync.timer` runs both once a day (`systemctl --user list-timers pkgsync.timer`). It commits, fetches what the other machines pushed, and pushes. A notification tells you what happened. It is enabled only on the owner's machines (see [[Installation]]).

## On the machine vs. on new machines

On the machine where glut is developed, the configs are normal folders and confsync copies them in. On every machine set up with `install.sh`, `~/.config/...` are symlinks into the clone, so edits there land in the repo directly.

## Plugins

Third-party shell plugins are pinned in `config/dms/plugins.lock.json` and restored with `dms plugins restore`. The [[Plugin Store|Plugin-Store]] updates the file on every install and removal.
