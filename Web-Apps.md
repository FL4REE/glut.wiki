# Web Apps

`app` opens websites as their own windows (no tabs, no address bar) and programs by short name.

```sh
app yt        # YouTube as an app window
app dc        # Discord
app           # fuzzy picker with all short names
app example.com   # any site as an app window
app --list    # all short names
```

Tab completion works in Fish.

## Short names

| Name | Opens |
| :--- | :--- |
| `yt`, `sc`, `tw`, `sp` | YouTube, SoundCloud, Twitch, Spotify |
| `claude`, `gpt`, `gm` | Claude, ChatGPT, Gemini |
| `wa`, `tg`, `dc`, `mail` | WhatsApp, Telegram, Discord, Gmail |
| `gh`, `cal`, `maps`, `tr` | GitHub, Google Calendar, Google Maps, DeepL |
| `ob`, `steam` | Obsidian, Steam |

## Adding your own

Edit `~/.config/app/apps.conf`, one line per entry. Changes apply immediately.

```
nf      https://www.netflix.com     # a website, opened as an app window
ob      desktop:obsidian            # a program, by its .desktop file name
top     ghostty -e btop             # any command
```

Websites open in your normal Helium/Chromium profile, so you are logged in as usual. Each site gets its own window class (e.g. `chrome-github.com__-Default`), which you can use for Hyprland window rules. Set `APP_BROWSER` to use another Chromium-based browser.

Script: [`bin/app`](https://github.com/FL4REE/glut/blob/master/bin/app).
