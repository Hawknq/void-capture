# VOID Capture — Gizlilik Politikası

**Son güncelleme: 2 Ocak 2027**

VOID Capture, Tunahan Asma (Hawking) tarafından geliştirilen bir tarayıcı eklentisidir.

## Kısaca
**VOID Capture hiçbir veri toplamaz ve toplanan hiçbir veriyi geliştiriciye göndermez.** Eklentinin kendi sunucusu yoktur; analiz, reklam veya takip aracı kullanmaz. Ekran görüntüleri ve kayıtlar yalnızca bilgisayarınıza iner.

## Tarayıcınızda saklananlar
Yalnızca tarayıcınızın yerel deposunda (`chrome.storage.local` ve eklentinin kendi yerel veritabanı) tutulur ve cihazınızdan çıkmaz:
- Ayarlarınız (gecikme, dosya adı şablonu, kayıt kalitesi, ses seviyeleri, kamera tercihleri);
- "Son görüntüler" listesi: çektiğiniz görüntülerin küçük resimleri ve son hâlleri, başlık, site adı ve etiketler. "Eski görüntüleri otomatik sil" seçeneğiyle ya da elle silinebilir.

Eklentiyi kaldırdığınızda bu veriler tarayıcı tarafından silinir.

## İzinler ne için kullanılır
- **Etkin sekme / sekmeler / betik ekleme / tüm siteler:** Görünen alanı, seçili alanı ya da tüm sayfayı yakalamak; kayıt sırasında sayfada kontrol çubuğunu göstermek. Sayfa içeriği kaydedilmez ve gönderilmez. "Otomatik gizle" taraması yalnızca hassas bilginin yerini bulur, metni hiçbir yere kaydetmez.
- **Sekme sesi yakalama ve ekran paylaşımı:** Yalnızca siz kaydı başlattığınızda, sekmenin ya da ekranın görüntüsünü ve sesini kaydetmek için.
- **Mikrofon ve kamera:** Yalnızca siz açtığınızda; tarayıcı izin sorar.
- **İndirmeler:** Görüntü ve videoları İndirilenler\VOID Capture klasörüne kaydetmek için.
- **Pano yazma:** "Kopyala" düğmesi için.
- **Depolama:** Yukarıdaki ayarları ve son görüntüleri saklamak için.
- **Bildirimler:** Kısayol ya da sağ tıkla görüntü alınamadığında nedenini söylemek için.

## Sürümle gelen ağ istekleri
- **Yeni sürüm kontrolü:** 12 saatte bir bu deponun `version.json` dosyası GitHub'dan (raw.githubusercontent.com) okunur. Veri gönderilmez; Hakkında penceresinden kapatılabilir.
- **Görüntüdeki yazıyı alma (OCR):** eklentinin içindeki Tesseract ile cihazında yapılır; görüntü hiçbir yere gönderilmez.

## Üçüncü taraflar
Eklenti hiçbir siteye ek veri göndermez. GIF üretimi eklentinin içindeki yerel bir kütüphane (gifenc) ile yapılır.

## Çocuklar
Eklenti çocuklardan bilerek veri toplamaz. Zaten hiçbir kişisel veri toplamamaktadır.

## Değişiklikler
Bu metin, ürün veya yasal gereklilikler değiştiğinde güncellenebilir. Güncel hali her zaman bu depodadır; en üstteki tarih değiştirilir.

## Ayar yedeği
"Ayarları yedekle" dediğinde ayarların cihazına bir dosya olarak iner; hiçbir yere gönderilmez. Dosya yalnızca sen "Yedekten yükle" ile seçtiğinde okunur.

## Yarım kalan çizimler
Düzenleyicide çizim yaparken görüntünün çizimsiz hali ve çizimlerin, sayfa yenilenince geri gelsin diye yalnızca bu tarayıcıda tutulur. Bir günden eski kayıtlar sonraki açılışta, görüntüyü geçmişten sildiğinde de hemen silinir.

## İletişim ve haklarınız
6698 sayılı KVKK ve (geçerli olduğu yerlerde) GDPR kapsamındaki haklarınız ve tüm sorularınız için:
**Tunahan Asma (Hawking)**, Türkiye · [tuna.asma@outlook.com](mailto:tuna.asma@outlook.com) · [hawkingunion.space](https://hawkingunion.space)

---
© 2026 Tunahan Asma (Hawking) — VOID™. Tüm hakları saklıdır.
