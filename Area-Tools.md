# Area Tools

Drag a rectangle anywhere on screen and do something with it. `Esc` cancels the selection. All of them are also in the desktop right-click menu under **Bereich**.

| Keys | Command | What happens |
| :--- | :--- | :--- |
| `SUPER + ALT + O` | `bereich text` | The text inside is recognized and copied to the clipboard |
| `SUPER + ALT + G` | `bereich lens` | Google Lens opens in the browser with results for the area |
| `SUPER + ALT + U` | `bereich uebersetzen` | Text is recognized and translated; result as notification and in the clipboard |
| `SUPER + ALT + R` | `bereich aufnahme` | Records the area as video; press again to stop |
| `SUPER + ALT + SHIFT + R` | `bereich aufnahme --ton` | Same, including system sound |

## Details

- **Text recognition** uses Tesseract with German and English. The area is upscaled before recognition, which helps a lot with small screen fonts. Works on dark backgrounds too.
- **Google Lens:** the image is sent directly to Google Lens and nowhere else. (Some other setups upload it to a public file host first; glut does not.)
- **Translation** goes into German. If the text already is German, it goes into English instead. Needs an internet connection (translate-shell, Google Translate).
- **Recording** runs on the GPU with `gpu-screen-recorder` at 60 fps, H.264. Videos land in `~/Videos/Aufnahmen/`; when you stop, the file path is copied.

## Settings

| Variable | Default | |
| :--- | :--- | :--- |
| `BEREICH_OCR_LANG` | `deu+eng` | Tesseract languages (install more with `tesseract-data-<lang>`) |
| `BEREICH_ZIEL` | `de` | Target language for translation |
| `BEREICH_VIDEOS` | `~/Videos/Aufnahmen` | Where recordings go |

Script: [`bin/bereich`](https://github.com/FL4REE/glut/blob/master/bin/bereich).
