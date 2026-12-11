# Uyumluluk ve stüdyo standardı kontrolleri

Amaç: yasal, mağaza ve sektör kurallarından hiçbiri unutulmasın; sorun mağaza reddi, para
cezası ya da oyuncu şikâyeti olarak sonradan çıkmasın. Bu dosya bir kontrol listesidir, hukuki
görüş değildir. Kurallar sık değişir. **⏱ işaretli maddeleri her kullanımda güncel resmi
kaynaktan doğrula** ve kaynağı oyunun `docs/COMPLIANCE.md` dosyasına yaz.

## Nasıl kullanılır
- **Yeni oyun:** Kapı 0'da hangi bölümlerin geçerli olduğu belirlenir (kitle, platform, pazar,
  monetizasyon). Kapı 3'te bütün geçerli maddeler kapanmış olmalı.
- **Mevcut oyun:** İlk kez dokunulduğunda bir denetim yapılır ve `docs/COMPLIANCE.md` doldurulur
  (`templates/COMPLIANCE.md`). Her sürümden önce değişen alanlar yeniden kontrol edilir; tam
  denetim yılda bir yapılır.
- **Her madde için:** durum (✅ tamam / ⚠️ eksik / ❓ bilinmiyor / — geçerli değil), kanıt (dosya,
  ekran, link), sorumlu (Claude / Cemal) ve tarih.
- **Bulunan eksik** önem derecesiyle raporlanır:
  - 🔴 yayını durdurur
  - 🟠 sonraki sürümde düzelt
  - 🟡 iyileştirme

  Düzeltmesi kod ise sen yaparsın. Konsol, sözleşme, hukuk veya ödeme işiyse Cemal'e tam olarak
  ne yapacağını (hangi ekran, hangi alan) yazarsın.

## 1. Kişisel veri ve gizlilik (GDPR, KVKK, ABD eyalet yasaları)
- [ ] **Veri envanteri:** her SDK ve kendi kodumuz için hangi veri, hangi amaçla, kime gidiyor
      ve ne kadar saklanıyor. Tablo `docs/COMPLIANCE.md`'de durur. Gizlilik politikası, ASC
      gizlilik etiketleri ve Play Data safety bu tablodan üretilir ve birbiriyle uyuşur.
- [ ] **Hukuki dayanak ve onay:** AEA (AB + Norveç, İzlanda, Lihtenştayn), Birleşik Krallık ve
      İsviçre için Google sertifikalı CMP (UMP, IAB TCF v2.2) onay mesajı yayında; UMP'nin
      desteklediği ABD eyaletleri ⏱ için de. Reklam ve analitik onaydan önce başlamaz. Onay
      sonradan Ayarlar'dan değiştirilebilir ("Gizlilik seçenekleri" düğmesi).
- [ ] **AdMob gizlilik mesajları uygulamaya bağlı:** GDPR mesajı (ve ABD eyaletleri mesajı) bu
      uygulama için seçili ve yayında; "Do not consent" düğmesi bütün ülkelerde açık. Hesapta
      başka uygulamalar için mesaj olması yetmez; bağlı değilse UMP hata verir ve form hiç çıkmaz.
- [ ] **Google Consent Mode v2 (Firebase + AdMob):** `ad_storage`, `analytics_storage`,
      `ad_user_data`, `ad_personalization` varsayılanları Info.plist / AndroidManifest'te
      `false`; UMP sonucundan sonra Firebase'e aktarılıyor. Yoksa AEA'da ölçüm ve reklam
      gelirleri bozulur.
- [ ] **Analytics'te kişisel veri yok:** event parametrelerinde serbest metin, e-posta veya cihaz
      adı olmaz. Crash loglarına kişisel veri yazılmaz.
- [ ] **Saklama süresi:** Firebase Analytics veri saklama süresi bilinçli olarak seçilmiş ve
      politikada yazılı.
- [ ] **Veri sahibi hakları:** erişim ve silme talebinin nasıl yapılacağı (destek e-postası;
      analytics kimliğini sıfırlama veya silme yolu) politikada yazılı ve gerçekten uygulanabilir.
      Hesap varsa uygulama içinde hesap ve veri silme zorunlu (global kural).
