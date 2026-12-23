<div align="center">

<img src="screenshots/aquilen-logo.png" alt="Aquilen Logo" width="104" height="104" />

# Aquilen

**Kendi Web Sitenizi Dakikalar İçinde Güvenle Denetleyin — Terminal Yok, Karmaşık Kurulum Yok, Canlı Siteye Zarar Yok.**

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0ea5e9?style=for-the-badge)
![Languages](https://img.shields.io/badge/Diller-TR%20%7C%20EN%20%7C%20DE%20%7C%20RU-10b981?style=for-the-badge)
![Security](https://img.shields.io/badge/Tarama-Zarars%C4%B1z%20%26%20Salt--Okunur-14b8a6?style=for-the-badge)
![Privacy](https://img.shields.io/badge/Telemetri-S%C4%B1f%C4%B1r%20(100%25%20Yerel)-6366f1?style=for-the-badge)

[İndirme (Releases)](../../releases/latest) · [Nasıl Çalışır?](#nasıl-çalışır-3-aşamalı-mimari) · [Video Rehberler](#video-kurulum--kullanım-rehberleri) · [Kurulum](#adım-adım-kurulum) · [Ekran Görüntüleri](#gerçek-uygulama-ekran-görüntüleri) · [SSS](#sık-sorulan-sorular)

</div>

---

## Nedir ve Neden Geliştirildi?

Siber güvenlik denetim araçlarının büyük çoğunluğu Linux komut satırı, karmaşık kurulumlar ve ileri düzey teknik bilgi gerektirir. Ayrıca kontrolsüz çalıştırılan tarama araçları canlı bir işletme web sitesini yavaşlatabilir, kilitleyebilir veya yüksek yapay zekâ faturalarına yol açabilir.

**Aquilen**, teknik bilgisi olmayan işletme sahiplerinin ve geliştiricilerin **yalnızca mülkiyetini doğruladıkları kendi web sitelerini** modern bir masaüstü arayüzüyle güvenle denetleyebilmesi için geliştirilmiştir:

- **Sahiplik Kanıtı Olmadan Çalışmaz:** Cloudflare (`1.1.1.1`) ve Google (`8.8.8.8`) DNS-over-HTTPS çapraz doğrulaması + her tarama için tek kullanımlık 256-bit doğrulama kodu şarttır.
- **Canlı Siteye Zarar Vermez:** Yıkıcı istismar (exploit), brute-force, DoS veya serbest kabuk (`bash`) komutları sistemde hiç bulunmaz.
- **5–10 Kat Daha Düşük Yapay Zekâ Maliyeti:** Teknik kontroller önce **0 USD** maliyetli yerel laboratuvar aşamasında yapılır; yapay zekâ yalnızca doğrulanmış ham kanıtları analiz edip çözüm reçetesi yazar.
- **Sıfır Telemetri & Yerel Şifreli Kasa:** API anahtarlarınız yalnızca bilgisayarınızın işletim sistemi şifreli kasasında (Windows DPAPI / Linux Secret Service / macOS Keychain) saklanır; hiçbir dış sunucuya gönderilmez.

---

## Nasıl Çalışır? (3 Aşamalı Mimari)

Aquilen, tüm güvenlik denetimini **Sekreter → Laboratuvar → Uzman Doktor** prensibiyle çalışan 3 aşamalı hibrit bir boru hattında yürütür:

```mermaid
flowchart LR
    U["Kullanıcı / İşletme Sahibi"] --> S1["1. Sekreter Aşaması<br/>(Rust Çekirdeği)"]
    S1 -->|"256-bit Tek Kullanımlık Kod<br/>+ DoH 1.1.1.1 & 8.8.8.8"| V{"Mülkiyet<br/>Doğrulandı mı?"}
    V -->|"Hayır"| X["Tarama Reddedilir<br/>(Yetkisiz Hedef Engeli)"]
    V -->|"Evet · Sabit Genel IP"| S2["2. Laboratuvar Aşaması (0 USD)<br/>(İzole Salt-Okunur Konteyner)"]
    S2 -->|"TLS/SSL + HTTP Başlıkları<br/>+ Nazik Port + Güvenli Nuclei"| S3["3. Uzman AI Analizi<br/>(Bütçe & Halüsinasyon Kilidi)"]
    S3 -->|"Yalnızca Kanıtlı Bulgular"| R["Yönetici Özeti & Teknik Rapor<br/>(PDF Yazdır / HTML / Geçmiş Karşılaştırma)"]
```

---

## Güvenlik ve Gizlilik Sınırları

Uygulama çalışırken hangi verinin **bilgisayarınızda kaldığı** ve hangi isteğin **internete çıktığı** kesin sınırlarla ayrılmıştır:

```mermaid
flowchart TD
    subgraph PC["Sizin Bilgisayarınız (100% Yerel)"]
        UI["Aquilen Masaüstü Arayüzü<br/>(Tauri + React)"]
        CORE["Derlenmiş Rust Güvenlik Çekirdeği<br/>(SSRF & DoH & Allowlist)"]
        VAULT["OS Şifreli Anahtar Kasası<br/>(Windows DPAPI / Secret Service)"]
        DB["Yerel SQLite Veritabanı<br/>(Raporlar + SHA-256 Onay Kaydı)"]
        CTR["İzole Konteyner Motoru<br/>(--read-only · --cap-drop=ALL · Rootless)"]
        OLLAMA["İsteğe Bağlı: Yerel Ollama<br/>(0 USD · Tamamen Çevrimdışı AI)"]
    end

    subgraph NET["İnternet (Yalnızca İzinli Noktalar)"]
        DOH["DNS-over-HTTPS<br/>(1.1.1.1 & 8.8.8.8)"]
        TARGET["Yalnızca Doğrulanmış<br/>Kendi Web Siteniz"]
        AI["Seçtiğiniz AI Sağlayıcı<br/>(Gemini / OpenAI / Claude vb.)"]
    end

    UI --> CORE
    CORE <--> VAULT
    CORE <--> DB
    CORE -->|"Yalnızca Doğrulama"| DOH
    CORE -->|"Bellekten Geçici Anahtar"| CTR
    CTR -->|"Hız-Limitli Salt-Okunur Denetim"| TARGET
    CTR -.->|"Bulut AI Seçiliyse"| AI
    CTR -.->|"Yerel AI Seçiliyse"| OLLAMA
```

---

## Video Kurulum & Kullanım Rehberleri

> *(YouTube videolarınızı yüklediğinizde aşağıdaki `VIDEO_ID_...` kısımlarını kendi YouTube video kimliklerinizle değiştirmeniz yeterlidir.)*

| Rehber | Süre | Video Bağlantısı |
| :--- | :---: | :--- |
| **1. Sıfırdan Kurulum ve İlk Güvenlik Denetimi** | ~3 dk | [YouTube'da İzle (Yakında)](https://www.youtube.com/watch?v=VIDEO_ID_1) |
| **2. Ücretsiz Google Gemini / OpenRouter API Anahtarı Alma** | ~2 dk | [YouTube'da İzle (Yakında)](https://www.youtube.com/watch?v=VIDEO_ID_2) |
| **3. Alan Adı Doğrulama (`<meta>` / Dosya / DNS) ve Rapor İnceleme** | ~2 dk | [YouTube'da İzle (Yakında)](https://www.youtube.com/watch?v=VIDEO_ID_3) |

<!-- Video yüklediğinizde aşağıdaki görselli YouTube kartı şablonunun yorumunu açıp VIDEO_ID_1 yerine gerçek ID yazabilirsiniz:
[![Aquilen Kurulum Videosu](https://img.youtube.com/vi/VIDEO_ID_1/maxresdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_1)
-->

---

## İndirme (Releases)

En güncel kurulum paketlerini sağdaki **[Releases](../../releases/latest)** sayfasından indirin:

| İşletim Sistemi | Paket Dosyası | Boyut | Durum |
| :--- | :--- | :---: | :---: |
| **Windows 10 / 11 (x64)** | `Aquilen-0.1.0-Setup.exe` | ~4 MB | Hazır |
| **Linux (Evrensel)** | `Aquilen_0.1.0_amd64.AppImage` | ~12 MB | Hazır |
| **Ubuntu / Debian** | `aquilen_0.1.0_amd64.deb` | ~10 MB | Hazır |
| **Bütünlük Doğrulama** | `SHA256SUMS.txt` | <1 KB | Her sürümde |

### İndirilen Dosyanın Orijinalliğini Doğrulama (İsteğe Bağlı)

Windows PowerShell üzerinden indirdiğiniz kurulum dosyasının `SHA256SUMS.txt` içindeki özetle birebir eşleştiğini doğrulayabilirsiniz:

```powershell
Get-FileHash .\Aquilen-0.1.0-Setup.exe -Algorithm SHA256
```

---

## Adım Adım Kurulum

### 1. Aquilen Masaüstü Uygulamasını Kurun
- **Windows:** `Aquilen-0.1.0-Setup.exe` dosyasını çalıştırın ve kurulumu tamamlayın. Masaüstünüzde ve Başlat Menünüzde **Aquilen** kısayolu oluşacaktır.
- **Linux:** `.AppImage` dosyasına çalıştırma izni verin (`chmod +x *.AppImage`) veya `.deb` paketini kurun (`sudo apt install ./aquilen_*.deb`).

### 2. İzole Tarama Motorunu (Podman veya Docker) Hazırlayın
Aquilen, tarama araçlarını bilgisayarınızdan tamamen izole edilmiş bir konteyner içinde çalıştırır. Sisteminizde halihazırda kurulu değilse **tek seferliğine** aşağıdaki ücretsiz motorlardan birini kurun:

- **Önerilen (Tüm şirket boyutları için %100 ücretsiz, Apache 2.0):** [Podman Desktop İndir](https://podman-desktop.io/downloads)
- **Alternatif (Zaten bilgisayarınızda kuruluysa):** Docker Desktop

> **Otomatik Başlatma:** Podman veya Docker kurulduktan sonra bilgisayarınızı her yeniden başlattığınızda elle açmanıza gerek yoktur. **Aquilen** açıldığında arka plan motoru uyuyorsa sizin yerinize otomatik olarak başlatır ve üst çubukta `Motor Hazır` olarak gösterir.

### 3. İlk Kurulum Sihirbazını Tamamlayın
1. Uygulamayı açın ve dilinizi seçin (`Türkçe`, `English`, `Deutsch`, `Русский`).
2. Yasal sorumluluk beyannamesini okuyup onaylayın.
3. 3. adımda **"Tarama Motorunu Otomatik İndir (Ücretsiz · Hesap Gerekmez)"** butonuna tıklayın. Hazır güvenlik tarama imajı (`ghcr.io/ferenip/aquilen-engine:0.1.0`) hiçbir hesap veya giriş gerektirmeden otomatik indirilir.

### 4. API Anahtarınızı Ekleyin ve Denetimi Başlatın
1. Üst menüden **API & AI** sekmesine geçin, sağlayıcınızı seçin ve kendi API anahtarınızı yapıştırıp **Kasaya Şifreleyip Kaydet** butonuna basın.
2. **Ana Sayfa**'da kendi web sitenizin adresini girin, üretilen tek kullanımlık kodu sitenize ekleyin (HTML `<meta>`, `aquilen-verify.txt` veya DNS `TXT`).
3. **Sahipliği Doğrula (DoH)** → **Güvenlik Denetimini Başlat** adımıyla raporunuzu oluşturun.

---

## Desteklenen Yapay Zekâ Sağlayıcıları

| Sağlayıcı | Varsayılan Model | Tipik Denetim Maliyeti | Not |
| :--- | :--- | :---: | :--- |
| **Google Gemini** | `gemini-3.5-flash-lite` | ~0.001 USD (Ücretsiz kota mevcut) | Yeni başlayanlar için en kolay |
| **DeepSeek** | `deepseek-chat` | ~0.002 USD | Çok düşük maliyetli |
| **OpenAI** | `gpt-4o-mini` | ~0.005 USD | Geniş erişim |
| **Anthropic Claude** | `claude-sonnet-4-20250514` | ~0.02 USD | Yüksek rapor kalitesi |
| **OpenRouter** | `anthropic/claude-3.5-sonnet` | Modele göre | Tek anahtarla 100+ model |
| **Yerel Ollama** | `llama3.1:8b` | **0.00 USD (Tamamen Ücretsiz)** | %100 çevrimdışı, veri cihazdan çıkmaz |

---

## Gerçek Uygulama Ekran Görüntüleri

### 1. Alan Adı Doğrulama & Denetim Konsolu
![Ana Sayfa DoH Doğrulama](screenshots/home-doh-verified.png)

### 2. Yönetici Özeti & Kanıtlı Güvenlik Raporu (PDF / HTML)
![Güvenlik Raporu](screenshots/report-executive.png)

### 3. Ayarlar, Çoklu Dil & SHA-256 Onay Kayıt Defteri
![Ayarlar ve Audit Log](screenshots/settings-audit-log.png)

---

## Sık Sorulan Sorular

<details>
<summary><strong>1. Bu uygulama canlı web sitemi yavaşlatır mı veya çökertir mi?</strong></summary>
<br/>
Hayır. Aquilen yalnızca pasif ve hız-limitli (rate-limited) salt-okunur kontroller yürütür. Konteyner içinde yıkıcı istismar (exploit), brute-force veya yük testi araçları bulunmaz. Ayrıca canlı monitörde tek tıkla <strong>Acil Durdur (Kill Switch)</strong> düğmesi her an hazırdır.
</details>

<details>
<summary><strong>2. API anahtarım geliştiriciye veya başka bir sunucuya gidiyor mu?</strong></summary>
<br/>
Asla. API anahtarınız yalnızca kendi bilgisayarınızın işletim sistemi şifreli kasasına kaydedilir. Uygulamada hiçbir analitik, izleme veya telemetri sunucusu yoktur.
</details>

<details>
<summary><strong>3. Bilgisayarımı yeniden başlattığımda Docker veya Podman'ı elle açmam gerekir mi?</strong></summary>
<br/>
Hayır. Podman veya Docker sisteminizde bir kez kurulduktan sonra, Aquilen her açıldığında arka plan motorunun çalışıp çalışmadığını denetler; kapalıysa arka planda otomatik olarak başlatıp hazır hale getirir.
</details>

<details>
<summary><strong>4. Docker Desktop şirketim için ücretli mi?</strong></summary>
<br/>
Docker Desktop 250'den fazla çalışanı veya yıllık 10 milyon USD üzeri geliri olan büyük işletmeler için ücretli lisans gerektirir. Bu nedenle Aquilen varsayılan olarak tüm işletme boyutlarında <strong>%100 ücretsiz ve açık kaynaklı Podman Desktop</strong> ile çalışacak şekilde tasarlanmıştır; kişisel kullanım veya küçük işletmelerde mevcut Docker Desktop ile de sorunsuz çalışır.
</details>

<details>
<summary><strong>5. Başka birinin web sitesini test edebilir miyim?</strong></summary>
<br/>
Hayır. Uygulama, DNS-over-HTTPS üzerinden hedef sitenin mülkiyetini tek kullanımlık 256-bit kodla doğrulamadan tarama motorunu kesinlikle başlatmaz.
</details>

---

## Yasal Sorumluluk Bildirimi & Lisans Atıfları

- Bu yazılım **yalnızca mülkiyeti size ait olan veya yazılı test yetkiniz bulunan** web sitelerinin güvenliğini denetlemek için geliştirilmiştir. Yetkisiz sistemlere yönelik kullanım hukuka aykırıdır ve tüm sorumluluk kullanıcıya aittir.
- Kullanılan açık kaynaklı güvenlik bileşenlerinin lisans bildirimleri [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dosyasında yer almaktadır.
