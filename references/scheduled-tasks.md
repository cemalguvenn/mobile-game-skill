# Zamanlanmış görevler

Zamanlanmış bir görevi Cemal'in onayıyla kur. Kurmadan önce şunları söyle: ne yapacağı, ne
sıklıkla çalışacağı, nerede çalışacağı, neye dokunacağı ve tahmini maliyeti.

## Nerede çalışır?
| Araç | Erişim | Ne zaman |
|---|---|---|
| Yerel zamanlanmış görev (`mcp__scheduled-tasks__*`, masaüstü uygulaması) | Mac'teki repolar (`/Volumes/Depo`), simülatör, yerel araçlar. Mac açık olmalı | Build, simülatör veya yerel veri gerekiyorsa |
| Cloud (`schedule` skill'i) | Yalnızca GitHub reposu; Mac'e ve simülatöre erişmez | Saf kod ve veri üretimi, PR açmak, Mac kapalıyken çalışacak işler |
| `/loop` | Yalnızca açık oturum | Kısa süreli tekrarlar |

Not: 16 GB RAM var; ağır build'ler paralel çalışmaz. Yerel görevleri aynı saate koyma.

## Kesin kurallar (gözetimsiz işler)
- Görev prompt'u kendi başına anlaşılır olur: repo yolu, branch adı kalıbı, doğrulama komutları,
  çıktı dosyası. Bu oturumun bağlamına güvenmez.
- Çalıştırma idempotent olur: aynı işi iki kez yapmaz, önceki çalıştırmanın branch'ini
  veya PR'ını kontrol eder.
- `main`'e dokunmaz, merge etmez, yayınlamaz, production config değiştirmez, para harcamaz.
  Bildirim yalnızca kurulumda Cemal'in onayladığı kanala (zamanlanmış görev sonucu, push
  bildirimi) gider; başka kimseye mesaj gönderilmez.
- Yazan görevler ayrı bir checkout'ta çalışır (git worktree). Önceki çalıştırma hâlâ
  sürüyorsa yeni çalıştırma atlanır.
- Her çalıştırmada bir üst sınır vardır: N seviye, M dakika veya bir maliyet tavanı.
- Bir doğrulama başarısız olursa durur ve raporlar. "Düzeltip devam etme" döngüsüne girmez.
- Çıktı göreve göre tanımlanır: yazan görev raporunu kendi branch'ine ve PR açıklamasına
  yazar; yalnızca okuyan görev sonucunu zamanlanmış görev çıktısı ve bildirim olarak verir.
  Bildirim kısa olur.

## Kullanım örnekleri

### 1. Seviye partisi üretimi (yüksek seviyeli oyunlar)
- Haftalık, `content/levels-<aralık>` branch'inde çalışır.
- Yalnızca onaylı aralıkta **yeni** seviye kimlikleri ekler. Yayınlanmış katalogla
  karşılaştırır; mevcut bir kimliği, sırayı, ödülü veya zorluğu değiştirecekse durur ve
  Cemal'e sorar. Kurulum onayı oyuncu etkisi onayı yerine geçmez.
- Üretici → çözücü → zorluk metrikleri → yineleme kontrolü (benzer seviyeler) → eğri kontrolü.
- Kabul edilenler eklenir; reddedilenler ve nedenleri raporlanır.
- PR'da ekler: zorluk eğrisi tablosu ve örnek seviyelerin ekran görüntüleri (yerel görevde).
- Kabul kriterleri `docs/GDD.md` → İçerik bölümünde tanımlıdır. Tanımlı değilse görev kurulmaz.

### 2. Live-ops takvim kontrolü
- Haftalık (Pazartesi sabahı), yalnızca okur. Tek bir görev, kurulumda listelenen oyun
  repolarının `docs/LIVEOPS.md` dosyalarını tarar.
- Gecikmiş açık işleri ve 45 gün içindeki hazırlık başlangıçları ile son tarihleri raporlar;
  14 gün içindekileri "acil" olarak işaretler.
- Bildirimi Cemal'e gönderir. Kod değiştirmez.

### 3. Bağımlılık ve SDK sağlığı
- Aylık. Reklam/IAP SDK'larının, Capacitor/Flutter'ın ve Xcode SDK gereksinimlerinin yeni
  sürümlerini ve Apple'ın yaklaşan zorunluluklarını (ör. yeni SDK veya ekran görüntüsü
  gereksinimi) kontrol eder.
- Güncelleme önerisini rapor olarak yazar. Güncellemeyi kendisi yapmaz.

Kurulan görevler oyunun `CLAUDE.md`'sinde listelenir: ad, sıklık, nerede çalıştığı, ne yaptığı.
