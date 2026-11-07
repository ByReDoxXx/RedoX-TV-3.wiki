# Oynatıcı

*English: [[Player|Player]]*

Oynatıcı media_kit (libmpv) üzerine kuruludur. Televizyonda kumandaya, telefon ve tablette dokunmaya göre ayrı arayüzü vardır.

## Televizyon

### Canlı yayın

Alt çubukta kanal numarası ve adı, çözünürlük, akış, şimdiki program ve ilerlemesi, sağda da **Sonra** gelecek program görünür. Düğmeler: önceki kanal, oynat/duraklat, sonraki kanal, **Kanallar**, **Ses ve altyazı**, **Son** (bir önceki izlenen kanal), **Akış** (kanalın başka akışı) ve **⋯** seçenekler.

![tv-oynatici-canli](images/tv-oynatici-canli.webp)

### Kanal listesi

**Kanallar** ya da sol tuş kanal listesini açar. Kategoriler üstte; her kanalda şimdiki program, ilerlemesi ve sıradaki program yazar.

![tv-kanal-listesi](images/tv-kanal-listesi.webp)

### Film

Süre çubuğunun yanında kalan süre ve **Bitiş** saati yazar; hız değişince bitiş saati de ona göre hesaplanır. Düğmeler: 10 saniye geri, oynat/duraklat, 10 saniye ileri, **Ses ve altyazı**, **Hız**, **Baştan başla**.

![tv-oynatici-film](images/tv-oynatici-film.webp)

Duraklatınca afiş, başlık ve hız bilgisi görünür.

![tv-duraklat](images/tv-duraklat.webp)

### Dizi: bölüm şeridi

Dizide **Bölümler** düğmesi ya da yukarı tuşu bölüm şeridini açar. Tüm sezonlar üstte sekme olarak durur; sağ/sol bölüm seçer, OK oynatır, aşağı kapatır. **Sonraki** düğmesi sıradaki bölümü hemen açar.

![tv-bolum-seridi](images/tv-bolum-seridi.webp)

### Sonraki bölüm

Bölümün bitmesine 15 saniye kala sağ altta kart çıkar. 3 saniye kalınca sıradaki bölüm kendiliğinden başlar. **Şimdi oynat** hemen geçer, **İptal** bu bölüm için kartı kapatır.

![tv-sonraki](images/tv-sonraki.webp)

### Ses ve altyazı

Ses dili, altyazı ve altyazı boyutu tek panelde.

![tv-ses-altyazi](images/tv-ses-altyazi.webp)

### Seçenekler

**⋯** düğmesi kalite, ses, altyazı, ölçek, uyku zamanlayıcısı ve yayın bilgisini açar.

![tv-oynatici-secenek](images/tv-oynatici-secenek.webp)

## Telefon ve tablet

Ekrana dokununca katman açılır. Üstte kapat, başlık, **Ses ve altyazı** ve seçenekler; ortada büyük düğmeler; altta yayın akışı ya da süre çubuğu ve küçük düğmeler vardır.

### Canlı yayın

Ortada önceki kanal, oynat/duraklat ve sonraki kanal. Altta çözünürlük, akış, son kanal, **Kilit** ve ölçek.

![tel-oynatici](images/tel-oynatici.webp)

### Film ve dizi

Ortada 10 saniye geri, oynat/duraklat ve 10 saniye ileri. Altta tam genişlik süre çubuğu, dizide **Bölümler** ve **Sonraki**, sağda **Hız**, **Kilit** ve ölçek.

![tel-oynatici-dizi](images/tel-oynatici-dizi.webp)

![tablet-oynatici](images/tablet-oynatici.webp)

### Bölümler paneli

Telefonda alttan, tablette sağdan açılır; tüm sezonların bölümleri bir arada. Oynayan bölüm işaretlidir.

![tablet-bolumler](images/tablet-bolumler.webp)

### Ses ve altyazı, sonraki bölüm

![tel-ses-altyazi](images/tel-ses-altyazi.webp)

![tel-sonraki](images/tel-sonraki.webp)

### Katlanabilir telefon

Açık ekranda tablet düzeni kullanılır.

![fold-oynatici](images/fold-oynatici.webp)

### Dokunma hareketleri

| Hareket | Canlı TV | Film ve dizi |
|---|---|---|
| Tek dokunma | Katmanı açar/kapar | Katmanı açar/kapar |
| Çift dokunma | Ekranı doldurur/sığdırır | Sağda 10 sn ileri, solda 10 sn geri |
| İki parmakla açma/kapama | Ekranı doldurur/sığdırır | Ekranı doldurur/sığdırır |
| Yatay kaydırma | Kanal değiştirir (sola: sonraki) | Gidilecek zamanı gösterir, bırakınca sarar |
| Solda dikey kaydırma | Parlaklık | Parlaklık |
| Sağda dikey kaydırma | Ses | Ses |

**Kilit** dokunmaları kapatır; kilidi açmak için ekrana dokunup çıkan kilit düğmesine basın.

## Görüntü kalitesi

- Film ekranı tam doldurmuyorsa kalan alan siyahtır.
- **Android TV'de ekran hızı:** Film başlarken ekran, aynı çözünürlükte filmin kare hızının tam katı olan en düşük yenilemeye geçer: 23,976 fps film 23,976 Hz'de, 25 fps yayın 50 Hz'de oynar. Böylece her kare ekranda eşit süre kalır. Geçişte TV ekranı 1–2 saniye kararabilir; oynatıcıdan çıkınca eski moda dönülür. TV ya da cihaz bu modları sunmuyorsa (örneğin yalnız 60 Hz) değişiklik olmaz.
- **Kare zamanlaması:** Yamalı libmpv ile derlenen Android sürümlerinde kareler ekrana gösterim zamanıyla verilir; Chromecast'te görülen kare kaybını önler. GitHub Actions derlemeleri henüz yamasızdır. Ayrıntı için [[Geliştirici notları|Gelistirici]].

## Tuşlar

| Tuş | Canlı TV | Film ve dizi |
|---|---|---|
| OK / Enter | Çubuğu açar | TV: çubuğu açar. Windows: duraklatır |
| Sağ, sol | Sol: kanal listesi, sağ: sonraki akış | 10 saniye sarar |
| Yukarı, aşağı | Kanal değiştirir | Dizi, TV: yukarı bölüm şeridi. Film: işlem yok |
| Rakamlar | Kanala atlar | |
| Boşluk | Duraklatır | Duraklatır |
| Esc / Geri | Katmanı kapatır, sonra çıkar | Katmanı kapatır, sonra çıkar |
