# Geliştirici notları

## Gerekenler

- Flutter 3.47.9
- Android SDK ve Java 17
- Windows için Visual Studio C++ araçları; proje NTFS sürücüde olmalıdır

## Derleme

TV, tablet ve telefon ayrı APK'lardır:

```bash
flutter pub get
flutter build apk --release --flavor tv --split-per-abi --dart-define-from-file=keys.json
flutter build apk --release --flavor tablet --split-per-abi --dart-define-from-file=keys.json
flutter build apk --release --flavor phone --split-per-abi --dart-define-from-file=keys.json
flutter build windows --release --dart-define-from-file=keys.json
flutter build linux --release --dart-define-from-file=keys.json
```

`keys.json` depoda yoktur ve hiçbir yere yüklenmemelidir:

```json
{ "REDOX_DATA_KEY": "<şifreli veri paketlerinin anahtarı>" }
```

## Yamalı libmpv

Android'de oynatıcı `media_kit_libs_android_video` paketinin libmpv'sini kullanır. Bu paketin yerel kopyası `third_party/media_kit_libs_android_video` altındadır ve `pubspec.yaml` içindeki `dependency_overrides` ile bağlanır.

- Yama (`patches/mpv/redox_render_at_time.patch`), `vo_mediacodec_embed` çıkışının kareleri "hemen göster" yerine gösterim zamanıyla (`av_mediacodec_render_buffer_at_time`) vermesini sağlar. Chromecast'te karelerin yaklaşık %0,7'si ekrana gelmeden eziliyordu; yamayla ölçümde 0.
- `android/local.properties` dosyasına `redox.libmpv.dir=<klasör>` yazılırsa o klasördeki `default-arm64-v8a.jar` ve `default-armeabi-v7a.jar` indirilen paketlerin yerine geçer. Yazılmazsa (örneğin GitHub Actions) paketin kendi kütüphanesi kullanılır.
- Derleme adımları: `third_party/media_kit_libs_android_video/REDOX.md`. media_kit güncellenince yama yeniden uygulanıp derlenmelidir.

## Ekran hızı

TV'de film başlayınca `lib/core/playback/engine/display_rate.dart` ekranı filmin kare hızına geçirir (`flutter_displaymode` paketi). Mod değişince bazı TV'ler HDMI bağlantısını kısa süre keser ve cihaz varsayılan moduna dönebilir; bu yüzden geçişten sonra ekran 3 saniye arayla kontrol edilir ve gerekirse mod en çok 3 kez yeniden istenir.

## Test

```bash
flutter analyze
flutter test
REDOX_SNAPSHOT=1 flutter test
```

Son komut ekran görüntülerini `build/` altına yazar. Bu wikideki görüntüler bu testlerden üretilir.

Kaynak kanal listesi depoda değildir. Onu kullanan testler, liste geliştiricinin bilgisayarında yoksa atlanır.

## Öğretici hikâye görüntüleri

```bash
REDOX_TUTORIAL=1 flutter test test/tutorial
python tools/egitim/webp.py
```

## Sürüm çıkarma

1. `pubspec.yaml` ve `lib/core/brand/app_info.dart` içindeki sürümü güncelleyin; bir test ikisinin aynı olduğunu denetler.
2. Testleri çalıştırıp `v<sürüm>` etiketi atın.

GitHub Actions yalnız `v*` etiketinde ya da elle başlatılınca derler.

## Mimari

| Klasör | İçerik |
|---|---|
| `lib/core/` | Oynatma motoru (media_kit), içerik, tema, ortak bileşenler |
| `lib/features/` | Ekranlar |
| `design/` | Tasarım sistemi |
| `test/` | Birim, bileşen ve ekran görüntüsü testleri |
| `tools/` | Veri ve görüntü üretim araçları |

Arayüz biçimi (TV, tablet, telefon, masaüstü) derlemeden gelir: `FormFactor.current`.
