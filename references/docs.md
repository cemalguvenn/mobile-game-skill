# Doküman sistemi

## Standart set

| Dosya | Ne tutar | Nasıl yazılır |
|---|---|---|
| `CLAUDE.md` | Durum (canlı/prototip), komutlar, mimari özeti, proje kuralları, zamanlanmış görevler, doküman dizini | Kısa tutulur; içerik dokümanlara yazılır. Mevcut proje kuralları korunur |
| `docs/GDD.md` | Yaşayan oyun tasarımı: pitch, döngüler, kitle, mekanikler, içerik planı, ilkeler | Güncel durumu anlatır. Eski hâli git geçmişinde kalır |
| `docs/ECONOMY.md` | Para birimleri, kaynak ve harcama tablosu, fiyatlar, reklam tavanları, simülasyon sonuçları | Rakamlar koddaki config ile birebir aynı olur |
| `docs/LIVEOPS.md` | Takvim: etkinlikler, sezonlar, featuring, son tarihler; sürüm yol haritası | Tarihler mutlak yazılır. Geçmiş satırlar arşiv bölümüne taşınır |
| `docs/RELEASES.md` | Sürüm notları (oyuncuya giden ve teknik), yayın kuralları | Her sürümde yeni bir bölüm |
| `docs/COMPLIANCE.md` | Uyumluluk durumu, veri envanteri, varlık ve lisans kaydı, açık eksikler | Denetimde doldurulur; her sürümde değişen alanlar güncellenir |
| `DECISIONS.md` | Kararlar (ADR-lite) ve Go/No-Go kayıtları | Yalnızca ekleme yapılır |
| `LESSONS.md` | Bu projeye özel dersler | Tarihli, kısa, güncel tutulur |

Diğer dokümanlar (`AUDIO.md`, `STORE.md`, briefler) gerektiğinde `docs/` altına açılabilir ve
`CLAUDE.md` dizinine eklenir. Plan veya rapor türü geçici dokümanlar (`v1.3_plan.md`) iş
bitince özü GDD, DECISIONS veya RELEASES'e aktarılır. Silmeden önce Cemal'e sorulur (global
kural).

## DECISIONS.md

- Hangi kararlar yazılır: stack, mimari, veri modeli, ekonomi, monetizasyon, oyuncu etkisi
  onayları, Go/No-Go kapıları, bilerek yapılmayan şeyler.
- Kayıtlar silinmez, düzenlenmez. Değişen bir karar için yeni kayıt açılır; eski kayda yalnızca
  `Durum: superseded by ADR-0NN` satırı eklenir.
- Biçim için `templates/DECISIONS.md` dosyasına bak. Kayıt kısa olur; gerekçe 3–6 satırı
  geçmez.

## LESSONS.md: hangi ders nereye yazılır

- Yalnızca bu oyunu ilgilendiren ders → projenin `LESSONS.md` dosyası.
- Başka projelerde de işe yarayacak ders (araç tuzağı, Apple süreci, SDK davranışı, makine) →
  brain'deki ilgili `topics/*.md` dosyası (`/Volumes/Depo/Developer/brain/topics/`), biçim ve
  yetki `topics/brain-maintenance.md` kurallarıyla (Claude yazar; Codex/agy yalnızca `inbox/`).
  Önce aynı konudaki madde aranır, varsa güncellenir. Projeye yalnızca tek satırlık bir referans
  konur. `~/.claude/LESSONS.md` taşındı; oraya yazılmaz.
- Claude hafızası, oturumlar arası çalışma bağlamı içindir. Repoda yazılı olanı tekrar etmez.
- Ders, bulunduğu oturumda yazılır. Eskiyen ders güncellenir veya silinir.

## Taşıma (mevcut oyunlar)

Yavaş ve kademeli yapılır. Bir oyunda ilk kez iş yapılırken:

1. Eksik standart dokümanları eski dokümanları okuyarak oluştur. Her yeni dosyanın başına
   `Kaynaklar: PHASE1.md, docs/ECONOMY.md (eski) …` satırını ekle.
2. Canlı oyunda bütün bunlar `chore/docs-…` branch'inde yapılır; `Durum:` satırı da ilk kez
   burada eklenir. Eski dosyalara dokunma, silme. Yalnızca `CLAUDE.md` dizininde yeni dokümanı birincil kaynak
   olarak göster, eskileri "arşiv, yeni bilgi yazılmaz" başlığı altına al.
3. Yeni bilgi yalnızca yeni dokümanlara yazılır.
4. Bir eski dosyanın bütün içeriği yeni dokümanlara aktarıldıysa silinebilir. Silmeden önce
   Cemal'e listeyle sor, ardından ayrı bir `chore/docs-cleanup` PR'ı aç.
5. Taşıma işi kendi branch'inde yapılır (`chore/docs-…`); özellik PR'larına karıştırılmaz.
