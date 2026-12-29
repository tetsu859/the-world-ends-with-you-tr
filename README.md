# The World Ends With You Türkçe Yama

Nintendo DS oyunu **The World Ends With You** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi. İngilizceden çevrildi.

**Sürüm:** v1.0.1, 29.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

| | |
|---|---|
| ![The World Ends With You: 104'e ulaşın. 60 dakikanız var. Başaramayan silinir.](img/ekran-1.webp) | ![The World Ends With You: Shiki: Dâhi! Sen bir dâhisin, Neku! Sensiz asla başaramazdım!](img/ekran-2.webp) |
| ![The World Ends With You: Adım Beat. Bu da benim partnerim, Rhyme.](img/ekran-3.webp) | ![The World Ends With You: Türkçe Telefon Menüsü yardımı](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | World Ends with You, The (USA) |
| Oyun kodu | AWLE |
| Dosya boyutu | 134.217.728 bayt (128 MB) |
| SHA-1 | `23e87b1e72aab7f9b718f83e92fd1c3039f23675` |

Yama **yalnızca bu sürümde** çalışır. Avrupa ve Japonya baskıları (Japonya'daki adı *Subarashiki Kono Sekai*) ve önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosya: 134.217.728 bayt, SHA-1 `f069ebf64d8bbd57d8e86392669a21ba55d8cc36`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/the-world-ends-with-you/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `World Ends with You, The (USA).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `The World Ends With You (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "World Ends with You, The (USA).nds" "The World Ends With You TR v1.0.1.xdelta" "The World Ends With You (TR).nds"
```

## Neler çevrildi

21.741 metin ve 400'den fazla yazılı resim:

- Üç haftalık hikâyenin bütün konuşmaları, Bir Başka Gün, bölüm özetleri ve gizli raporlar
- Sokaktakilerin düşünceleri ve akla kazınan sözler
- Rozet, giysi, yemek ve yetenek adları ile açıklamaları; menüler, öğreticiler, dükkâncılar, Tin Pin Slammer
- Yazılı resimler: menü başlıkları, düğmeler, gün kartları, bölüm sonu yazıları, açılıştaki el yazıları, yer adları
- Jenerikteki görev unvanları

### Oyundaki terimler

| İngilizcesi | Türkçesi |
|---|---|
| Noise | Gürültü |
| Reaper | Azrail |
| pin | rozet |
| Underground (UG) / Realground (RG) | Yeraltı / Yerüstü |

### Bilerek özgün bırakılanlar

- Oyunun logosu
- Kişi, marka, dükkân ve grup adları
- Yaratık adları (Dixiefrog ve öbürleri)
- Şarkılar ve sesler
- HP, EXP, ATK gibi kısaltmalar

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS çekirdeği (ekransız sınama aracımız) | denendi |
| melonDS (pencereli) | denenmedi |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Hikâye baştan sona elle oynanmadı, gerçek konsolda denenmedi.
- İki konsol isteyen kablosuz özellikler denenmedi.
- Çizimlerin arka planındaki birkaç süs yazısı ve Japonca tabela özgün hâliyle durur.
- İngilizce sürümün kaydıyla devam etmek denenmedi.

## Test

Bütün metinler kutusuna göre ölçüldü, 16.621 konuşma oyunun kendi balonunda tek tek açıldı. Oyunun 1.671 sahnesinden 1.561'i tek tek oynatıldı, kalan 110'unda söz yok; çeviriden kaynaklanan donma çıkmadı, bulunan kesik satırlar v1.0.1'de düzeldi. Açılış, telefon menüsü, rozetler, eşyalar, dükkânlar, yardım sayfaları, kayıt ve geri yükleme, savaş ve sonuç ekranı, bir Tin Pin maçı, gün kartları, bölüm sonları ve jenerik görüldü. v1.0'da alınmış kayıt v1.0.1'de açıldı. Tin Pin'in çoklu oyun ekranları ve birkaç menü yazısı oyunda görülemedi.

## Kayıt dosyası

Oyunun kendi kaydını kullanın; `.sav` dosyasının adı yamalı ROM'un adıyla aynı olmalı (ör. `The World Ends With You (TR).sav`).

Emülatör kayıt anları (save state) sürümler arasında taşınmaz.

**Güncelleme:** Yeni sürüm çıkarsa tam yaması yine **temiz (orijinal) ROM'a** uygulanır, Türkçe ROM'a değil. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu (hafta, gün, yer) belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.0.1** (29.12.2026): Azraillerin istediği eşyalar Türkçe adıyla, boş çıkan sorular ve birkaç resim düzeldi
- **v1.0** (28.12.2026): ilk sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. The World Ends With You Square Enix'e aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v1.0 | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v1.0 | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |
| Phoenix Wright: Ace Attorney | v1.0 | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
| Inazuma Eleven | v1.0.1 | [inazuma-eleven-tr](https://github.com/tetsu859/inazuma-eleven-tr) |
| The World Ends With You | v1.0.1 | [the-world-ends-with-you-tr](https://github.com/tetsu859/the-world-ends-with-you-tr) |
| Transformers Prime | v1.0 | [transformers-prime-tr](https://github.com/tetsu859/transformers-prime-tr) |
