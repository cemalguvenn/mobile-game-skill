# Oyuncu memnuniyeti ve monetizasyon dengesi

Amaç: oyuncu oyunu sevdiği için kalsın, gelir de bu sevginin yan ürünü olsun. Aşağıdaki
değerler **başlangıç varsayılanlarıdır**. Oyuna özel değerler `docs/ECONOMY.md`'ye yazılır ve
remote config'ten ayarlanabilir olur. Production config'i değiştirmek ayrı bir canlı işlemdir
ve onay ister (`existing-game.md`).

## Kesin kurallar
- Çekirdek ilerleme parayla kilitlenmez. Ücretsiz oynayan oyuncu oyunu bitirebilir.
- Pay-to-win yok. Satın alınan şey zaman, kozmetik veya kolaylık sağlar; rakibe üstünlük
  sağlamaz.
- Karanlık desen yok: sahte veya sürekli yenilenen geri sayım, sahte "X" düğmesi, "hayır,
  kazanmak istemiyorum" gibi utandırıcı ret metni, kazara satın alma.
- Ödüllü reklam her zaman isteğe bağlıdır ve verdiği değer gerçektir. İzlenmezse oyuncu
  cezalandırılmaz.
- Rastgele içerikli paketlerde olasılık tablosu gösterilir (brain `topics/app-store.md`, 3.1.1).
- Reklam kaldırma satın alımı interstitial ve banner'ı kaldırır, ödüllü reklamı isteğe bağlı
  bırakır. Kapsam mağaza açıklamasında net yazılır.
- Her SKU'nun reklam hakkı (var mı, süresi, restore ile geri gelir mi) `docs/ECONOMY.md`'deki
  IAP tablosunda yazılıdır. Daha önce satılmış bir söz geri alınmaz.
- Paywall ve IAP metinleri global kurallara uyar: fiyat, süre, yenileme, Restore, Terms ve
  Privacy.

## Reklam için varsayılan tavanlar
- İlk oturumda ve ilk ~5 dakikada interstitial yok. Tutorial bitmeden de yok.
- İki interstitial arasında en az 90 saniye ve en az 2 seviye geçsin.
- Interstitial yalnızca doğal duraklarda gösterilir (seviye sonu). Oyun içinde veya kayıptan
  hemen sonra gösterilmez.
- Bir oturumdaki interstitial sayısına tavan konur (ör. 6). Ödeme yapmış oyuncuya
  interstitial gösterilip gösterilmeyeceği SKU tablosundaki reklam hakkına göre belirlenir.
- Banner oynanış alanını kapatmaz ve yanlışlıkla tıklamaya yol açacak kadar dokunma alanına
  yakın durmaz.

## Ekonomi
- Her para birimi için kaynak ve harcama tablosu `docs/ECONOMY.md`'de tutulur.
- Değişiklikten önce simülasyon çalışır: az, orta ve çok oynayan profiller için ilk 7 günde
  birikim. Last Broadcast'teki sim yaklaşımı örnektir.
- Enflasyona bakılır: biriken ve harcanacak yeri kalmayan para birimi bir tasarım hatasıdır.
- Fiyatlar mağaza fiyat kademelerine göre düşünülür. Bölgesel fiyatlandırmada ASC'nin
  otomatik eşitlemesinden bilinçli olarak sapılırsa bu karar `DECISIONS.md`'ye yazılır.

## Ölçüm
Veri olmadan denge kurulamaz. Analytics event planı oyunun iskeletinde tanımlanır.

Asgari event seti:
- `tutorial_step` (adım)
- `level_start`, `level_complete`, `level_fail` (`level_id`, deneme sayısı, süre)
- `currency_earn`, `currency_spend` (para birimi, miktar, kaynak/harcama yeri)
- `ad_offer`, `ad_show`, `ad_reward` (yerleşim, sonuç)
- `iap_view`, `iap_purchase` (ürün, yerleşim)
- `session_start` (oturum sayısı)

İzlenecek KPI'lar:
- D1, D7 ve D30 retention; oturum uzunluğu ve günlük oturum sayısı
- Seviye hunisi: hangi seviyede bırakıyorlar?
- Ödüllü reklam kabul oranı; DAU başına reklam gösterimi
- ARPDAU, ödeme yapan oranı, ARPPU

Bir monetizasyon değişikliği önerirken hangi KPI'yı neden etkileyeceğini ve
retention'a etkisini birlikte yaz. Retention'ı düşüren bir gelir artışı varsayılan olarak
reddedilir.

Yeni SDK veya yeni veri toplama bir oyuncu etkisi maddesidir: yapılandırılmış hâliyle ne
topladığı incelenir; gizlilik politikası, ASC etiketleri ve Play Data safety gerekirse
güncellenir. Çocuk kitlesi ihtimali varsa analytics de `kids-privacy.md` kurallarına tabidir.
