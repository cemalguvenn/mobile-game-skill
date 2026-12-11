# Yol A: Yeni oyun

## A1. Konsept soru-cevap turları

Kurallar:
- Önce proje klasörünü aç: `/Volumes/Depo/Developer/<oyun-adı>`, `git init`, `CLAUDE.md`'ye
  `Durum: prototip`. Mevcut bir oyunun reposuna yazılmaz. Cemal açıkça başka bir boş klasör
  verdiyse (ör. bir test klasörü) orada kalınır ve bu `CLAUDE.md`'ye not edilir.
- Kapı 0 onaylanınca brain'e proje kaydı açılır: `projects/<oyun>.md` ve `projects/INDEX.md`
  satırı (`topics/brain-maintenance.md` kurallarıyla). Test ve deneme klasörleri için açılmaz.
- Turlar sırayla gelir. Bir turda en fazla 5 soru sorulur. Seçenekli sorularda
  `AskUserQuestion` kullan ve önerdiğin seçeneği ilk sıraya, "(Önerilen)" etiketiyle koy.
- Cemal'in cevabı kısa olabilir. Boşlukları sen doldur, varsayımını açıkça yaz ve bir sonraki
  turda onaylat.
- Her turun sonunda `docs/GDD.md`'nin ilgili bölümünü yaz veya güncelle. Cevaplar sohbette
  kalmasın.
- Referans oyun verilirse mekaniğini analiz et (döngü, ekonomi, monetizasyon). Pazar
  verisi gerekiyorsa web'den güncel bilgi al. Kopya üretme.

### Tur 1: Fikir ve fantezi
- Tek cümlelik pitch: oyuncu ne yapar ve neden keyif alır?
- Temel fiil: dokun, sürükle, birleştir, sırala, nişan al...
- Tema ve fantezi: oyuncu kendini ne olarak hisseder?
- Ayırt edici kanca: aynı türdeki 10 oyundan farkı ne?
- Referans oyunlar: ne alınır, ne bilerek alınmaz?

### Tur 2: Oyuncu ve oturum
- **Hedef yaş ve kitle.** Bu soru atlanmaz; COPPA ve reklam ayarlarını belirler
  (`kids-privacy.md`). Tema çocuklara çekici geliyorsa bunu açıkça işaretle.
- Platform: yalnızca iPhone mu, iPad, Android?
- Oturum uzunluğu ve günde kaç oturum.
- Oynama bağlamı: tek el ve dikey ekran mı, offline mı, sesli mi sessiz mi?
- Pazar ve diller.

### Tur 3: Çekirdek döngü ve ilerleme
- Anlık döngü (5–30 sn), oturum döngüsü (3–10 dk) ve meta döngü (günler/haftalar).
- Kayıp durumu var mı, varsa cezası ne?
- Seviye yapısı: el yapımı mı, prosedürel mi, karışık mı? Açılışta kaç seviye olacak ve
  sonradan nasıl üretilecek? Prosedürel üretim varsa çözücü ve zorluk ölçütü baştan tasarlanır.
- Zorluk eğrisi: rahat bir akış mı, testere dişi bir eğri mi?
- Yeni mekaniklerin hangi seviyelerde açılacağı.

### Tur 4: Ekonomi ve monetizasyon
`monetization.md` kurallarıyla:
- Para birimleri, kaynaklar ve harcama noktaları.
- Model: reklam, IAP, hibrit veya abonelik/pass.
- Reklam yerleşimleri ve sıklık tavanları.
- IAP vitrini: reklam kaldırma, başlangıç paketi, pass.

### Tur 5: Görsel ve ses kimliği
- Sanat yönü ve üretim yolu: kodla çizim, AI görsel (`external-agent`), satın alınan paket.
- Ses: kaynaklar Kenney CC0 ve Sonniss gibi paketler. Seçimi Cemal yapar.
- "Juice" hedefleri: dokunma geri bildirimi, haptik, parçacık, ekran sarsıntısı. Erişilebilirlik
  için "azaltılmış hareket" seçeneği olsun.

### Tur 6: Yayın ve canlı operasyon
- Açılış pazarları ve soft launch olup olmayacağı.
- Analytics hedefleri: hangi KPI'lar ve hangi event'ler (`monetization.md` → Ölçüm).
- Live-ops ritmi: haftalık veya aylık içerik, sezonluk etkinlikler.
- Featuring hedefi var mı? Varsa takvim baştan kurulur (`liveops.md`).

Turlar bitince `compliance.md`'ye göre hangi bölümlerin geçerli olduğunu çıkar ve
`docs/COMPLIANCE.md`'yi şablondan aç (kitle, pazar, monetizasyon modeli bunları belirler;
örneğin ücretli rastgele paket loot box kurallarını, AB satışı DSA'yı getirir). Sonra GDD'nin
özetini ver ve **Kapı 0'ı** iste.

## A2. Stack kararı

Global kural geçerli: önerini gerekçesiyle sun, kararı Cemal verir. Karar `DECISIONS.md`'ye
sıradaki boş ADR numarasıyla yazılır (kitle kararı genelde daha önce alınmış olur) ve GDD'deki
Stack satırı o numaraya bağlanır. Tablodaki bilgileri karar anında güncel sürümlerle doğrula.

