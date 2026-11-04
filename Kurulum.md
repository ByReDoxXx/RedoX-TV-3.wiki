# Kurulum

Şu anda yayında hazır dosya yok; uygulama [kaynaktan derlenebilir](Gelistirici). Yeni sürüm yayımlandığında dosya adları şöyledir:

| Cihaz | Dosya |
|---|---|
| Chromecast ve çoğu Android TV | `RedoX-TV-<sürüm>-tv-armeabi-v7a.apk` |
| 64 bit Android TV | `RedoX-TV-<sürüm>-tv-arm64-v8a.apk` |
| Telefon | `RedoX-TV-<sürüm>-telefon-arm64-v8a.apk` |
| Tablet | `RedoX-TV-<sürüm>-tablet-arm64-v8a.apk` |
| Eski telefon ve tabletler | Aynı adların `armeabi-v7a` sürümü |
| Windows (64 bit) | `RedoX-TV-<sürüm>-windows-x64.zip` |

TV, tablet ve telefon sürümleri ayrıdır. Cihazınızın sürümünü indirin; arayüz buna göre gelir.

## Telefon ve tablet

1. APK'yı cihaza indirin ve açın.
2. Sorarsa bu kaynaktan uygulama yüklemeye izin verin.
3. Kurulum bitince RedoX TV'yi açın.

## Android TV ve Chromecast

TV'de tarayıcı olmadığından APK'yı bilgisayardan göndermek en kolayıdır:

1. TV'de **Ayarlar › Sistem › Hakkında** altında **Android TV OS derlemesi**'ne art arda basarak Geliştirici seçeneklerini açın.
2. **Geliştirici seçenekleri › Kablosuz hata ayıklama**'yı açın ve TV'nin gösterdiği adresle eşleşin.
3. Bilgisayarda:

```bash
adb connect <tv-adresi>:<port>
adb install -r RedoX-TV-<sürüm>-tv-armeabi-v7a.apk
```

Menü adları TV markasına göre değişebilir. Kurulum, RedoX'ta açık olan yayını keser.

## Windows

1. Zip'i bir klasöre açın.
2. `redox_tv.exe`'yi çalıştırın. Uygulama imzasız olduğu için SmartScreen uyarı verebilir.
3. Uygulama tam ekran açılır. Ana ekranda Esc'e iki kez ya da Alt+F4'e basarak çıkın.

## Linux

v3.0.0'da hazır paket yoktur. [[Geliştirici notları|Gelistirici]] sayfasındaki gibi kaynaktan derlenir.
