# Yol B: Mevcut oyun

## Başlangıç

1. `CLAUDE.md`, `docs/` ve `DECISIONS.md`/`LESSONS.md` okunur. Yoksa taşıma kuralı uygulanır
   (`docs.md`).
2. `git status`, mevcut branch, `git log --oneline -15` ve son sürüm tag'i kontrol edilir.
   Senin olmayan, commit'lenmemiş değişiklik varsa dokunma, sor.
3. `docs/LIVEOPS.md` → gecikmiş açık işler ve 45 gün içindeki hazırlık başlangıçları ile son tarihler oturum başında söylenir (14 gün içindekiler acil).
4. `Durum: canlı` ise `main`'e commit yok. Önce branch aç.

## İş türleri

| Tür | Branch | Ek kontrol |
|---|---|---|
| Hata/performans | `fix/…` | Hatayı yeniden üreten test önce yazılır. Performans işi ölçümle başlar ve ölçümle biter (brain `topics/ios-toolchain.md`'deki xctrace yöntemi) |
| Özellik | `feat/…` | Önce GDD'ye kısa bir bölüm; arkasında feature flag olur; analytics event'leri tanımlanır |
| İçerik/seviye | `content/…` | Çözücü ve zorluk doğrulaması; zorluk eğrisinde ani sıçrama olmaz |
| Ekonomi/monetizasyon | `feat/econ-…` | `monetization.md` kuralları, oyuncu etkisi kontrolü, çapraz aile incelemesi zorunlu |
| Live-ops etkinliği | `content/event-…` | `liveops.md`; tarihler remote config'ten gelir, saat dilimi testi yapılır |
| Sürüm hazırlığı | `release/x.y.z` | Sürüm ve build numarası artırılır, `docs/RELEASES.md` güncellenir, global yayın kontrol listesi uygulanır, `docs/COMPLIANCE.md`'de bu sürümde değişen alanlar (yeni SDK, yeni IAP, yeni pazar) yeniden kontrol edilir |
| Uyumluluk denetimi | `chore/compliance-…` | `compliance.md`; bulgular önem derecesiyle `docs/COMPLIANCE.md`'ye, kod düzeltmeleri ayrı PR'lara |
| Doküman taşıma | `chore/docs-…` | `docs.md` → Taşıma |

## Oyuncu etkisi kontrolü

Değişiklik aşağıdakilerden birine dokunuyorsa yönüne bak (Cemal'in kararı, 2026-12-06):
- **Oyuncu aleyhine veya belirsiz** (değer, ilerleme veya veri kaybı riski; nerf; daha fazla
  reklam; zorlaşma; yeni veri toplama): **kodlamadan önce** uyarı şablonu ver ve onay bekle.
- **Açıkça oyuncu lehine** (kolaylaşma, daha az reklam, ek ödül, hata düzeltmesi): onay
  beklenmez; uyarı şablonu PR'ın "Oyuncu etkisi" bölümüne yazılır. Gelir etkisi varsa o da
  yazılır.
- Emin değilsen aleyhine say.

Liste:

- Save formatı veya anahtarları, bulut kaydı, cihaz değiştirme.
- İlerleme: seviye sırası, seviyelerin silinmesi veya yeniden numaralanması, yıldız/puan hesabı.
- Ekonomi: ödül miktarları, fiyatlar, enerji ve süreler. Kaynakları azaltan her değişiklik
  bir nerf'tür.
- Satın alınmış değer: IAP içeriği, reklam kaldırma kapsamı, pass ödülleri.
- Zorluk: yayındaki seviyelerin değişmesi veya oyuncunun takıldığı noktaların kayması.
- Reklam sıklığı veya yeni bir reklam yerleşimi; mevcut bir monetizasyon anını (pinch point,
  teklif, ödüllü reklam fırsatı) kaldıran veya kaydıran oynanış değişikliği. Oyuncu lehine
  olsa bile gelir etkisi PR'da yazılır ve ölçüm event'i eklenir.
- Minimum iOS/Android sürümünü yükseltmek, büyük indirme boyutu artışı.
- Veri toplama: yeni analytics verisi, yeni SDK. SDK'nın yapılandırılmış hâliyle gerçekte
  ne topladığı ve kimle paylaştığı incelenir; gizlilik politikası, ASC gizlilik etiketleri ve
  (Android yayındaysa) Play Data safety gerekirse güncellenir, sonuç kaydedilir.
- Çocuk kitlesi ayarları (`kids-privacy.md`).

### Uyarı şablonu

```
⚠️ OYUNCU ETKİSİ UYARISI
Ne değişiyor: …
Kimler etkilenir: tüm oyuncular / seviye > N olanlar / ödeme yapanlar / yeni kurulumlar
Etki: ilerleme kaybı riski / ekonomik değer kaybı / zorluk artışı / …
Neden gerekli: …
Önlemler: migration + test, telafi hediyesi, feature flag ile kademeli açılış, eski save uyumu
Geri alma: remote config ile kapatılabilir mi, yoksa yeni sürüm mü gerekir?
Önerim: …
Onayın gerekiyor.
```

Kurallar:
- Satın alınmış değer asla azaltılmaz. Değişmesi gerekiyorsa eşit veya daha fazla değerle
  telafi edilir.
- Save migration'ları yalnızca ileriye doğru yazılır. Yayınlanmış her sürümün örnek save'i
  `tests/fixtures/saves/` altında durur ve her migration bu dosyalarla test edilir.
- Save formatı değişiyorsa "geri alma" da test edilir: yeni build ile yaz → flag'i kapat veya
  eski kodu çalıştır → save'i yeniden aç. Eski okuyucu yeni save'i açamıyorsa uyumlu okuyucu,
  geri yüklenebilir yedek veya ileri düzeltme planı yayından önce yazılır.
- Yayındaki seviyeler yerinde değiştirilmez; oyuncunun ilerlemesi korunacak şekilde sürümlenir.
- Riskli değişiklik feature flag arkasında açılır, mümkünse kademeli olarak (yüzdeyle).
  Flag'in kapalı varsayılanı eski davranıştır. Projede remote flag altyapısı yoksa koda gömülü
  bir config bayrağı kullanılır; bunun yalnızca yeni bir build ile geri alınabildiği PR'da
  açıkça yazılır.
- **Production remote config yayını ayrı bir canlı işlemdir.** Ödül, reklam sıklığı, fiyat
  veya etkinlik zamanını değiştiren bir config değeri kod olmadan da oyuncuyu etkiler. Değer,
  hedef kitle ve zaman için Cemal'in açık onayı alınır, önceki config saklanır, kademeli
  açılışta hangi sinyalde (crash, retention, şikâyet) kimin durduracağı yazılır.

## Branch ve PR akışı

1. `git switch main && git pull` → `git switch -c <tür>/<kısa-ad>`.
2. Küçük, mantıklı commit'ler.
3. Otomatik kontroller geçer (`quality-gates.md`). Anlamlı değişiklikte `external-agent` ile
   çapraz aile incelemesi yapılır.
4. Dokümanlar aynı branch'te güncellenir. Standart doküman seti henüz yoksa bu PR'da
   oluşturulmaz: PR'ın "Dokümanlar" bölümüne not düşülür ve taşıma ayrı bir `chore/docs-…`
   PR'ında yapılır. Sonra branch push edilir ve `gh pr create` ile
   skill'in `templates/PR.md` şablonuyla PR açılır. PR'da yerel doğrulama ile henüz
   çalışmamış uzak CI ayrı yazılır.
5. Merge ve tag Cemal istediğinde yapılır; mağaza gönderimi Cemal'in işi. PR açıldıktan sonra
   uygulamanın PR araçlarıyla durumu bağla. CI'ı kendin yoklama.
6. Bir PR tek bir iş türü taşır. Ekonomi değişikliği bir özellik PR'ının içine saklanmaz.