- [ ] **Sağlayıcı sözleşmeleri:** Google (Ads ve Firebase veri işleme şartları), RevenueCat ve
      Unity veri işleme sözleşmeleri konsollarda kabul edilmiş.
- [ ] **KVKK ⏱:** Türkçe aydınlatma metni hazır. VERBİS muafiyeti (çalışan sayısı ve bilanço
      eşiği; ana faaliyet özel nitelikli veri değilse) teyit edildi; muafiyet diğer
      yükümlülükleri kaldırmaz. Yurt dışına **düzenli** aktarımda (Firebase, AdMob, Unity,
      RevenueCat) 1 Eylül 2024 değişikliğinden sonra açık rıza tek başına sürekli dayanak
      olamıyor; standart sözleşme imzalanırsa süresi içinde KVKK'ya bildirilir (5 iş günü ⏱).
      Uygulamada gri bir alan: risk stratejisine Cemal karar verir, gerekirse KVKK'cı hukukçuya
      danışılır.
- [ ] **ABD (CPRA vb.) ⏱:** "satma/paylaşma" itirazı için AdMob kısıtlı veri işleme (RDP) veya
      GPP ayarı.

## 2. Çocuklar
`kids-privacy.md` dosyasının tamamı. Kitle sınıfı yazılı bir ADR olmadan yayına çıkılmaz.

## 3. Apple App Store
- [ ] **Privacy manifest:** `PrivacyInfo.xcprivacy` var; required-reason API'leri (ör.
      UserDefaults, dosya zaman damgası, sistem açılış süresi) gerekçeleriyle bildirilmiş.
      `NSPrivacyTracking` yalnızca uygulamanın kendisi izleme yapıyorsa `true` ve
      `NSPrivacyTrackingDomains` doludur; aksi hâlde `false` ve boştur (çelişki yükleme hatası
      verir). Üçüncü taraf SDK'ların kendi manifest'leri ve imzaları güncel sürümlerde ⏱.
- [ ] **Xcode / iOS SDK minimum sürümü ⏱:** Apple'ın yıllık "şu SDK ile derlenmeli" son tarihi
      `docs/LIVEOPS.md` takviminde (tür `platform`).
