# Song Recognition

"Which song is this?" for anything your speakers play: a YouTube video, a game, a Discord call.

- `SUPER + ALT + S`, or right-click the desktop → **Tools → Welcher Song läuft?**
- It listens to the **audio output**, not the microphone, so it works with headphones and in noisy rooms.
- As soon as there is a match (usually after a few seconds), a notification shows title and artist. `Artist – Title` is copied to the clipboard.
- No match within 25 seconds: "Nichts erkannt". Press the key again to stop early.

`welcher-song --mikro` listens to the microphone instead, for music playing in the room.

Recognition is done by [songrec](https://github.com/marin-m/SongRec), which uses Shazam's service: a short audio fingerprint is sent to Shazam, not the recording itself.

Script: [`bin/welcher-song`](https://github.com/FL4REE/glut/blob/master/bin/welcher-song).
