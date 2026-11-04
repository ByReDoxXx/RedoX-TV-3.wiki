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
{ "REDOX_DATA_KEY": "<şifreli veri paketlerinin anahtarı>", "TMDB_TOKEN": "<TMDB API belirteci>" }
```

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
