# Live-ops, sezonlar ve featuring

Amaç: hiçbir fırsat son haftada fark edilmesin. Takvim her oyunda `docs/LIVEOPS.md`'de durur.
Oturum başında ve haftalık zamanlanmış kontrolde okunur.

## Takvim
`templates/LIVEOPS.md` tablosunu kullan. Her satırda şunlar olur:
- tarih aralığı
- tür: sezonluk tema, In-App Event, featuring nomination, büyük güncelleme, aylık SKU, platform
  etkinliği
- **son tarih** ve **hazırlık başlangıcı**
- gerekenler (kod, içerik, görsel, metin, IAP)
- durum

Genel sezon fırsatları (oyuna uyanlar seçilir): Sevgililer Günü, Bahar/Paskalya, Ramazan ve
bayramlar, yaz, Cadılar Bayramı, Black Friday, kış ve yılbaşı, Ay Yeni Yılı, oyunun yıl
dönümü. Pazarına göre bölgesel tarihler eklenir. Her yıl Ekim'de bir sonraki yılın takvimi
çıkarılır.

## Featuring (App Store)
- ASC'deki **Featuring Nominations** ile yeni oyun, büyük güncelleme veya etkinlik Apple'a
  önerilir. Apple'ın önerdiği ön süre birkaç haftadan birkaç aya kadar uzanabilir. Güncel
  kuralı her seferinde Apple Developer sayfasından doğrula ve son tarihi buna göre koy.
  Varsayılan plan: büyük bir lansman için en az **8 hafta** önceden.
- Nomination için hazırlanacaklar (senin hazırlığın): kısa ve güçlü bir anlatı (ne yeni, neden
  şimdi, kime), öne çıkan özellikler, yerelleştirme, erişilebilirlik ve teknoloji kullanımı
  (Apple'ın önem verdiği konular), yüksek kaliteli görsel ve video.
- Formu Cemal gönderir. Taslak metni `docs/featuring/<tarih>-<konu>.md` dosyasına yaz.

## In-App Events ve Google Play
- In-App Events App Review'dan geçer; görsel ve metin ister. Henüz onaylı sürümü olmayan
  uygulamada etkinlik ilk sürümle birlikte gönderilir. Apple'ın sınırları (etkinliğin ne kadar
  önceden yayınlanabileceği, süresi, aynı anda kaç etkinlik) güncel dokümandan doğrulanır.
  Takvimde gönderim, yayın ve etkinlik başlangıcı ayrı tarihler olarak yazılır. Stüdyo hedefi:
  inceleme payı için etkinlik başlangıcından en az 3 hafta önce gönderim.
- Android yayınlanıyorsa Play Console'daki promosyon içeriğini (LiveOps) takvime kendi satırıyla
  ekle: uygunluk koşulu, gönderim aralığı ve kaynak linki Play'in güncel dokümanından alınır.
  Apple tarihleri Play'e kopyalanmaz.

## Etkinliği kodlarken
- Başlangıç ve bitiş tarihleri remote config'ten gelir. Koda gömülü tarih olmaz.
- Saat dilimi ve cihaz saatini ileri alma (hile) senaryoları test edilir.
- Etkinlik bitince oyuncunun kazandıkları korunur. Etkinlik varlıkları sonraki sürümde
  temizlenir.
- Bir etkinlik yeni bir IAP gerektiriyorsa kritik yolu tahmin etmeden önce ürün tipini, o tipin
  ilk ürünü olup olmadığını ve abonelik grubunun durumunu kontrol et. Apple ilk ürünü sürümle
  ister; stüdyo kuralı olarak yeni IAP'ler de güvenlik için sürümle gönderilir. Bu, hazırlık
  başlangıcını öne çeker.
