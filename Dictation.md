# Dictation

Speak instead of type, in any window. Fully offline: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) transcribes locally, nothing leaves the machine.

## Use

1. Click into the text field you want to fill.
2. `SUPER + ALT + D`: recording starts, a notification says so.
3. Speak.
4. `SUPER + ALT + D` again: the text is transcribed and **typed into the focused window**. It is also in the clipboard, in case an app does not accept typed input.

`SUPER + ALT + SHIFT + D` discards a running recording. Also in the right-click menu under **Tools**.

## Speed

With an NVIDIA GPU (`ggml-cuda`), a recording takes about one to two seconds to transcribe. On the CPU the same takes roughly 30 seconds, because the model is large.

## Settings

Environment variables, for example set in the Hyprland bind (`exec_cmd("env DIKTAT_LANG=en diktat")`):

| Variable | Default | |
| :--- | :--- | :--- |
| `DIKTAT_LANG` | `de` | Spoken language, or `auto` to detect it |
| `DIKTAT_TYPE` | `1` | `0` = clipboard only, do not type |
| `DIKTAT_MODEL` | `~/.local/share/whisper/ggml-large-v3-turbo-q5_0.bin` | Any whisper.cpp model |

Recordings under half a second are ignored. Whisper's typical phantom texts on silence ("[Musik]", subtitle credits) are filtered out.

Pieces: `pw-record` (PipeWire), `whisper-cli`, `wl-copy`, `wtype`. Script: [`bin/diktat`](https://github.com/FL4REE/glut/blob/master/bin/diktat).
