# Shell Plugins

DankMaterialShell plugins that come with glut. Switch them on or off in the [[Plugin Store|Plugin-Store]] (tab **Installiert**) or in DMS settings → Plugins.

## Made for glut

Source in [`projects/`](https://github.com/FL4REE/glut/tree/master/projects).

### Desktop context menu

Right-click any empty spot on the desktop.

| Entry | |
| :--- | :--- |
| Apps, Terminal, Dateimanager, Browser | Launch the basics |
| **Tools** | Color picker, clipboard, notes, process list, btop, night light, do-not-disturb (toggle / 1 hour / until tomorrow), caffeine, power profile, audio output, dock show/hide, app bar ↔ dock, dictation, song recognition, Plugin Store |
| **Screenshot** | Area, full screen, active window, all screens |
| **Bereich** | The [[Area Tools|Area-Tools]]: OCR, Google Lens, translate, record |
| **Wallpaper** | Next, previous, random, pick a file, carousel, [[live wallpapers|Wallpapers]] |
| **Theme** | Pick, next, gallery, search online, save current, light/dark |
| **System** | Updates, keybindings, window overview, window rules, rename workspace, [[title bars|Title-Bars]] on/off, float all windows, match Pokémon to theme, auto-hide the bars |
| Einstellungen, Sperren, Power | Settings, lock, power menu |

### RunCat

A cat running in the bar; the busier the CPU, the faster it runs. A port of [runcat-text](https://github.com/bzglve/runcat-text) (BSD-2-Clause, its sprite font is included with its license).

### Fußball Ticker

Live scores in the bar and a notification on every goal, for Hansa Rostock, Borussia Dortmund, the Bundesliga and the German national team. Shows up only while one of them is playing.

Setup: get a free key at [api-football.com](https://dashboard.api-football.com/register), enter it in the plugin settings, optionally change the teams (English names as used by API-Football, e.g. "Germany").

### Media Flyouts

Pop-ups in the style of FluentFlyout for music (cover, title, progress, shuffle/previous/play/next/repeat) and for Caps/Num/Scroll Lock. They appear even over fullscreen apps and can be dragged anywhere. Players can be excluded in the settings. Switch off DMS' own media and caps-lock OSD (settings → OSD) to avoid seeing both.

### Blow off some steam

A weapon case in the bar: smash a frozen snapshot of your desktop with cartoon weapons, harmlessly. A DMS port of [blow-off-some-steam](https://github.com/erikrjohansson/blow-off-some-steam) by erikrjohansson (MIT), made with the [[Plugin Store|Plugin-Store]] porting flow.

## From theme-switcher

- **Theme Gallery**: a bar widget with a pop-out of all [[themes|Themes]]; click one to apply.
- **Theme Switcher**: theme search in the launcher (`~`).

## Third-party

Installed from their own repositories at pinned versions (`config/dms/plugins.lock.json`):

- **[Wallpaper Carousel](https://github.com/motor-dev/wallpaperCarousel)**: full-screen wallpaper picker, `SUPER + ALT + W`.
- **[Claude Code Usage](https://github.com/titeya/dms-claudecode)**: Claude subscription usage in the bar.
