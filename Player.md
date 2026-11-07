# Player

*Türkçe: [[Oynatıcı|Oynatici]]*

The player is built on media_kit (libmpv). It has one interface for the TV remote and another for touch on phones and tablets. The interface is in Turkish; button names are given in Turkish with a translation.

## TV

### Live TV

The bottom bar shows the channel number and name, resolution, stream, the current program and its progress, and on the right **Sonra** (up next). Buttons: previous channel, play/pause, next channel, **Kanallar** (channels), **Ses ve altyazı** (audio and subtitles), **Son** (last watched channel), **Akış** (another stream of the channel) and **⋯** options.

![tv-oynatici-canli](images/tv-oynatici-canli.webp)

### Channel list

**Kanallar** or the left key opens the channel list. Categories are at the top; each channel shows the current program, its progress and the next program.

![tv-kanal-listesi](images/tv-kanal-listesi.webp)

### Movies

Next to the progress bar you see the remaining time and **Bitiş** (end time); the end time follows the playback speed. Buttons: back 10 seconds, play/pause, forward 10 seconds, **Ses ve altyazı**, **Hız** (speed), **Baştan başla** (start over).

![tv-oynatici-film](images/tv-oynatici-film.webp)

When paused, the poster, title and speed are shown.

![tv-duraklat](images/tv-duraklat.webp)

### Series: episode strip

In a series, the **Bölümler** (episodes) button or the up key opens the episode strip. All seasons are tabs at the top; left/right selects an episode, OK plays it, down closes the strip. **Sonraki** (next) opens the next episode right away.

![tv-bolum-seridi](images/tv-bolum-seridi.webp)

### Next episode

15 seconds before the end, a card appears in the bottom right. With 3 seconds left, the next episode starts by itself. **Şimdi oynat** (play now) skips ahead, **İptal** (cancel) hides the card for this episode.

![tv-sonraki](images/tv-sonraki.webp)

### Audio and subtitles

Audio language, subtitles and subtitle size in one panel.

![tv-ses-altyazi](images/tv-ses-altyazi.webp)

### Options

**⋯** opens quality, audio, subtitles, scale, sleep timer and stream info.

![tv-oynatici-secenek](images/tv-oynatici-secenek.webp)

## Phone and tablet

Tap the screen to show the controls. At the top: close, title, **Ses ve altyazı** and options. In the center: large buttons. At the bottom: the program guide or progress bar and small buttons.

### Live TV

In the center: previous channel, play/pause and next channel. At the bottom: resolution, stream, last channel, **Kilit** (lock) and scale.

![tel-oynatici](images/tel-oynatici.webp)

### Movies and series

In the center: back 10 seconds, play/pause and forward 10 seconds. At the bottom: a full-width progress bar; in a series **Bölümler** and **Sonraki**; on the right **Hız**, **Kilit** and scale.

![tel-oynatici-dizi](images/tel-oynatici-dizi.webp)

![tablet-oynatici](images/tablet-oynatici.webp)

### Episode panel

Opens from the bottom on phones and from the right on tablets, with the episodes of every season. The playing episode is marked.

![tablet-bolumler](images/tablet-bolumler.webp)

### Audio and subtitles, next episode

![tel-ses-altyazi](images/tel-ses-altyazi.webp)

![tel-sonraki](images/tel-sonraki.webp)

### Foldable phones

The unfolded screen uses the tablet layout.

![fold-oynatici](images/fold-oynatici.webp)

### Gestures

| Gesture | Live TV | Movies and series |
|---|---|---|
| Tap | Shows/hides the controls | Shows/hides the controls |
| Double tap | Fill/fit the screen | Right: forward 10 s, left: back 10 s |
| Pinch | Fill/fit the screen | Fill/fit the screen |
| Horizontal swipe | Changes channel (left: next) | Shows the target time, seeks on release |
| Vertical swipe, left side | Brightness | Brightness |
| Vertical swipe, right side | Volume | Volume |

**Kilit** (lock) blocks touches; to unlock, tap the screen and press the lock button that appears.

## Picture quality

- When the video does not fill the screen, the rest is black.
- **Display refresh rate on Android TV:** When a film starts, the display switches, at the same resolution, to the lowest refresh rate that is a whole multiple of the video's frame rate: 23.976 fps films play at 23.976 Hz, 25 fps streams at 50 Hz. Each frame then stays on screen for the same time. The TV may go black for 1–2 seconds during the switch; leaving the player restores the previous mode. If the TV or device does not offer these modes (for example 60 Hz only), nothing changes.
- **Frame timing:** Android builds made with the patched libmpv queue frames with their presentation time, which prevents the dropped frames seen on Chromecast. GitHub Actions builds do not include the patch yet. See the [[Developer notes|Gelistirici]] (Turkish) for details.

## Keys

| Key | Live TV | Movies and series |
|---|---|---|
| OK / Enter | Opens the bar | TV: opens the bar. Windows: pauses |
| Right, left | Left: channel list, right: next stream | Seek 10 seconds |
| Up, down | Change channel | Series on TV: up opens the episode strip. Movies: nothing |
| Digits | Jump to a channel | |
| Space | Pause | Pause |
| Esc / Back | Closes the layer, then exits | Closes the layer, then exits |
