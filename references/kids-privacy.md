# Hedef kitle, çocuklar ve COPPA

Rahat, sevimli, hayvanlı oyunlar (kedi, sıralama, renkli bulmaca) çocukların ilgisini çeker.
Bu yüzden OXVENU oyunlarında çocuk kitlesi gerçek bir risktir. Kararı açıkça ver ve yaz; "kimse
sormaz" diye geçiştirme.

**Önemli:** Mağaza ve hukuk kuralları sık değişir. Bu dosya bir kontrol listesidir, hukuki
görüş değildir. Karar anında Apple App Review Guidelines (1.3 Kids, 5.1.4), Google Play
Families Policy, FTC COPPA kuralı (2025 değişiklikleri) ve AdMob/Unity çocuk ayarlarının güncel
hâlini web'den doğrula ve kaynağı `DECISIONS.md`'ye yaz.

## 1. Kitleyi sınıflandır (GDD, Tur 2)
- **A — 13 yaş altı hedeflenmiyor ve çocuklara özel bir çekicilik yok:** standart akış.
- **B — Karışık kitle:** hedef yetişkin, ama çocuklar da kitlenin bir parçası olabilir.
  OXVENU oyunlarının çoğu buraya girer.
- **C — Çocuklara yönelik:** çocuklar birincil kitle. Kids kategorisi veya Teacher Approved
  rozeti olmasa da bu sınıfta olunabilir.

Sınıflandırma FTC'nin kitle ölçütlerine göre yapılır (konu, görsel içerik, animasyon
karakterler, müzik, dil, reklamlar, gerçek kitle verisi). Mağaza yaş derecelendirmesi, Apple
Kids kaydı ve Play'in Teacher Approved incelemesi bundan ayrı kararlardır. Ayrıca "gerçek
bilgi" durumu tanımlanır: bir oyuncunun çocuk olduğu öğrenilirse (destek e-postası, yorum) o
kullanıcının verisine ne olacağı yazılır.

**Yaş eşiği yalnızca 13 değildir ⏱:** ABD (COPPA) 13 yaş altı; AB'de (GDPR Madde 8) üye
ülkeye göre 13–16 (varsayılan 16); Birleşik Krallık'ta Children's Code 18 yaş altını kapsar.
ABD eyaletlerinin yaş doğrulama yasaları ve Apple'ın **Declared Age Range** API'si takip
edilir. **COPPA 2025 değişiklikleri ⏱:** çocuk verisi işleniyorsa üçüncü taraf paylaşımı (ör.
hedefli reklam) için ayrı ebeveyn onayı, yayımlanmış yazılı veri saklama politikası ve yazılı
bilgi güvenliği programı gerekir.

Sınıf `DECISIONS.md`'ye ADR olarak yazılır ve gerekçesi verilir (tema, sanat, metin, mağaza
görselleri).

## 2. Sınıfa göre yapılacaklar
- **Hepsinde:**
  - ASC yaş derecelendirme anketi gerçeğe uygun doldurulur.
  - Minimum veri toplanır; gizlilik politikası gerçekte toplanan veriyle birebir uyuşur.
  - Mağaza metni ve görselleri hedef kitleyle tutarlıdır.
- **B ve C — açılış varsayılanı çocuk güvenli yoldur.** Yaş bilinmeden (ilk açılış, yaş
  sorusu atlandı, cevap yok) hiçbir SDK kalıcı tanımlayıcı veya muafiyet dışı veri
  göndermez; analytics ve reklam SDK'larının kendiliğinden başlaması kapatılır. Doğrulanabilir
  ebeveyn onayı veya yetişkin cevabı gelene kadar bu yol sürer. Satın alma için ebeveyn kapısı
  bu onayın yerine geçmez. Muafiyet kullanılıyorsa gerekçesi `DECISIONS.md`'ye yazılır.
  Yaş sorusunu atlama ve SDK auto-init senaryoları test edilir.
- **B:**
  - Tarafsız bir yaş sorusu (doğum yılı, yönlendirmesiz) önerilir; çocuk olarak işaretlenen
    kullanıcıda kişiselleştirilmiş reklam ve izleme kapalı kalır.
  - Reklam ağlarının çocuk/yaş ayarları **güncel SDK API'siyle** bağlanır. Örneğin AdMob iOS'ta
    eski `tagForChildDirectedTreatment` / `tagForUnderAgeOfConsent` bayraklarının yerini
    `ageRestrictedTreatment` (child / teen / unspecified) aldı ⏱; Unity'de davranış dashboard ayarlarına ve mediasyon
    adaptörüne bağlı. Uygulamada kurulu SDK ve adaptör sürümleri, dashboard ayarları ve
    çocuk/bilinmeyen/yetişkin davranışının test sonucu her ağ için kaydedilir.
  - ATT ve UMP akışı çocuk olarak işaretlenen kullanıcıda değişir. Değişikliği tasarla ve test et.
  - Play'de hedef kitlede 13 yaş altı seçiliyse Families kuralları ve sertifikalı reklam SDK'sı
    (belirli sürümleri) zorunluluğu devreye girer; bu kurallar yaşı bilinmeyen kullanıcıları
    da kapsar.
- **C:**
  - Apple Kids kategorisinde üçüncü taraf analytics ve reklam için ciddi kısıtlar var; ATT
    yasak; reklam varsa bağlamsal, insan incelemesinden geçmiş ve uygulama içinden şikâyet
    edilebilir olmalı. Mağaza metninde "for kids" ifadesi oyunu bu kurallara sokar.
  - Dış bağlantılar ve satın almalar ebeveyn kapısı arkasında olur.
  - Kişiselleştirilmiş reklam yok.
  - Bu sınıf monetizasyon modelini kökten değiştirir; Kapı 0'da kararı verilir.

## 3. Mevcut oyunlar için denetim
Bir oyunun sınıfı belirlenmemişse sınıflandırma ve SDK ayarlarının denetimi `chore/` branch'inde
yapılır. SDK ayarlarını değiştirmek bir oyuncu etkisi maddesidir (reklam geliri düşebilir), bu
yüzden uyarı şablonuyla sunulur.
