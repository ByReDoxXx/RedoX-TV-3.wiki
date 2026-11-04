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

Options include quality, audio, subtitles, scale, sleep timer and stream info.

![tv-oynatici-film](images/tv-oynatici-film.webp)

![tv-oynatici-secenek](images/tv-oynatici-secenek.webp)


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


## Building from source

See the [README](https://github.com/ByReDoxXx/RedoX-TV-3#building-from-source).
