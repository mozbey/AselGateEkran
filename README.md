# AselGate Ekran

AselGate iGate (ESP32-C3, APRS iGate) ya da **AllStations** (Raspberry Pi + ses kartı + telsiz)
cihazının verilerini bir tablette ya da bilgisayarda gösteren Türkçe dokunmatik/masaüstü uygulaması.
Telsizden duyulan APRS istasyonlarını, pusulayı, gelen APRS mesajlarını, depremleri ve hava
durumunu tek ekranda sunar.

Cihazın yazılımı, devre şeması ve web arayüzü ayrı bir depoda:
[AselGate](https://github.com/mozbey/AselGate).

> Bu proje amatör telsiz (APRS) kullanıcıları içindir. APRS-IS'e ya da telsizden (RF) yayın
> yapmak için geçerli bir amatör telsiz belgesi ve çağrı işareti gerekir.

## İndirme

Hazır kurulum paketleri [**Sürümler (Releases)**](https://github.com/mozbey/AselGateEkran/releases/latest)
sayfasındadır. Python ya da başka bir şey kurmanız gerekmez.

| Paket | Açıklama |
|---|---|
| `AselGateEkran-Kurulum-1.1.0.exe` | **Windows kurulum programı** (64 bit, önerilen) |
| `AselGateEkran-windows.zip` | Windows, kurulumsuz (zip'i açıp çalıştırın) |
| `aselgate-ekran_1.1.0_i386.deb` | **Linux kurulum paketi** (Debian/Ubuntu/antiX, x86, 32 bit) |
| `aselgate-ekran-linux.zip` | Linux, diğer dağıtımlar (`install.sh` ile) |
| `SHA256SUMS.txt` | Paketlerin doğrulama özetleri |

## Lisans (açık kaynak değildir)

Uygulama **ücretsiz kullanılabilir, ancak açık kaynak değildir**: kaynak kodu yayımlanmamıştır.
İndirip kurabilir, istediğiniz kadar cihazda kullanabilirsiniz. Başkalarına tanıtırken ya da
dağıtırken **adı belirtmeniz** gerekir:

> AselGate Ekran - Murat ÖZ (TA2BI) - https://github.com/mozbey/AselGateEkran

Paketleri değiştirmeden ve `LICENSE` dosyasıyla birlikte ücretsiz paylaşabilirsiniz. Satmak,
değiştirmek, tersine mühendislik yapmak ve kaynak kodu yayımlamak yasaktır. Tam metin: [LICENSE](LICENSE).

## Özellikler

- **Pusula ekranı:** Duyulan istasyonları yön ve mesafeye göre gösterir. Mesafe halkaları, derece
  cetveli, seçili istasyona ibre. Kadran 15 dakikada bir kendi etrafında döner (açılışta bir kez).
- **İstasyonlar:** Duyulan çağrı işaretleri, son duyulma zamanı, kaç kez duyulduğu, doğrudan mı
  yoksa hangi digipeater ile geldiği. Her satırdaki ✉ düğmesi o istasyona mesaj sayfasını açar.
- **MESAJLAR:** Size gelen APRS mesajlarını saklar ve yanıtlanabilir. Mesaj gönderme (67 karakter),
  hazır mesajlar, giden mesajların durumu (✓✓ İletildi). Mesajlar bir kez alınır, tekrar eden
  kopyalar ekrana düşmez.
- **MIC-E durum seçici:** Kapalı (normal konum) ve Mic-E'nin 8 durumundan birini gönderir.
  **ACİL DURUM** seçilirse önce onay sorulur.
- **KONUM AT:** Konumu hemen gönderir.
- **KAPSAMA:** Kutupsal kapsama grafiği ve özet tablosu (AllStations'ta son 24 saat).
- **DEPREM:** Deprem paketlerini YM2UDM relay istasyonundan (RF) ya da Kandilli'nin resmi
  sitesinden (internet) okur. Yeni deprem için tam ekran uyarı verir; aynı deprem bir daha uyarmaz.
- **Hava durumu, GPS, pil ve sistem sağlığı** göstergeleri.
- **Cihaz bağlantısı:** Adres yazmadan bulma, elle adres girme ve AselGate'in kendi Wi-Fi ağına
  doğrudan bağlanma. Tablet IP'si de burada gösterilir.

### AllStations desteği

Adres `192.168.1.164:8088` ya da `allstations.local:8088` gibi 8088 portlu ise cihaz bir
**AllStations**'tır (Raspberry Pi + ses kartı + telsiz): ekranın sol üstünde "AllStations" yazar;
mesajlar, konum ve MIC-E durumları (ACİL DURUM dahil) telsizden (RF) yayınlanır. Ek olarak:

- **Balon ve ISS duyuruları:** Yeni bir radyosonde balonu alınınca ve ISS dijitalerinden paket
  duyulunca ekranda kart çıkar.
- **Adres yazmadan bulma:** AllStations ağa UDP ile kendi adresini yayınlar; tablet bunu dinler ve
  kayıtlı cihaz 15 sn yanıt vermiyorsa AllStations'a kendiliğinden bağlanır (DHCP adresi değişse
  de). **OTOMATİK BUL** önce bu yayını bekler, sonra ağ adlarını ve ağ taramasını (80 ve 8088
  portları) dener. Tablet ve AllStations aynı Wi-Fi ağında olmalıdır.

## Ekran görüntüleri

**Pusula:** Duyulan istasyonlar yön ve mesafeye göre gösterilir. Üstteki çubukta cihaz
durumu, uydu sayısı, pil ve ses düğmeleri, ortada son duyulan istasyon ve hava durumu yer alır.

![Pusula ekranı](ekran-goruntuleri/pusula.png)

**İstasyon listesi:** Duyulan çağrı işaretleri, mesafe, yön, kaç kez duyulduğu ve hangi digipeater
üzerinden geldiği (son yol sütunu). Örneğin YM2KDZ bu ekranda digipeater olarak görünür.

![İstasyon listesi](ekran-goruntuleri/liste.png)

**Depremler:** Kandilli ve YM2UDM RF relay'inden gelen son depremler, büyüklük, derinlik ve uzaklık.
Yeni deprem geldiğinde "YENİ" etiketi çıkar.

![Depremler ekranı](ekran-goruntuleri/deprem.png)

> Ekran görüntüleri 800x480 dokunmatik tabletten alınmıştır. Mesaj ekranı, içinde başkalarının
> özel mesajları olduğu için buraya eklenmemiştir.

## Gereksinimler

- **Cihaz:** ESP32-C3 tabanlı AselGate iGate (firmware 1.11.2 ve üzeri; kurulum ve firmware
  dosyaları [AselGate deposunda](https://github.com/mozbey/AselGate)) **ya da** AllStations.
- **Uygulama:** Hazır program, Python gerekmez. Windows ve Linux için ayrı paketler.

## Kurulum

### Windows 10/11 (64 bit): kurulum programı
1. [Sürümler](https://github.com/mozbey/AselGateEkran/releases/latest) sayfasından `AselGateEkran-Kurulum-1.1.0.exe` dosyasını indirin.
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

    wget https://github.com/mozbey/AselGateEkran/releases/download/v1.1.0/aselgate-ekran_1.1.0_i386.deb
    sudo apt install ./aselgate-ekran_1.1.0_i386.deb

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

## Dikkat edilecekler

- **Acil durum ve Mic-E yayını:** MIC-E ACİL DURUM, AselGate'te APRS-IS'e (internet), AllStations'ta
  telsizden (RF) gider ve kaldırılana kadar 2 dakikada bir yinelenir. Yanlışlıkla açmamak için onay
  ekranı vardır. Kapatmak için MIC-E seçicisinde "Kapalı" seçilmelidir.
- **Telsiz ve yayın:** AselGate'te telsiz vericisi yoktur, mesaj ve konum APRS-IS (internet)
  üzerinden gider. AllStations'ta ise telsizden yayın yapılır. Yayın yapmadan önce kendi çağrı
  işaretinizi ve lisans kurallarınızı kontrol edin.
- **Parolalar:** APRS-IS passcode'u, cihaz web arayüz şifresi ve Telegram token'ı gizli tutulmalıdır.
  Ayar dosyasını (`aselgate-ekran.json`) paylaşırken bu bilgileri çıkarın.
- **Ağ adresi değişebilir:** Tablet ve cihaz DHCP ile IP değiştirebilir; AllStations'ta tablet adresi
  kendisi takip eder. AselGate için modemde sabit IP (DHCP rezervasyonu) önerilir.
- **Kişisel metinler:** Açılış ekranında bir çağrı işareti ve web adresi yazar.
- **Donanım:** Uygulama dokunmatik ekran için tasarlandı, fare ile de kullanılabilir.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `LICENSE` | Kullanım lisansı (açık kaynak değil, ücretsiz kullanım, isim belirterek) |
| `aselgate-ekran.svg` | Uygulama simgesi |
| `install.sh` / `uninstall.sh` | Linux kurulum ve kaldırma |

Uygulamanın kaynak kodu bu depoda yer almaz; derlenmiş paketler sürüm sayfasında verilir.

## Sorun giderme

- **Uygulama açılmıyor (Linux):** Program 32 bit derlendiği için 64 bit sistemde
  `sudo apt install libc6-i386` çalıştırın.
- **"Yanıt yok" görünüyor:** Cihazın açık ve tabletle aynı Wi-Fi ağında olduğunu kontrol edin;
  **OTOMATİK BUL**'a dokunun (tarayıcıdan `http://<adres>/` ya da AllStations için
  `http://<adres>:8088/api/status` açılmalı).
- **Pencere kapanmıyor (Linux):** Uygulama pencere yöneticisi dışı bir pencere kullanır. Klavyede
  **Esc** tuşu uygulamayı kapatır.

## Telif

© 2026 Murat ÖZ (TA2BI). Tüm hakları saklıdır. Kullanım koşulları için [LICENSE](LICENSE).
