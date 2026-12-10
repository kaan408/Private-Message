<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=220&section=header&text=VICE%20COMMS&fontSize=65&fontColor=ffffff&animation=fadeIn&desc=LEONIDA%20%2F%2F%205-DIGIT%20P2P&descAlignY=75" alt="VICE COMMS" width="100%" />

### CONNECT. COMMUNICATE. DISCONNECT.

**Beş hane. İki kullanıcı. Tek bağlantı.**

GTA VI atmosferinden ilham alan, tarayıcı tabanlı, gerçek zamanlı P2P mesajlaşma deneyimi.

![WebRTC](https://img.shields.io/badge/WebRTC-P2P-00f0ff?style=for-the-badge&logo=webrtc&logoColor=black)
![PeerJS](https://img.shields.io/badge/PeerJS-1.5.4-ff2a85?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Compatible-7000ff?style=for-the-badge&logo=github)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Language](https://img.shields.io/badge/Language-Türkçe-ff2a85?style=flat-square)

[Proje hakkında](#-proje-hakkında) • [Özellikler](#-özellikler) • [Kurulum](#-kurulum) • [Güvenlik](#-güvenlik-ve-gizlilik) • [Roadmap](#-roadmap)

</div>

---

## 🌴 Proje hakkında

**VICE COMMS**, kullanıcıların hesap oluşturmadan, beş haneli bir oda kodu aracılığıyla bire bir mesajlaşmasını sağlayan hafif bir web uygulamasıdır. Neon renkler, gün batımı geçişleri ve retro tarama çizgileriyle Leonida atmosferini modern bir iletişim arayüzüne taşır.

Uygulamanın tamamı tek bir `index.html` dosyasında bulunur. Özel bir uygulama sunucusu, veritabanı veya paket derleme süreci gerektirmez. Bağlantı kurulumu için PeerJS sinyalleşme altyapısından yararlanır.

## ⚡ Özellikler

| Özellik | Açıklama |
| :--- | :--- |
| 🔢 **5 haneli oda kodu** | 10000–99999 aralığında rastgele oluşturulan bağlantı kimliği. |
| 💬 **Anlık mesajlaşma** | WebRTC DataChannel üzerinden çift yönlü metin aktarımı. |
| 👤 **Hesapsız erişim** | Kayıt, giriş veya profil oluşturma zorunluluğu yok. |
| 🔐 **Aktarım şifrelemesi** | WebRTC'nin yerleşik DTLS şifrelemesi. |
| 🕒 **Mesaj zamanları** | Türkçe saat biçimiyle yerel zaman damgaları. |
| 🌆 **Neon arayüz** | Pembe, turkuaz ve mor renk paleti; retro görsel efektler. |
| 📱 **Esnek yerleşim** | Farklı ekran genişliklerine uyum hedefleyen CSS düzeni. |
| 🧹 **Geçici sohbet** | Uygulamada kalıcı mesaj geçmişi veya veritabanı yok. |
| 🛡️ **HTML kaçış işlemi** | Gelen metinlerde HTML özel karakterlerinin dönüştürülmesi. |
| 🚀 **Statik dağıtım** | GitHub Pages üzerinde yayınlanabilir. |

## 📡 Nasıl çalışır?

```mermaid
sequenceDiagram
    participant H as Oda sahibi
    participant S as PeerJS sinyalleşme
    participant G as Misafir
    H->>S: 5 haneli Peer ID kaydı
    G->>S: Oda koduyla bağlantı isteği
    S-->>H: Bağlantı bilgileri
    S-->>G: Bağlantı bilgileri
    H<<->>G: WebRTC DataChannel / DTLS
    H->>G: Mesaj
    G->>H: Yanıt
```

PeerJS, bağlantının kurulması için sinyalleşmeyi yönetir. Mesajlar WebRTC veri kanalı üzerinden aktarılır; ağ koşullarına bağlı olarak bağlantı bir TURN aktarıcısına ihtiyaç duyabilir.

## 🎮 Kullanım

| Oda sahibi — HOST | Misafir — GUEST |
| :--- | :--- |
| 1. **ODA OLUŞTUR** butonuna bas. | 1. **ODAYA KATIL** butonuna bas. |
| 2. Odanın hazır olmasını bekle. | 2. Arkadaşından aldığın kodu gir. |
| 3. Beş haneli kodu arkadaşına ilet. | 3. **SOHBETE BAĞLAN** butonuna bas. |
| 4. Bağlantının kurulmasını bekle. | 4. Mesajlaşmaya başla. |

Mesaj göndermek için **Enter** tuşunu veya **GÖNDER** butonunu kullan. Oturumu sonlandırmak için **BAĞLANTIYI KES** butonuna bas.

## 🛠 Kurulum

### Gereksinimler

- WebRTC destekleyen güncel bir tarayıcı
- İnternet bağlantısı ve PeerJS hizmetine erişim
- Yerel sunucu yöntemi için isteğe bağlı Python 3

### Yerel çalıştırma

GitHub üzerinden **Code → Download ZIP** seçeneğiyle projeyi indir ve arşivi çıkart. Proje klasöründe terminal aç:

```bash
python3 -m http.server 8000
```

Tarayıcıdan [localhost:8000](http://localhost:8000) adresini aç. İki tarayıcı sekmesiyle bağlantıyı deneyebilirsin.

### GitHub Pages ile yayınlama

1. `index.html` ve `README.md` dosyalarını repository'nin kök dizinine yükle.
2. **Settings → Pages** bölümüne git.
3. Source olarak **Deploy from a branch** seç.
4. `main` (veya varsayılan dalın) ve `/(root)` seçerek kaydet.
5. Dağıtım tamamlandığında Pages bölümündeki yayın adresini aç.

## 🧬 Teknoloji altyapısı

| Teknoloji | Görev |
| :--- | :--- |
| HTML5 | Uygulama yapısı |
| CSS3 | Neon tema, animasyonlu etkileşimler ve yerleşim |
| Vanilla JavaScript | Oda yönetimi, mesajlaşma ve DOM işlemleri |
| [PeerJS 1.5.4](https://peerjs.com/) | Peer bağlantısı ve sinyalleşme |
| [WebRTC](https://webrtc.org/) | Gerçek zamanlı veri kanalı |
| Google Fonts | Montserrat ve Rajdhani yazı tipleri |

```text
VICE-COMMS/
├── index.html    # HTML, CSS ve JavaScript uygulaması
└── README.md     # Proje dokümantasyonu
```

## 🔒 Güvenlik ve gizlilik

WebRTC veri kanalları aktarım sırasında DTLS ile şifrelenir. Uygulama mesajları kendi veritabanına kaydetmez; sohbet ekranındaki geçmiş sayfa yenilendiğinde kaybolur.

> [!IMPORTANT]
> Beş haneli oda kodu bir kriptografik parola veya kimlik doğrulama mekanizması değildir. Kodu bilen ya da tahmin eden biri bağlantı kurmayı deneyebilir. Karşı tarafın kimliğini doğrulayan ek bir güvenlik katmanı bulunmaz. Hassas iletişim için güvenlik denetiminden geçmiş bir çözüm tercih edilmelidir.

PeerJS CDN'i, varsayılan sinyalleşme hizmeti ve Google Fonts gibi üçüncü taraf bağımlılıkları kullanılır. Ağ bilgileri ve bağlantı metaverileri bu altyapılarla paylaşılabilir. P2P bağlantılarda IP adresinin karşı tarafa görünmesi de mümkündür.

## 🚧 Bilinen sınırlamalar

- Mevcut arayüz bire bir metin sohbeti için tasarlanmıştır; grup sohbeti desteklenmez.
- Kod kontrolü yalnızca uzunluğu doğrular; rakam kontrolü henüz yoktur.
- Kod çakışması için yazılan hata işleyicisinin `peer.on('error', ...)` biçiminde düzeltilmesi gerekir.
- NAT, güvenlik duvarı veya sinyalleşme sorunları bağlantıyı engelleyebilir.
- Otomatik yeniden bağlanma ve bağlantı isteği onayı mevcut değildir.

## 🗺 Roadmap

Aşağıdaki maddeler mevcut özellikler değil, önerilen geliştirmelerdir.

- [ ] Gelişmiş oda kodu doğrulaması ve çakışma yönetimi
- [ ] Bağlantı isteği kabul / reddetme sistemi
- [ ] Otomatik yeniden bağlanma ve hata yönetimi
- [ ] Mesaj teslim durumu ve yazıyor göstergesi
- [ ] Sesli mesaj ve dosya aktarımı
- [ ] Mobil arayüz iyileştirmeleri
- [ ] İsteğe bağlı daha güçlü kimlik doğrulama

## 🤝 Katkıda bulunma

Hata bildirimleri ve geliştirme önerileri için GitHub **Issues** bölümünü kullanabilirsin. Kod katkıları için projeyi fork'layıp değişikliklerini ayrı bir dalda hazırlayarak Pull Request açabilirsin.

## 📄 Lisans ve marka bildirimi

Projenin lisansı henüz bu dokümantasyonda belirtilmemiştir. Kullanım ve yeniden dağıtım koşulları için repository sahibinin belirlediği lisansı kontrol et.

VICE COMMS bağımsız bir hayran tasarımıdır; Rockstar Games veya Take-Two Interactive ile resmi bir bağlantı iddiasında bulunmaz.

---

<div align="center">

**VICE COMMS // LEONIDA NETWORK**

*No account. Just a code and a connection.*

Projeyi beğendiysen GitHub üzerinden ⭐ vermeyi unutma!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=100&section=footer" width="100%" alt="VICE COMMS footer" />

</div>
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=220&section=header&text=VICE%20COMMS&fontSize=65&fontColor=ffffff&animation=fadeIn&desc=LEONIDA%20%2F%2F%205-DIGIT%20P2P&descAlignY=75" alt="VICE COMMS" width="100%" />

### CONNECT. COMMUNICATE. DISCONNECT.

**Beş hane. İki kullanıcı. Tek bağlantı.**

GTA VI atmosferinden ilham alan, tarayıcı tabanlı, gerçek zamanlı P2P mesajlaşma deneyimi.

![WebRTC](https://img.shields.io/badge/WebRTC-P2P-00f0ff?style=for-the-badge&logo=webrtc&logoColor=black)
![PeerJS](https://img.shields.io/badge/PeerJS-1.5.4-ff2a85?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Compatible-7000ff?style=for-the-badge&logo=github)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Language](https://img.shields.io/badge/Language-Türkçe-ff2a85?style=flat-square)

[Proje hakkında](#-proje-hakkında) • [Özellikler](#-özellikler) • [Kurulum](#-kurulum) • [Güvenlik](#-güvenlik-ve-gizlilik) • [Roadmap](#-roadmap)

</div>

---

## 🌴 Proje hakkında

**VICE COMMS**, kullanıcıların hesap oluşturmadan, beş haneli bir oda kodu aracılığıyla bire bir mesajlaşmasını sağlayan hafif bir web uygulamasıdır. Neon renkler, gün batımı geçişleri ve retro tarama çizgileriyle Leonida atmosferini modern bir iletişim arayüzüne taşır.

Uygulamanın tamamı tek bir `index.html` dosyasında bulunur. Özel bir uygulama sunucusu, veritabanı veya paket derleme süreci gerektirmez. Bağlantı kurulumu için PeerJS sinyalleşme altyapısından yararlanır.

## ⚡ Özellikler

| Özellik | Açıklama |
| :--- | :--- |
| 🔢 **5 haneli oda kodu** | 10000–99999 aralığında rastgele oluşturulan bağlantı kimliği. |
| 💬 **Anlık mesajlaşma** | WebRTC DataChannel üzerinden çift yönlü metin aktarımı. |
| 👤 **Hesapsız erişim** | Kayıt, giriş veya profil oluşturma zorunluluğu yok. |
| 🔐 **Aktarım şifrelemesi** | WebRTC'nin yerleşik DTLS şifrelemesi. |
| 🕒 **Mesaj zamanları** | Türkçe saat biçimiyle yerel zaman damgaları. |
| 🌆 **Neon arayüz** | Pembe, turkuaz ve mor renk paleti; retro görsel efektler. |
| 📱 **Esnek yerleşim** | Farklı ekran genişliklerine uyum hedefleyen CSS düzeni. |
| 🧹 **Geçici sohbet** | Uygulamada kalıcı mesaj geçmişi veya veritabanı yok. |
| 🛡️ **HTML kaçış işlemi** | Gelen metinlerde HTML özel karakterlerinin dönüştürülmesi. |
| 🚀 **Statik dağıtım** | GitHub Pages üzerinde yayınlanabilir. |

## 📡 Nasıl çalışır?

```mermaid
sequenceDiagram
    participant H as Oda sahibi
    participant S as PeerJS sinyalleşme
    participant G as Misafir
    H->>S: 5 haneli Peer ID kaydı
    G->>S: Oda koduyla bağlantı isteği
    S-->>H: Bağlantı bilgileri
    S-->>G: Bağlantı bilgileri
    H<<->>G: WebRTC DataChannel / DTLS
    H->>G: Mesaj
    G->>H: Yanıt
```

PeerJS, bağlantının kurulması için sinyalleşmeyi yönetir. Mesajlar WebRTC veri kanalı üzerinden aktarılır; ağ koşullarına bağlı olarak bağlantı bir TURN aktarıcısına ihtiyaç duyabilir.

## 🎮 Kullanım

| Oda sahibi — HOST | Misafir — GUEST |
| :--- | :--- |
| 1. **ODA OLUŞTUR** butonuna bas. | 1. **ODAYA KATIL** butonuna bas. |
| 2. Odanın hazır olmasını bekle. | 2. Arkadaşından aldığın kodu gir. |
| 3. Beş haneli kodu arkadaşına ilet. | 3. **SOHBETE BAĞLAN** butonuna bas. |
| 4. Bağlantının kurulmasını bekle. | 4. Mesajlaşmaya başla. |

Mesaj göndermek için **Enter** tuşunu veya **GÖNDER** butonunu kullan. Oturumu sonlandırmak için **BAĞLANTIYI KES** butonuna bas.

## 🛠 Kurulum

### Gereksinimler

- WebRTC destekleyen güncel bir tarayıcı
- İnternet bağlantısı ve PeerJS hizmetine erişim
- Yerel sunucu yöntemi için isteğe bağlı Python 3

### Yerel çalıştırma

GitHub üzerinden **Code → Download ZIP** seçeneğiyle projeyi indir ve arşivi çıkart. Proje klasöründe terminal aç:

```bash
python3 -m http.server 8000
```

Tarayıcıdan [localhost:8000](http://localhost:8000) adresini aç. İki tarayıcı sekmesiyle bağlantıyı deneyebilirsin.

### GitHub Pages ile yayınlama

1. `index.html` ve `README.md` dosyalarını repository'nin kök dizinine yükle.
2. **Settings → Pages** bölümüne git.
3. Source olarak **Deploy from a branch** seç.
4. `main` (veya varsayılan dalın) ve `/(root)` seçerek kaydet.
5. Dağıtım tamamlandığında Pages bölümündeki yayın adresini aç.

## 🧬 Teknoloji altyapısı

| Teknoloji | Görev |
| :--- | :--- |
| HTML5 | Uygulama yapısı |
| CSS3 | Neon tema, animasyonlu etkileşimler ve yerleşim |
| Vanilla JavaScript | Oda yönetimi, mesajlaşma ve DOM işlemleri |
| [PeerJS 1.5.4](https://peerjs.com/) | Peer bağlantısı ve sinyalleşme |
| [WebRTC](https://webrtc.org/) | Gerçek zamanlı veri kanalı |
| Google Fonts | Montserrat ve Rajdhani yazı tipleri |

```text
VICE-COMMS/
├── index.html    # HTML, CSS ve JavaScript uygulaması
└── README.md     # Proje dokümantasyonu
```

## 🔒 Güvenlik ve gizlilik

WebRTC veri kanalları aktarım sırasında DTLS ile şifrelenir. Uygulama mesajları kendi veritabanına kaydetmez; sohbet ekranındaki geçmiş sayfa yenilendiğinde kaybolur.

> [!IMPORTANT]
> Beş haneli oda kodu bir kriptografik parola veya kimlik doğrulama mekanizması değildir. Kodu bilen ya da tahmin eden biri bağlantı kurmayı deneyebilir. Karşı tarafın kimliğini doğrulayan ek bir güvenlik katmanı bulunmaz. Hassas iletişim için güvenlik denetiminden geçmiş bir çözüm tercih edilmelidir.

PeerJS CDN'i, varsayılan sinyalleşme hizmeti ve Google Fonts gibi üçüncü taraf bağımlılıkları kullanılır. Ağ bilgileri ve bağlantı metaverileri bu altyapılarla paylaşılabilir. P2P bağlantılarda IP adresinin karşı tarafa görünmesi de mümkündür.

## 🚧 Bilinen sınırlamalar

- Mevcut arayüz bire bir metin sohbeti için tasarlanmıştır; grup sohbeti desteklenmez.
- Kod kontrolü yalnızca uzunluğu doğrular; rakam kontrolü henüz yoktur.
- Kod çakışması için yazılan hata işleyicisinin `peer.on('error', ...)` biçiminde düzeltilmesi gerekir.
- NAT, güvenlik duvarı veya sinyalleşme sorunları bağlantıyı engelleyebilir.
- Otomatik yeniden bağlanma ve bağlantı isteği onayı mevcut değildir.

## 🗺 Roadmap

Aşağıdaki maddeler mevcut özellikler değil, önerilen geliştirmelerdir.

- [ ] Gelişmiş oda kodu doğrulaması ve çakışma yönetimi
- [ ] Bağlantı isteği kabul / reddetme sistemi
- [ ] Otomatik yeniden bağlanma ve hata yönetimi
- [ ] Mesaj teslim durumu ve yazıyor göstergesi
- [ ] Sesli mesaj ve dosya aktarımı
- [ ] Mobil arayüz iyileştirmeleri
- [ ] İsteğe bağlı daha güçlü kimlik doğrulama

## 🤝 Katkıda bulunma

Hata bildirimleri ve geliştirme önerileri için GitHub **Issues** bölümünü kullanabilirsin. Kod katkıları için projeyi fork'layıp değişikliklerini ayrı bir dalda hazırlayarak Pull Request açabilirsin.

## 📄 Lisans ve marka bildirimi

Projenin lisansı henüz bu dokümantasyonda belirtilmemiştir. Kullanım ve yeniden dağıtım koşulları için repository sahibinin belirlediği lisansı kontrol et.

VICE COMMS bağımsız bir hayran tasarımıdır; Rockstar Games veya Take-Two Interactive ile resmi bir bağlantı iddiasında bulunmaz.

---

<div align="center">

**VICE COMMS // LEONIDA NETWORK**

*No account. Just a code and a connection.*

Projeyi beğendiysen GitHub üzerinden ⭐ vermeyi unutma!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=100&section=footer" width="100%" alt="VICE COMMS footer" />

</div>
# sdckod