- [ ] **App Privacy etiketleri** veri envanteriyle birebir uyuşuyor.
- [ ] **ATT (yalnızca izleme varsa):** IDFA veya uygulamalar arası izleme yoksa ATT istenmez
      ve `NSUserTrackingUsageDescription` eklenmez (çocuk sınıfı C'de yasak). Varsa metin dürüst
      ve yerelleştirilmiş, sıra UMP → ATT → SDK init (brain `topics/monetization.md`). UMP panelinde IDFA mesajı
      açıksa kodda ayrıca `requestTrackingAuthorization` çağrılmaz.
- [ ] **Yaş derecelendirmesi anketi** güncel soru setiyle ⏱ (Apple'ın yeni 13+/16+/18+
      kademeleri ve sonradan eklenen soruların son tarihleri) gerçeğe uygun dolduruldu; reklam
      içerik derecesi bununla uyumlu.
- [ ] **IAP (3.1.1):** fiyat, içerik ve süre açık; non-consumable veya abonelik varsa çalışan
      Restore var (consumable geri yüklenmez, ama satın alınan sanal para süre aşımına uğramaz);
      rastgele ödülde olasılık tablosu; ürün türü doğru; IAP inceleme ekran görüntüleri farklı.
- [ ] **Abonelik varsa (3.1.2):** ödeme ekranında ve mağaza açıklamasında fiyat, dönem,
      otomatik yenileme, Gizlilik ve Kullanım Şartları (EULA) bağlantıları. **Üçüncü taraf giriş
      eklenirse Sign in with Apple (4.8)** zorunlu.
- [ ] **AB Dijital Hizmetler Yasası (DSA) ⏱:** AB mağazalarında satış için tacir statüsü
      beyanı ve iletişim bilgisi (App Store ve Google Play'de ayrı ayrı, Play'in son tarihi ⏱).
      Bilgiler herkese açık olur; şahıs hesabında ev adresi görünmesin diye ticari adres
      değerlendirilir.
- [ ] `ITSAppUsesNonExemptEncryption`, cihaz ailesi ayarları, inceleme notları ve demo yolu
      (global kontrol listesi).
- [ ] Destek URL'si (mağazada) ve gizlilik politikası URL'si (mağazada ve uygulama içinde)
      çalışıyor ve aynı. Kullanım Şartları bağlantısı abonelikte zorunlu, diğer oyunlarda stüdyo
      standardı.
- [ ] **Kids kategorisi tuzağı:** ad, alt başlık veya açıklamada "çocuklar için / for kids"
      gibi ifadeler oyunu Kids kategorisi kurallarına sokar (`kids-privacy.md`).

## 4. Google Play (yayınlanıyorsa)
- [ ] **Data safety formu** veri envanteriyle uyuşuyor.
- [ ] **Hedef API seviyesi ⏱:** Play'in yıllık hedef SDK son tarihi takvimde
      (`docs/LIVEOPS.md`, tür `platform`).
- [ ] IARC yaş derecelendirmesi, reklam beyanı, hedef kitle beyanı, Families politikası.
- [ ] **Advertising ID:** Play Console'da reklam kimliği beyanı; reklamlı genel kitle
      oyununda `AD_ID` izni var, yalnızca çocuklara yönelik oyunda kaldırılmış.
- [ ] **Kapalı test (şahıs hesabı) ⏱:** yeni kişisel geliştirici hesaplarında ilk üretim
      yayınından önce asgari test kullanıcısı ve gün sayısıyla kapalı test şartı. Takvime erken
      koy, lansmanı haftalarca geciktirebilir.
- [ ] **16 KB sayfa boyutu ⏱:** native kütüphane (`.so`) içeren build'ler 16 KB hizalı (Capacitor
      eklentileri ve reklam SDK'larının sürümleri kontrol edilir).
- [ ] Hesap varsa web üzerinden hesap silme bağlantısı.
- [ ] **İmza anahtarı:** Play App Signing açık; upload key ve keystore şifreleri güvenli yerde
      yedekli. Upload key kaybında Play Console'dan sıfırlama istenebilir, ama gecikme yaratır.

## 5. Tüketici koruma ve monetizasyon
- [ ] **AB sanal para ilkeleri ⏱ (CPC Ağı ilkeleri ve ardından gelen koordineli denetimler):** sanal paranın gerçek para karşılığı
      anlaşılır; paketler parayı "artık" bırakıp tekrar satın almaya zorlamıyor; çocuklara
      doğrudan satın alma çağrısı yok.
- [ ] **Rastgele ödüllü ücretli içerik (loot box) ⏱:** Belçika'da kumar mevzuatı kapsamında
      fiilen yasak; Brezilya'da reşit olmayanlar için kısıt ve buna bağlı yaş derecelendirmesi
      etkisi; Güney Kore ve Çin'de olasılık açıklama zorunluluğu; Japonya'da kompu gacha yasağı;
      Hollanda ve AB'de tüketici koruma kuralları. Ücretli rastgele paket varsa pazar bazında
      karar ADR'ye yazılır. En güvenlisi: rastgele içeriği yalnızca kazanılan para birimiyle
      sunmak.
- [ ] **Karanlık desen yok** (`monetization.md`). Sahte aciliyet, gizli abonelik ve zor iptal,
      ABD (FTC) ve AB'de yaptırım konusu.
- [ ] Mağaza metninde "ücretsiz" ifadesi uygulama içi satın almalarla tutarlı; ödüllü reklamın
      vaat ettiği ödül gerçekten veriliyor.
- [ ] Fiyatlar mağazanın yerelleştirilmiş fiyatından okunuyor; koda gömülü `$` fiyatı
      gösterilmiyor.

## 6. Reklam
- [ ] `app-ads.txt` geliştirici sitesinde yayında ve AdMob'da doğrulanmış.
- [ ] Onay sinyalleri mediation ağlarına (Unity vb.) adaptörler üzerinden iletiliyor **ve** bu
      ağlar AdMob *Privacy & Messaging* panelinde hem GDPR hem ABD eyaletleri reklam ortağı
      listesinde. Yoksa o bölgelerde doluluk düşer.
- [ ] **SKAdNetwork (iOS):** Info.plist `SKAdNetworkItems` dizisinde AdMob, Unity ve bütün
      mediation ortaklarının güncel ID listesi var. Eksikse iOS eCPM ve doluluk düşer; SDK
      güncellemelerinde liste de güncellenir.
- [ ] Maksimum reklam içerik derecesi yaş derecelendirmesiyle uyumlu.
- [ ] Test reklamları yalnızca QA build'inde (global kural); kendi reklamına tıklama yok.
- [ ] Reklam birimlerinin ve ağların hangi pazarlarda aktif olduğu bilinçli seçilmiş.

## 7. Fikri mülkiyet ve lisanslar
- [ ] **Varlık lisans kaydı:** her görsel, ses, font ve 3D model için kaynak, lisans ve ticari
      kullanım izni `docs/COMPLIANCE.md`'de yazılı. AI ile üretilen varlıklarda aracın ticari
      kullanım şartları ve abonelik seviyesi de yazılır.
- [ ] **Açık kaynak atıfları:** MIT/BSD/Apache paketleri için uygulama içinde "Lisanslar"
      ekranı veya dosyası (otomatik üretilebilir).
- [ ] **İsim ve marka (risk değerlendirmesi) ⏱:** oyun adı için mağaza, EUIPO, USPTO ve
      TÜRKPATENT araması (sınıf 9 ve 41). Yasal ön şart değil; aynı sınıfta güçlü bir çakışma
      varsa isim değiştirmek lansmandan önce ucuzdur.
- [ ] Başka bir oyunun adı, karakteri, görseli veya seviyesi kullanılmıyor (kopya yok kuralı);
      mağaza metninde rakip adı geçmiyor.

## 8. Erişilebilirlik ve oyuncu sağlığı
- [ ] **Avrupa Erişilebilirlik Yasası (2025) ⏱:** oyunun kendisi doğrudan kapsamda değil; IAP
      akışları e-ticaret sayılabilir. 10 çalışandan az ve ≤ 2 milyon € ciro/bilançolu mikro
      işletmeler hizmet yükümlülüklerinden muaf; tek kişilik stüdyo eşiği aşana kadar ayrı ADR
      gerekmez. Muafiyet olsa bile aşağıdakiler stüdyo standardıdır.
- [ ] Renk tek başına bilgi taşımıyor (renk körü modu veya sembol), azaltılmış hareket, ses ve
      haptik ayrı ayrı kapatılabiliyor, menülerde VoiceOver etiketleri var, dinamik metinde
      taşma yok.
- [ ] **Işığa duyarlılık:** saniyede 3'ten fazla parlak flaş yok (WCAG 2.3.1). Yoğun efektler
      azaltılmış hareketle sakinleşiyor.

## 9. Güvenlik ve hile
- [ ] İstemcide gizli anahtar yok (global kural); public anahtarlar yalnızca public olanlar.
- [ ] Satın almalar sunucu veya RevenueCat ile doğrulanıyor; aynı işlem iki kez ödül vermiyor.
- [ ] Gerçek oyuncu sıralaması veya ödül varsa skor sunucuda doğrulanıyor, Firestore kuralları
      kapalı, App Check açık.
- [ ] Bağımlılık denetimi (`npm audit`, SDK güvenlik bültenleri) sürüm öncesinde yapılıyor.

## 10. İşletme ve operasyon
- [ ] ASC ve Play anlaşmaları, vergi ve banka formları güncel (Cemal).
- [ ] Destek e-postası çalışıyor ve uygulama içinden erişilebiliyor; yanıt sorumlusu belli.
- [ ] **Olay planı:** kritik bir hatada özelliği kapatma yolu (remote flag), hızlı düzeltme
      sürümü (expedited review) ve oyunculara telafi yolu biliniyor.
- [ ] Crash-free hedefi belirlenmiş (ör. %99,5 oturum) ve sürüm sonrası izleniyor.

## Bu dosyayı güncel tutmak
- Yılda bir (Ocak) ve büyük bir mağaza veya yasa değişikliğinde ⏱ maddeleri web'den doğrula,
  değişeni burada güncelle ve brain'deki ilgili `topics/*.md` dosyasına tarihli bir madde ekle.
- Apple ve Google'ın yaklaşan zorunlulukları aylık "bağımlılık ve SDK sağlığı" görevinde
  (`scheduled-tasks.md`) takip edilir.
