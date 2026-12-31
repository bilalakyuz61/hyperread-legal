# HyperRead — Gizlilik Politikası

Son güncelleme: 31 Aralık 2026

## Özet

HyperRead sizden **hiçbir kişisel veri toplamaz.** Hesap açmanız gerekmez,
kayıt istemez, kimliğinizi sormaz. Uygulamada analitik, reklam ağı ya da
çökme raporlama aracı bulunmaz.

## Cihazınızda saklananlar

Aşağıdaki bilgiler **yalnızca telefonunuzda** durur ve hiçbir yere
gönderilmez:

- İndirdiğiniz kitapların metinleri
- Kütüphane kayıtlarınız (ad, renk etiketi, grup, sabitleme, arşiv durumu)
- Okuma konumunuz ve ilerlemeniz
- Okuma ayarlarınız (hız, yazı tipi, renk paleti, okuma modu)
- Okuma istatistikleriniz (okunan kelime sayısı, hız kovaları, sınav
  sonuçları, günlük okuma süresi ve günlük hedefiniz)

Uygulamayı kaldırdığınızda bu verilerin tamamı silinir.

## Ağ üzerinden yapılan işlemler

Uygulama yalnızca **siz istediğinizde** ve yalnızca şu adreslere bağlanır:

| Kaynak | Ne için |
|---|---|
| `*.wikisource.org` | Eser arama ve metin indirme |
| `gutendex.com`, `gutenberg.org` | Project Gutenberg araması ve indirme |
| `archive.org` | Internet Archive araması ve indirme |
| `export.arxiv.org` | arXiv makale araması ve indirme |
| `standardebooks.org` | Standard Ebooks araması ve indirme |
| `ekitap.ktb.gov.tr` | Kültür ve Turizm Bakanlığı e-kitaplarını indirme |
| `*.wikipedia.org` | Arama sonuçlarında yazar portresi gösterme |
| Sizin girdiğiniz adres | "Bağlantıdan içe aktar" özelliğini kullanırsanız |
| Google ML Kit sunucuları | Yalnızca çeviri dil paketini indirmeyi seçerseniz |
| `sozluk.gov.tr` | Yalnızca sözlüğü açtıysanız, aradığınız kelime |
| `tr.wiktionary.org` | Yalnızca sözlüğü açtıysanız, aradığınız kelime |
| `api.mymemory.translated.net` | Yalnızca çevrimiçi çeviriyi açtıysanız, çevrilen metin |

Bu isteklerde arama sorgunuz ve uygulamanın adını taşıyan bir tanıtım
başlığı (User-Agent) gönderilir. **Kimliğinizi belirleyen hiçbir bilgi
gönderilmez**: hesap yok, cihaz kimliği yok, reklam kimliği yok, konum
yok.

Bu siteler kendi sunucu günlüklerinde IP adresinizi tutabilir; bu, bir web
tarayıcısıyla o siteleri ziyaret etmenizden farklı değildir ve ilgili
sitelerin kendi gizlilik politikalarına tabidir.

## Çeviri

Çeviri varsayılan olarak **telefonunuzun içinde** yapılır. Aşağıdaki
"Çevrimiçi çeviri"yi kendiniz açmadıkça çevirdiğiniz kelime, cümle ya da
kitabın herhangi bir parçası hiçbir sunucuya gönderilmez.

Bunun çalışması için dil paketinin bir kez indirilmesi gerekir. İndirmeyi
siz başlatırsınız; uygulama kendiliğinden indirmez. İndirme sırasında
Google'ın sunucularına yalnızca **hangi dilin istendiği** gider —
çevirdiğiniz metin değil. Paket indikten sonra çeviri internet
bağlantısı olmadan da çalışır.

Dil paketleri telefonunuzda durur ve uygulamayı kaldırdığınızda silinir.

## Sözlük

Sözlük **varsayılan olarak kapalıdır.** Açarsanız, anlamını sorduğunuz
kelime Türk Dil Kurumu'nun sunucusuna (`sozluk.gov.tr`) ve
Vikisözlük'e (`tr.wiktionary.org`) gönderilir. İlki kelimenin Türkçe
anlamını, ikincisi seçtiğiniz dildeki karşılığını veriyor.

Bu, çeviriden farklıdır: çeviri telefonun içinde yapılır ve metin dışarı
çıkmaz; sözlük için aynı şey geçerli değildir. Gönderilen tek şey o
kelimedir — okuduğunuz kitap, cümlenin geri kalanı ya da kimliğinizi
belirten bir bilgi gönderilmez.

Sözlüğü Ayarlar'dan dilediğiniz zaman kapatabilirsiniz.

## Çevrimiçi çeviri

Çeviri **varsayılan olarak cihazda** yapılır ve metin telefondan çıkmaz.
Ayarlardan "Çevrimiçi çeviri"yi açarsanız, çevirdiğiniz kelime ya da
cümle MyMemory'nin sunucusuna gönderilir. Karşılığında belirgin şekilde
daha iyi bir çeviri alırsınız — cihazdaki modeller telefona sığsın diye
küçüktür.

Bu istekte varsayılan olarak **hiçbir kimlik bilgisi gönderilmez**:
hesap yok, e-posta yok, cihaz kimliği yok. Günlük sınır cihaz başına
5000 karakterdir.

Ayarlarda isteğe bağlı bir e-posta alanı vardır. **Boş gelir ve hiçbir
yerden otomatik doldurulmaz.** Kendi adresinizi yazarsanız günlük sınır
50 000 karaktere çıkar; karşılığında yazdığınız adres her istekle
MyMemory'ye gönderilir. Yazmazsanız hiçbir adres gönderilmez.

Dilediğiniz zaman Ayarlar'dan kapatabilirsiniz; kapalıyken bu adrese
hiç bağlanılmaz.

## İzinler

Uygulama yalnızca **internet erişimi** ister. Kamera, mikrofon, konum,
rehber, takvim, dosya sistemi taraması gibi izinler istenmez.

Cihazınızdan dosya (EPUB, PDF, Word, metin) eklemek isterseniz sistemin
belge seçicisi açılır; uygulama yalnızca sizin seçtiğiniz dosyaya erişir,
depolamanızın geri kalanını göremez.

## Çocuklar

Uygulama çocuklara yönelik değildir ve çocuklardan bilerek veri toplamaz —
zaten kimseden veri toplamaz.

## Üçüncü taraf hizmetler

Uygulamada reklam ağı, analitik hizmeti ya da çökme raporlama aracı
bulunmaz. Hiçbir üçüncü tarafla veri paylaşılmaz.

## Değişiklikler

Bu politika değişirse güncellenmiş sürüm bu adreste yayımlanır ve yukarıdaki
tarih değiştirilir.

## İletişim

Sorularınız için: bilalakyuz61@gmail.com
