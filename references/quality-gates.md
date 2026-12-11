# Kalite kapıları

İki katman var: senin çalıştırdığın otomatik kontroller ve Cemal'in cihazdaki kontrolleri.
Senin katmanın geçmeden Cemal'e cihaz testi verilmez.

## Otomatik katman (Claude)
Komutlar projenin `CLAUDE.md`'sindedir; yoksa bul ve ekle.
- [ ] Testler, lint/analyze ve production build geçiyor.
- [ ] Save migration testleri: `tests/fixtures/saves/` altındaki yayınlanmış her sürümün
      save'i yükleniyor ve ilerleme korunuyor.
- [ ] Seviye/içerik değiştiyse oyunun doğrulayıcısı geçiyor: bulmaca türünde çözücü bütün
      seviyeleri çözüyor; el yapımı veya aksiyon içerikte GDD'de tanımlı doğrulayıcı (yapı
      kontrolü, otomatik oynatma botu). Zorluk metrikleri hedef aralıkta.
- [ ] Ekonomi değiştiyse simülasyon çıktısı `docs/ECONOMY.md` ile uyuşuyor.
- [ ] Test/QA bayrakları release yapılandırmasında kapalı; release script'i bunu doğruluyor.
- [ ] UI değiştiyse simülatörde ekran görüntüsü alınıp bakıldı: küçük iPhone, büyük iPhone ve
      gerekiyorsa iPad/Duo; Android yayındaysa emülatörde de. Dinamik metin ve uzun yerelleştirmeler (Almanca) taşmıyor.
- [ ] Ekran görünmezken veya oyun durağanken çizim duruyor; boşta CPU'ya bakıldı.
- [ ] Zamanlayıcıyla ilerleyen otomatik akışlar (animasyon dizisi, otomatik oynatma) için:
      girdi kilidi, ekrandan çıkınca (lobi, ayarlar, arka plan) duraklama, yarıda kalan
      save'den devam etme, ücretli ve reklam giriş noktalarının kilitlenmesi ve sahte
      zamanlayıcıyla (`vi.useFakeTimers`) testi. Animasyon karelerine production build
      üzerinde bakılır; önizleme paneli ve dev modu yanıltıcı olabilir.
- [ ] Yeni analytics event'leri tanımlı şemaya uyuyor.
- [ ] Başlatma sırası logla doğrulandı: hiçbir reklam/analytics SDK'sı UMP ve ATT'den (ve çocuk
      kitlesi kararından) önce başlamıyor; ATT reddi, UMP hatası ve UMP cevapsızlığı
      senaryoları brain `topics/monetization.md`'deki davranışla uyuşuyor.
- [ ] Onay akışı değiştiyse cihazda AB testi: QA build'inde UMP `debugGeography: EEA` (test id =
      cihazın `identifierForVendor`'ı, build'e yazılmaz) ve açılışta onay sıfırlama ile kabul, ret,
      kısmi seçim ve Ayarlar'dan geri çekme senaryoları; her birinde Firebase'e giden onay, ATT
      ve SDK başlatma logdan doğrulanır. Ön koşul: AdMob'da mesaj **bu uygulamaya** bağlı ve
      yayında.
- [ ] IAP mantığı testleri: aynı işlemin tekrar teslimi (callback tekrarı, yeniden açılış)
      tek ödül veriyor; aynı işlem kimliği her yerde kullanılıyor (brain `topics/monetization.md`, RevenueCat
      notu); süresi dolmuş abonelik restore ile geri gelmiyor.
- [ ] Anlamlı değişiklikte `external-agent` ile çapraz aile incelemesi yapıldı.

Geçmeyen veya çalıştırılamayan kontrol açıkça yazılır.

## Cihaz katmanı (Cemal)
PR'da veya kapıda Cemal'e yalnızca **bu değişiklikle ilgili** maddeleri ver. Liste kısa ve
işaretlenebilir olsun:
- fps ve takılma (en eski desteklenen cihazda), 10 dakika oynadıktan sonra ısınma
- Temiz kurulumla FTUE: onay sırası (UMP → ATT, ana ekran görünür görünmez), tutorial, ilk
  reklam ne zaman çıkıyor
- Sesler ve müzik, haptik
- Satın alma, restore ve satın alma sonrası uygulamayı öldürüp açma (sandbox); ödüllü reklam
  akışı
- Arka plana alıp geri dönme, çağrı/kesinti, düşük pil modu
- Önceki sürümden güncelleme ile save'in korunması (App Store'daki sürüm kurulu cihazda)

Cihazda bulunan bir sorun, mümkünse otomatik bir teste çevrilir ve `LESSONS.md`'ye yazılır.
