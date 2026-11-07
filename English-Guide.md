# English guide

RedoX TV is an IPTV player for Android TV, tablet, phone and Windows. The interface is currently in Turkish. Screenshots use sample data.

![tv-anasayfa](images/tv-anasayfa.webp)


## Install

Download from the [latest release](https://github.com/ByReDoxXx/RedoX-TV-3/releases/latest).

| Device | File |
|---|---|
| Chromecast and most Android TVs | `RedoX-TV-<version>-tv-armeabi-v7a.apk` |
| 64-bit Android TV | `RedoX-TV-<version>-tv-arm64-v8a.apk` |
| Phone | `RedoX-TV-<version>-telefon-arm64-v8a.apk` |
| Tablet | `RedoX-TV-<version>-tablet-arm64-v8a.apk` |
| Older phones and tablets | The `armeabi-v7a` build with the same name |
| Windows (64-bit) | `RedoX-TV-<version>-windows-x64.zip` |

On Android TV, enable wireless debugging and run `adb install -r <file>.apk`. On Windows, extract the zip and run `redox_tv.exe`. It opens full screen; press Esc twice on the home screen or Alt+F4 to quit.

## Add your lists

Open **Ayarlar › Kaynak ekle** (Settings › Add source). Choose **Canlı TV** (live TV), **Film** (movie) or **Dizi** (series), then the source: M3U/M3U8, JSON, HTML page, bulk list, Xtream, MAC/STB portal, file, folder, or sending from your phone by QR code.

![tv-kaynak-ekle](images/tv-kaynak-ekle.webp)


## Live TV and EPG

Pick a category at the top. On TV, focusing a channel starts a live preview, OK opens it full screen and a long OK adds it to favorites. **EPG çizelgesi** opens the program guide.

![tv-kanallar](images/tv-kanallar.webp)

![tv-epg](images/tv-epg.webp)


## Radio

Browse stations by genre and tune with the dial. Radio keeps playing while you use the rest of the app. The clock icon shows recently played songs.

![tv-radyo](images/tv-radyo.webp)

![tv-kadran](images/tv-kadran.webp)


## Movies and series

Lists added as movies or series appear in their own sections, with TMDB posters and details (enter your own TMDB key under Ayarlar › Veriler; an optional OMDb key adds IMDb ratings) where a title matches. Filter by category, genre and year. Series are organized into seasons and episodes from names such as `S01E02`, and playback resumes where you left off.

![tv-film](images/tv-film.webp)

![tv-suzgec](images/tv-suzgec.webp)

![tv-film-ayrinti](images/tv-film-ayrinti.webp)

![tv-dizi-sayfa](images/tv-dizi-sayfa.webp)


## Player

On TV, the bottom bar shows the program guide or progress bar with the end time, and buttons for channels, episodes, next episode, audio and subtitles, speed and start over. On phones and tablets, large play and skip buttons sit in the center, with swipe gestures, screen lock and an episode panel across all seasons. Before an episode ends, a "Next episode" card counts down. On Android TV the display switches to the video's frame rate when the TV supports it.

See the [[Player]] page for every screen, gesture and key.

![tv-oynatici-canli](images/tv-oynatici-canli.webp)

![tv-oynatici-film](images/tv-oynatici-film.webp)

![tv-bolum-seridi](images/tv-bolum-seridi.webp)

![tel-oynatici-dizi](images/tel-oynatici-dizi.webp)


## Favorites and split screen

Favorites are split into four tabs: TV (Televizyon), Radio (Radyo), Movies (Film) and Series (Dizi). Items added from your sources go to the tab that matches their list type. Use the search box to filter all tabs. On tablets and phones, drag and drop to reorder.

Star channels and stations, reorder them, and watch 2 or 4 channels at once. Sound comes from the selected tile.

![tv-favoriler](images/tv-favoriler.webp)

![tv-bolunmus-4](images/tv-bolunmus-4.webp)


## Keyboard and mouse

On Android TV, moving a mouse switches to a pointer-friendly layout with back buttons and a clickable player bar; pressing a remote or keyboard key switches back. Right-click and the mouse back button go back, and Esc goes back on the keyboard. This support is new in v3.0.0 and has not yet been widely tested with real hardware.

## Phone remote

With both devices on the same Wi-Fi, open **Diğer › Kumanda** (More › Remote) on your phone, pick the TV and enter the code it shows.

![tv-kumanda-kod](images/tv-kumanda-kod.webp)


## Troubleshooting

- **The TV goes black for a moment when a film starts or ends:** The display is switching to the film's refresh rate and back. This is expected; it does not happen on displays that offer only 60 Hz.
- **Stutter on Android TV or Chromecast:** Update to the latest version. If your TV's own picture processing (motion smoothing) is on, try turning it off for comparison.
- **A stream does not open:** Check your internet connection, try the next stream in the player, or refresh the list under Kaynaklar (Sources).
- **Reporting a bug:** Save a report under **Ayarlar › Hakkında** (Settings › About) and send it through [GitHub Issues](https://github.com/ByReDoxXx/RedoX-TV-3/issues). Do not share passwords or private list addresses.

## Building from source

See the [README](https://github.com/ByReDoxXx/RedoX-TV-3#building-from-source).