| Seçenek | Güçlü yanı | Zayıf yanı | Uygun tür |
|---|---|---|---|
| Vite + TS + Canvas 2D/Pixi + Capacitor | Ekibin en çok deneyimi var (Neko Belt, Last Broadcast, Axia Sort), Claude ile en hızlı iterasyon, web'den promo ve demo, Capacitor reklam/IAP eklentileri | WKWebView GPU süreci sürekli hareket eden canvas'ta ısınma yapıyor (brain `topics/ios-toolchain.md`, Performans). Ses tuzakları (`.m4a` fetch). Ağır parçacık ve fizik zor | Bulmaca, sıralama, merge, idle, UI ağırlıklı ve çoğu zaman durağan ekranlı oyunlar |
| Flutter + Flame | Impeller ile native çizim, güçlü UI, Flutter deneyimi var, `flutter-*` skill'leri | Oyun araçları ve ekosistemi motorlardan zayıf | UI ağırlıklı 2D oyunlar, kart ve bulmaca |
| SwiftUI + SpriteKit | En iyi iOS performansı, ısı ve pil, küçük binary | Yalnızca Apple platformları; Android kapısı kapanır | Yalnızca iOS hedefli, akıcılığı kritik 2D oyunlar |
| Godot 4 | Gerçek motor: fizik, 2D/3D, sahne sistemi. Metin tabanlı sahneler Claude'a uygun | Reklam/IAP eklentileri olgun değil, yeni öğrenme maliyeti | Fizik veya aksiyon ağırlıklı, 3D'ye yakın oyunlar |
| Unity | Reklam mediasyonu (LevelPlay/MAX) ve 3D'de endüstri standardı | Ağır, editör merkezli; Claude ile verim düşük, lisans maliyeti | 3D veya hiper-casual, reklam mediasyonu kritik oyunlar |

Kriterler: tür ihtiyacı (fizik, 3D, parçacık), sürekli animasyon ve ısı bütçesi, platformlar,
reklam ve IAP SDK olgunluğu, Claude ile iterasyon hızı (kod ve metin tabanlı varlıklar), ekip
deneyimi.

## A3. Production iskeleti

Oynanış kodundan önce kurulur. Her madde iskeletin bir parçasıdır:

- [ ] `CLAUDE.md`: `Durum: prototip`, test/lint/build komutları, doküman dizini.
- [ ] Doküman seti şablonlardan (`templates/`) oluşturuldu.
- [ ] **Sürümlü save** (`schemaVersion`), sıralı migration fonksiyonları, bozuk save'e karşı
      yedekli yükleme ve testler.
- [ ] **Analytics sarmalayıcısı:** tipli event şeması; oyun kodu SDK'yı doğrudan çağırmaz.
- [ ] **Remote config ve feature flag:** güvenli varsayılanlar koda gömülü olsun; ağ yokken
      oyun aynı çalışsın.
- [ ] **Reklam ve IAP soyutlaması:** arayüz arkasında olsun ve test modu bayrağı taşısın. Release
      build'i test bayrağı açıkken başarısız olmalı (global kural).
- [ ] **Onay akışı:** UMP → ATT → SDK init sırası (brain `topics/monetization.md`). Çocuk kitlesi ayarları
      buraya bağlanır (`kids-privacy.md`).
- [ ] **Hata yakalama:** global hata yakalayıcı ve açılışta billing hatasının yakalanması.
- [ ] **i18n:** ilk günden; koda gömülü metin olmaz.
- [ ] **Yaşam döngüsü:** arka plana geçince duraklat, ses oturumu, ekran görünmezken
      çizimi durdur, gerekmedikçe çizme.
- [ ] **Deterministik RNG:** tohumlu üretim; seviye ve playtest tekrar üretilebilir olsun.
- [ ] **Test altyapısı:** mantık birim testleri; prosedürel içerik varsa çözücü ve doğrulayıcı.

## Go/No-Go kapıları

Kapıya gelince dur. `DECISIONS.md`'ye kapı kaydı açacak bir öneri yaz, sonra Cemal'in kararını
iste: **Go**, **İterasyon** (değişiklik listesiyle) veya **No-go**.

- **Kapı 0 — Konsept:** GDD v1 tamam. Pitch, döngüler, kitle, monetizasyon taslağı ve riskler
  yazılı.
- **Kapı 1 — Eğlence:** Çekirdek döngü cihazda oynanabilir. Production kalitesinde 10–15
  seviye veya 10 dakikalık içerik hazır. Cemal'e playtest soruları ver:
  - İlk 30 saniyede ne yapacağı anlaşılıyor mu?
  - "Bir tane daha" hissi var mı?
  - En sıkıcı an neresi?
  - Hangi an tatmin edici?
  - Oyunu kapatma isteği nerede geliyor?

  No-go çıkarsa karar kaydedilir; repoyu arşivlemek veya uzak repoda durumunu değiştirmek
  için ayrıca onay alınır. Neden yürümediği `LESSONS.md`'ye, projeler arası bir ders
  varsa brain'deki ilgili `topics/*.md` dosyasına yazılır.
- **Kapı 2 — İlk saat:** FTUE, ilk saatin içeriği, ilerleme ve ekonomi hazır; monetizasyon
  test modunda bağlı. Cemal FTUE'yi temiz kurulumla değerlendirir.
- **Kapı 3 — Yayın adayı:** `quality-gates.md` geçti, mağaza varlıkları ve gizlilik politikası
  hazır, COPPA kararı uygulandı, `docs/COMPLIANCE.md`'de geçerli bütün maddeler ✅ ve 🔴 yok,
  App Review notları yazıldı. Bu aşamada global "App Store yayın
  kontrol listesi" geçerli.
