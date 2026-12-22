# AselGate Ekran

AselGate iGate (ESP32-C3, APRS iGate) ya da **AllStations** (Raspberry Pi + ses kartı + telsiz)
cihazının verilerini bir tablette ya da bilgisayarda gösteren Türkçe dokunmatik/masaüstü uygulaması.
Telsizden duyulan APRS istasyonlarını, pusulayı, gelen APRS mesajlarını, depremleri ve hava
durumunu tek ekranda sunar.

Cihazın yazılımı, devre şeması ve web arayüzü ayrı bir depoda:
[AselGate](https://github.com/mozbey/AselGate).

> Bu proje amatör telsiz (APRS) kullanıcıları içindir. APRS-IS'e ya da telsizden (RF) yayın
> yapmak için geçerli bir amatör telsiz belgesi ve çağrı işareti gerekir.

## Son sürüm: 1.3.0 — yenilikler

- **Bülten sayfası (MESAJLAR > ▤ BÜLTEN):** Duyulan BLN bültenleri listede saklanır (son 200; 30 günden eskisi
  atılır). Satıra dokununca bülten tam ekran açılır; **✓ HEPSİ OKUNDU** ile okunmamışlar temizlenir.
- **ATLAS yayını (aprs.world):** MESAJLAR > ATLAS'tan yayın açılır (`OPEN <bölge>`, konum otomatik gider).
  Yayın boyunca her **5 dakikada bir otomatik `LOG ALL`** gider; **■ YAYINI BİTİR**'e basılmadıkça süre dolmadan
  `LEFT` ile kalan süre sorulur, ~5 dk kala **otomatik `MORE`** gönderilir (ATLAS: her MORE +30 dk, en çok 3 kez).
  Yayın sırasında uygulama yeniden başlarsa durum geri yüklenir.
- **Yayın kayıtları (◎ QSO):** ATLAS'ın CALLED / OK / LOGGED / OPEN / END cevapları listelenir (son 500).
  **⇪ AKTAR** ile CSV ve ADIF (`.adi`) olarak dışa aktarılır (USB belleğe de yazar).
- **Telefona bildirim:** ACİL DURUM, ATLAS çağrıları ve yeni bültenler [ntfy](https://ntfy.sh) ya da Telegram ile
  telefona gönderilebilir (ayar dosyasında `ntfy_url` veya `tg_token` + `tg_chat`).
- **Android uygulaması (sade istemci):** `AselGateEkran-1.3.0.apk` (aşağıya bakın).
- **⚠ HATA rozeti** ve kalıcı hata günlüğü; ayar dosyası yalnızca sahibine açık; uzun süre açık kalmaya karşı
  istasyon tablosu sınırı.
- Hata düzeltmeleri: çizim hatasında olay döngüsünün durması, kaydırma durumunun sürekli büyümesi, LAN taramasında
  şifrenin ağdaki cihazlara gitmesi, yarım yazılan ayar dosyası, GPS okuyucunun takılması ve diğerleri.

## Sürüm 1.2.0 — yenilikler

- **Telsizden yayın (AselGate firmware 1.16+):** Ekrandan gönderilen mesaj, konum ve ACİL DURUM
  AselGate üzerinden APRS-IS'e ve telsize (RF) gider. Üst çubukta **TX** rozeti (kuyrukta paket
  varsa sarı), BAĞLANTI ekranında telsizden yayın durumu (kuyruk, gönderilen, hata) görünür.
  İnternet yokken telsizden gitmeye devam eder.
- **ACİL düğmesi:** Eski 9 durumlu MIC-E seçicisi kaldırıldı; yerine tek **⚠ ACİL** düğmesi geldi.
  Basınca önce onay sorulur.
- **✓ OKUDUM ile onay (ack):** Gelen mesaj **OKUDUM**'a basınca ya da **CEVAPLA** ile cevaplanınca
  gönderene ack gider (telsizden de). Telsizin kendi çağrı işareti (örn. `TA2BI-2`) için
  `radio_call` ayarı vardır: o çağrıya yazılan mesajlar da onaylanır.
- **Numaralı mesajlar:** Giden mesajlar `{numara` ile gider; karşıdan gelen `ack` ile **✓✓ İletildi**,
  `rej` ile "Gönderilemedi" yazılır (AselGate firmware 1.16.2+).
- **GPS uydu gök haritası:** Üst çubuktaki GPS rozetine dokununca uydular azimut ve yüksekliğe göre
  çizilir (çözüme dahil olanlar dolu, olmayanlar boş, HDOP başlıkta). Veri tabletin USB GPS'inden
  ya da AselGate'in kendi GPS'inden alınır (AselGate firmware 1.16+).
- **Web arayüz şifresi desteği:** AselGate'e arayüz şifresi koyduysanız tablet bağlanamaz (HTTP 401);
  BAĞLANTI ekranındaki **🔑 KULLANICI ADI / ŞİFRE** düğmesiyle kendi bilgilerinizi girersiniz.
- **Lisans:** Uygulama artık **Apache-2.0** lisanslıdır (aşağıya bakın).

Önceki sürümlerin değişiklikleri için [Sürümler](https://github.com/mozbey/AselGateEkran/releases)
sayfasına bakın.

## İndirme

Hazır kurulum paketleri [**Sürümler (Releases)**](https://github.com/mozbey/AselGateEkran/releases/latest)
sayfasındadır. Python ya da başka bir şey kurmanız gerekmez.

| Paket | Açıklama |
|---|---|
| `AselGateEkran-Kurulum-1.3.0.exe` | **Windows kurulum programı** (64 bit, önerilen) |
| `AselGateEkran-windows.zip` | Windows, kurulumsuz (zip'i açıp çalıştırın) |
| `aselgate-ekran_1.3.0_i386.deb` | **Linux kurulum paketi** (Debian/Ubuntu/antiX, x86, 32 bit) |
| `aselgate-ekran-linux.zip` | Linux, diğer dağıtımlar (`install.sh` ile) |
| `AselGateEkran-1.3.0.apk` | **Android** (5.0+) — sade istemci, aşağıya bakın |
| `SHA256SUMS.txt` | Paketlerin doğrulama özetleri |

### Android uygulaması

Tablet/PC uygulaması Python/Tkinter ile yazılmıştır ve Android'de çalışmaz. Bu yüzden Android sürümü, aynı
AselGate / AllStations HTTP arayüzüne bağlanan **sade bir istemcidir** (WebView tabanlı). İçeriği: PUSULA (son duyulan
istasyon), LİSTE (istasyona dokununca pusulada sabitlenir), MESAJLAR (gelen/giden, mesaj gönderme, bültenler),
ATLAS (yayın aç/bitir, otomatik LOG ALL ve MORE, yayın kayıtları, CSV paylaşımı) ve AYARLAR (adres, kullanıcı adı/şifre).

- **Kurulum:** `AselGateEkran-1.3.0.apk` dosyasını telefona indirip açın; "bilinmeyen kaynaklardan yükleme"ye izin
  vermeniz gerekir. Telefon, AselGate/AllStations ile **aynı Wi-Fi ağında** olmalıdır; AYARLAR'dan adresi girin
  (AllStations için örn. `192.168.1.164:8088`).
- **Eksikleri:** harita/kapsama sayfaları, deprem-balon-ISS-ACİL uyarıları, sesler, ntfy/Telegram bildirimi ve
  cihaz otomatik bulma yoktur; ATLAS zamanlayıcıları yalnızca uygulama ekranda açıkken çalışır (Android arka planda
  durdurabilir). Pusula kuzey yukarıdır.
- Uygulama imzalıdır (kendi imzamız); Play Protect "tanınmayan uygulama" uyarısı verebilir.

![Android pusula](ekran-goruntuleri/android-pusula.png)
![Android liste](ekran-goruntuleri/android-liste.png)

> Android görüntüleri, arayüzün gerçek AllStations verisiyle masaüstü tarayıcıda çalıştırılmış halidir.

## Lisans (Apache-2.0)

Bu proje **Apache License, Version 2.0** ile lisanslanmıştır: ücretsiz kullanabilir, kopyalayabilir
ve dağıtabilirsiniz; lisans metni ve telif bildirimi (`LICENSE`, `NOTICE`) korunmalıdır. Yazılım
"olduğu gibi" sunulur, hiçbir garanti verilmez. Tam metin: [LICENSE](LICENSE).

Not: Lisans, yazılımın kullanımına ilişkindir; derlenmiş paketler sürüm sayfasında verilir, kaynak
kodu bu depoda yayımlanmamıştır.

## Özellikler

- **Pusula ekranı:** Duyulan istasyonları yön ve mesafeye göre gösterir. Mesafe halkaları, derece
  cetveli, seçili istasyona ibre. Kadran 15 dakikada bir kendi etrafında döner (açılışta bir kez).
- **İstasyonlar:** Duyulan çağrı işaretleri, son duyulma zamanı, kaç kez duyulduğu, doğrudan mı
  yoksa hangi digipeater ile geldiği. Her satırdaki ✉ düğmesi o istasyona mesaj sayfasını açar.
- **MESAJLAR:** Size gelen APRS mesajlarını saklar ve yanıtlanabilir. Mesaj gönderme (67 karakter),
  hazır mesajlar, giden mesajların durumu (✓✓ İletildi). Mesajlar bir kez alınır, tekrar eden
  kopyalar ekrana düşmez. **OKUDUM** onay (ack) gönderir.
- **⚠ ACİL:** Onaydan sonra ACİL DURUM yayını başlatır.
- **KONUM AT:** Konumu hemen gönderir.
- **BÜLTEN:** Duyulan BLN bültenlerini saklar, tam ekran gösterir.
- **ATLAS:** aprs.world yayın açma/bitirme, otomatik LOG ALL ve MORE, yayın kayıtları (CSV/ADIF dışa aktarma).
- **KAPSAMA:** Kutupsal kapsama grafiği ve özet tablosu (AllStations'ta son 24 saat).
- **DEPREM:** Deprem paketlerini YM2UDM relay istasyonundan (RF) ya da Kandilli'nin resmi
  sitesinden (internet) okur. Yeni deprem için tam ekran uyarı verir; aynı deprem bir daha uyarmaz.
- **GPS gök haritası:** Uyduların konumu, çözüme dahil olanlar ve HDOP.
- **Hava durumu, GPS, pil ve sistem sağlığı** göstergeleri.
- **Cihaz bağlantısı:** Adres yazmadan bulma, elle adres girme, kullanıcı adı/şifre girişi ve
  AselGate'in kendi Wi-Fi ağına doğrudan bağlanma. Tablet IP'si de burada gösterilir.

### AllStations desteği

Adres `192.168.1.164:8088` ya da `allstations.local:8088` gibi 8088 portlu ise cihaz bir
**AllStations**'tır (Raspberry Pi + ses kartı + telsiz): ekranın sol üstünde "AllStations" yazar;
mesajlar, konum ve ACİL DURUM telsizden (RF) yayınlanır. Ek olarak:

- **Balon ve ISS duyuruları:** Yeni bir radyosonde balonu alınınca ve ISS dijitalerinden paket
  duyulunca ekranda kart çıkar.
- **Adres yazmadan bulma:** AllStations ağa UDP ile kendi adresini yayınlar; tablet bunu dinler ve
  kayıtlı cihaz 15 sn yanıt vermiyorsa AllStations'a kendiliğinden bağlanır (DHCP adresi değişse
  de). **OTOMATİK BUL** önce bu yayını bekler, sonra ağ adlarını ve ağ taramasını (80 ve 8088
  portları) dener. Tablet ve AllStations aynı Wi-Fi ağında olmalıdır.

## Ekran görüntüleri

**Pusula:** Duyulan istasyonlar yön ve mesafeye göre gösterilir. Üstteki çubukta cihaz
durumu, pil ve ses düğmeleri, ortada seçili/son duyulan istasyon ve hava durumu yer alır.
Görüntüde istasyon YM2KDZ'dir.

![Pusula ekranı](ekran-goruntuleri/pusula.png)

**İstasyon listesi:** Duyulan çağrı işaretleri, mesafe, yön, kaç kez duyulduğu ve hangi digipeater
üzerinden geldiği (son yol sütunu). Her satırdaki ✉ düğmesi o istasyona mesaj sayfasını açar.

![İstasyon listesi](ekran-goruntuleri/liste.png)

**Mesajlar:** Gelen mesajlar, ▤ BÜLTEN (okunmamış sayısıyla), GİDEN, ACİL, KONUM AT, ATLAS ve YENİ düğmeleri.

![Mesajlar](ekran-goruntuleri/mesajlar.png)

**Bültenler:** Duyulan BLN bültenleri (okunmamışlar kehribar); ✓ HEPSİ OKUNDU ile temizlenir.

![Bülten listesi](ekran-goruntuleri/bulten-listesi.png)

Bir bültene dokununca tam ekran açılır:

![Bülten tam ekran](ekran-goruntuleri/bulten-tam-ekran.png)

**ATLAS yayını:** Durum şeridinde bölge, geçen süre, **kalan süre** ve bir sonraki otomatik LOG ALL; altında hazır
komutlar. ■ YAYINI BİTİR'e basılana dek süre otomatik MORE ile uzatılır.

![ATLAS yayını](ekran-goruntuleri/atlas.png)

**Yayın kayıtları:** ATLAS'ın CALLED / LOGGED / OPEN cevapları; ⇪ AKTAR ile CSV/ADIF.

![Yayın kayıtları](ekran-goruntuleri/yayin-kayitlari.png)

**Mesaj yazma:** Hedef çağrı işareti üstte, mesaj kutusu ve 67 karakter sayacı altında, ekran
klavyesi, HAZIR MESAJLAR ve GÖNDER düğmesi en altta.

![Mesaj yazma ekranı](ekran-goruntuleri/mesaj-yaz.png)

**Depremler:** Kandilli ve YM2UDM RF relay'inden gelen son depremler, büyüklük, derinlik ve uzaklık.

![Depremler ekranı](ekran-goruntuleri/deprem.png)

**Kapsama:** 10° sektör başına en uzak istasyon ve özet tablosu.

![Kapsama ekranı](ekran-goruntuleri/kapsama.png)

**GPS uyduları:** Uydular azimut ve yüksekliğe göre çizilir; çözüme dahil olanlar dolu, olmayanlar boş.

![GPS gök haritası](ekran-goruntuleri/gok-haritasi.png)

**Şifre girişi:** AselGate'e arayüz şifresi koyduysanız kullanıcı adı ve şifre bu ekrandan girilir.

![Kullanıcı adı ve şifre girişi](ekran-goruntuleri/sifre-girisi.png)

> Ekran görüntüleri 800x480 dokunmatik tabletten alınmıştır. Mesajlar ve bülten görüntüsünde yalnızca kendi
> test istasyonlarımızın mesajları ve herkese açık BLN bültenleri vardır.

## Gereksinimler

- **Cihaz:** ESP32-C3 tabanlı AselGate iGate **ya da** AllStations. AselGate için firmware
  **1.16.2 veya üzeri** önerilir: telsizden yayın, uydu gök haritası, numaralı mesaj ve ack bu
  sürümden itibaren çalışır (1.11.2'den itibaren temel özellikler çalışır). Firmware ve kurulum
  dosyaları [AselGate deposundadır](https://github.com/mozbey/AselGate).
- **Uygulama:** Hazır program, Python gerekmez. Windows ve Linux için ayrı paketler.

## Kurulum

### Windows 10/11 (64 bit): kurulum programı
1. [Sürümler](https://github.com/mozbey/AselGateEkran/releases/latest) sayfasından `AselGateEkran-Kurulum-1.2.0.exe` dosyasını indirin.
2. Çift tıklayın, dili seçin, lisansı kabul edin ve **Kur**'a basın. Yönetici hakkı gerekmez
   (kullanıcı klasörüne kurulur); isterseniz tüm kullanıcılar için kurmayı seçebilirsiniz.
3. Masaüstü kısayolu ve "Windows açılışında başlat" seçenekleri kurulum sırasında sorulur.
4. Kaldırmak için: Ayarlar → Uygulamalar → **AselGate Ekran** → Kaldır (ayarlarınız silinmez).

Windows "bilinmeyen yayıncı" (SmartScreen) uyarısı gösterirse **Ek bilgi → Yine de çalıştır**'ı seçin;
program imzasızdır. Kurulumsuz kullanım için `AselGateEkran-windows.zip` dosyasını açıp
`AselGateEkran.exe`'yi çalıştırmak da yeter.

Windows'ta Linux'a özgü özellikler (xrandr, dokunmatik kalibrasyon, `/dev` altındaki GPS) çalışmaz,
bu özellikler devre dışı kalır. Diğer özellikler çalışır.

### Linux, Debian / Ubuntu / antiX: `.deb` paketi
Program x86 işlemciler için 32 bit (i386) derlenmiştir (Raspberry Pi gibi ARM kartlarda çalışmaz).

    wget https://github.com/mozbey/AselGateEkran/releases/download/v1.2.0/aselgate-ekran_1.2.0_i386.deb
    sudo apt install ./aselgate-ekran_1.2.0_i386.deb

64 bit sistemlerde (çoğu bilgisayar) önce 32 bit desteğini açın:

    sudo dpkg --add-architecture i386 && sudo apt update

Sonra başlatın: uygulama menüsünde **AselGate Ekran** ya da terminalde `aselgate-ekran`.
Kaldırmak için: `sudo apt remove aselgate-ekran`.

### Linux, diğer dağıtımlar: zip paketi (kök yetkisi gerekmez)
1. `aselgate-ekran-linux.zip` dosyasını açın ve klasöre girin.
2. Kurun: `sh install.sh` (oturum açılışında otomatik başlatmak için `sh install.sh --autostart`)
3. Başlatın: `aselgate-ekran` ya da uygulama menüsünde "AselGate Ekran".
4. Kaldırmak için: `sh uninstall.sh`

## İlk ayar

Uygulama ilk açılışta cihazın adresini ister. AllStations ya da AselGate aynı ağdaysa **OTOMATİK
BUL** adresi kendisi bulur; elle girmek için **ADRESİ DEĞİŞTİR**'i kullanın (varsayılan
`192.168.1.163`). Ayarlar `~/.config/aselgate-ekran.json` dosyasında tutulur (Windows'ta
`C:\Users\<kullanıcı>\.config\`).

**Web arayüz şifresi:** AselGate'inize arayüz şifresi koyduysanız (kullanıcı adı varsayılan olarak
`admin`) uygulama "şifre gerekli" der ve BAĞLANTI ekranını kendiliğinden açar. **🔑 KULLANICI ADI /
ŞİFRE** düğmesine dokunup kendi bilgilerinizi yazın (büyük/küçük harf önemlidir; `Aa` tuşu harf
boyunu değiştirir). Şifre uygulamada gömülü değildir; yalnızca kendi bilgisayarınızdaki ayar
dosyasında (`ui_user`, `ui_pass`; düz metin) saklanır ve yalnızca yerel ağ adreslerine gönderilir,
internet isteklerine (hava durumu, deprem) eklenmez.

**Telsizin çağrı işareti:** Telsiz `TX:` paketlerini kendi EEPROM'daki çağrı işaretiyle yayınlar.
Bu çağrıya (örn. `TA2BI-2`) yazılan mesajların da OKUDUM'da onaylanması için ayar dosyasına
`"radio_call": "TA2BI-2"` yazın.

## Dikkat edilecekler

- **Acil durum yayını:** ACİL DURUM, AselGate'te APRS-IS'e ve telsizden yayın açıksa telsize,
  AllStations'ta telsize gider ve kaldırılana kadar 2 dakikada bir yinelenir. Yanlışlıkla açmamak
  için onay ekranı vardır. Telsizden yayında Mic-E biçimi taşınmaz; `[EMERGENCY]` konum ve durum
  paketi gider.
- **Telsizden yayın:** AselGate'te telsizden yayın ayarı açıksa mesaj, konum ve ack telsizden
  yayınlanır. Telsiz APRS ekranında olmalıdır ve paketler arasında en az 3 sn bırakılır (6 paketlik
  kuyruk). Yayın yapmadan önce kendi çağrı işaretinizi ve lisans kurallarınızı kontrol edin.
- **Parolalar:** APRS-IS passcode'u, cihaz web arayüz şifresi ve Telegram token'ı gizli tutulmalıdır.
  Ayar dosyasını (`aselgate-ekran.json`) paylaşırken `ui_pass` ve bu bilgileri çıkarın.
- **Ağ adresi değişebilir:** Tablet ve cihaz DHCP ile IP değiştirebilir; AllStations'ta tablet adresi
  kendisi takip eder. AselGate için modemde sabit IP (DHCP rezervasyonu) önerilir.
- **Kişisel metinler:** Açılış ekranında bir çağrı işareti ve web adresi yazar.
- **Donanım:** Uygulama dokunmatik ekran için tasarlandı, fare ile de kullanılabilir.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `LICENSE` | Apache License 2.0 |
| `NOTICE` | Telif ve lisans bildirimi |
| `aselgate-ekran.svg` | Uygulama simgesi |
| `install.sh` / `uninstall.sh` | Linux kurulum ve kaldırma |
| `ekran-goruntuleri/` | Bu sayfadaki ekran görüntüleri |

Uygulamanın kaynak kodu bu depoda yer almaz; derlenmiş paketler sürüm sayfasında verilir.

## Sorun giderme

- **Uygulama açılmıyor (Linux):** Program 32 bit derlendiği için 64 bit sistemde
  `sudo apt install libc6-i386` çalıştırın.
- **"Yanıt yok" görünüyor:** Cihazın açık ve tabletle aynı Wi-Fi ağında olduğunu kontrol edin;
  **OTOMATİK BUL**'a dokunun (tarayıcıdan `http://<adres>/` ya da AllStations için
  `http://<adres>:8088/api/status` açılmalı).
- **"Şifre gerekli" görünüyor:** AselGate'e arayüz şifresi konmuştur; BAĞLANTI ekranından
  **🔑 KULLANICI ADI / ŞİFRE** ile girin.
- **Pencere kapanmıyor (Linux):** Uygulama pencere yöneticisi dışı bir pencere kullanır. Klavyede
  **Esc** tuşu uygulamayı kapatır.

## Telif

Copyright 2026 Murat ÖZ (TA2BI). [Apache License, Version 2.0](LICENSE) kapsamında lisanslanmıştır.
