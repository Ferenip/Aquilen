<div align="center">

<img src="screenshots/aquilen-logo.png" alt="Aquilen" width="92" height="92" />

# Aquilen

Kendi web siteni terminal açmadan, canlı siteye zarar vermeden kontrol edebileceğin masaüstü güvenlik uygulaması.

[İndir](https://github.com/Ferenip/Aquilen/releases/latest) · [Ekran Görüntüleri](#ekran-görüntüleri) · [Kurulum](#kurulum) · [Videolar](#kurulum-ve-kullanım-videoları)

</div>

---

## Aquilen ne işe yarar?

Web sitesi güvenliğini kontrol etmek için kullanılan araçların çoğu terminalden kurulur, karmaşık ayarlar ister ve yanlış kullanıldığında canlı bir işletme sitesini yorabilir. Aquilen bu işi sade bir masaüstü uygulamasına indirger.

Uygulama iki aşamada çalışır. Önce SSL sertifikası, HTTP güvenlik başlıkları ve temel sunucu kontrolleri bilgisayarındaki izole konteyner içinde ücretsiz şekilde yapılır. Ardından seçtiğin yapay zekâ modeli yalnızca bu gerçek tarama çıktılarını inceleyip anlaşılır bir özet ve çözüm önerileri hazırlar. Böylece hem API maliyeti çok düşük kalır hem de uydurma bulgularla uğraşmazsın.

## Neler sunuyor?

- **Sadece kendi siteni tarar:** Her test öncesinde tek kullanımlık bir doğrulama kodu üretilir. HTML `<meta>` etiketi, doğrulama dosyası veya DNS `TXT` kaydıyla sitenin sana ait olduğu Cloudflare ve Google DNS üzerinden doğrulanmadan tarama başlamaz.
- **Canlı siteye zarar vermez:** İçinde saldırı, kaba kuvvet veya yük testi araçları bulunmaz. Tüm kontroller salt-okunur ve hız limitlidir; istersen taramayı tek tıkla anında durdurabilirsin.
- **API anahtarın dışarı çıkmaz:** Girdiğin anahtarlar yalnızca bilgisayarının kendi şifreli kasasında saklanır. Uygulamada herhangi bir izleme veya veri toplama servisi yoktur.
- **Bütçe ve süre sınırı:** Her tarama için dolar ve dakika limiti koyabilirsin. Sınır dolduğunda motor otomatik olarak durur.
- **Raporlama ve kıyaslama:** Geçmiş taramalar yerel veritabanında tutulur. İki farklı tarihteki raporu yan yana kıyaslayabilir, sonucu HTML olarak indirebilir veya doğrudan PDF olarak yazdırabilirsin.
- **Dört dil ve iki tema:** Türkçe, İngilizce, Almanca ve Rusça arayüz ile rapor desteği; koyu ve açık tema seçeneği.

---

## Ekran Görüntüleri

### Ana Ekran ve Sistem Durumu
![Aquilen Ana Ekran](screenshots/home.jpg)

### API Anahtarı ve Bütçe Yönetimi
![Aquilen API Yönetimi](screenshots/api-keys.jpg)

### Denetim Raporları ve Çözüm Önerileri
![Aquilen Raporlar](screenshots/reports.png)

### Ayarlar, Motor Kontrolü ve İşlem Geçmişi
![Aquilen Ayarlar](screenshots/settings.jpg)

---

## İndirme

En güncel kurulum dosyaları **[Releases](https://github.com/Ferenip/Aquilen/releases/latest)** sayfasında yer alır:

| Platform | Dosya |
| :--- | :--- |
| Windows 10 / 11 | `Aquilen-0.1.0-Setup.exe` |
| Linux | `Aquilen_0.1.0_amd64.AppImage` |
| Ubuntu / Debian | `Aquilen_0.1.0_amd64.deb` |
| Dosya Doğrulama | `SHA256SUMS.txt` |

İndirdiğin Windows kurulum dosyasının bütünlüğünü kontrol etmek istersen PowerShell’de şunu çalıştırabilirsin:

```powershell
Get-FileHash .\Aquilen-0.1.0-Setup.exe -Algorithm SHA256
```

---

## Kurulum

1. **Uygulamayı kur:** İşletim sistemine uygun paketi [Releases](https://github.com/Ferenip/Aquilen/releases/latest) sayfasından indirip kur.
2. **Konteyner motorunu hazırla:** Tarama araçlarının sisteminden izole çalışması için bilgisayarında **Podman Desktop** veya **Docker Desktop** kurulu olmalıdır. Henüz kurulu değilse tamamen ücretsiz olan [Podman Desktop](https://podman-desktop.io/downloads) kurabilirsin. Bir kez kurulduktan sonra bilgisayarı yeniden başlatsan bile Aquilen açıldığında motoru arka planda kendisi başlatır.
3. **Tarama motorunu indir:** İlk kurulum ekranında tek tıkla tarama imajını indir. Herhangi bir hesap açman veya giriş yapman gerekmez.
4. **API anahtarını ekle ve başla:** **API & AI** sekmesinden kullanmak istediğin sağlayıcıyı seçip anahtarını kaydet. Ardından **Ana Sayfa** üzerinden kendi siteni doğrulayıp ilk denetimini başlat.

---

## Desteklenen Yapay Zekâ Sağlayıcıları

| Sağlayıcı | Varsayılan Model | Not |
| :--- | :--- | :--- |
| Google Gemini | `gemini-3.5-flash-lite` | Ücretsiz kullanım kotasıyla denemek için en kolay seçenek |
| DeepSeek | `deepseek-chat` | Çok düşük maliyetli |
| OpenAI | `gpt-4o-mini` | Dengeli hız ve kalite |
| Anthropic Claude | `claude-sonnet-4-5-20250929` | Detaylı raporlama |
| OpenRouter | `google/gemini-3.5-flash-lite` | Tek anahtarla farklı modeller |
| Yerel Ollama | `qwen2.5:14b` | Tamamen çevrimdışı ve ücretsiz |

---

## Kurulum ve Kullanım Videoları

- **Sıfırdan Kurulum ve İlk Tarama:** [Video bağlantısı eklenecek](https://www.youtube.com/watch?v=VIDEO_ID_1)
- **Ücretsiz Google Gemini API Anahtarı Alma:** [Video bağlantısı eklenecek](https://www.youtube.com/watch?v=VIDEO_ID_2)
- **Site Doğrulama ve Rapor Okuma:** [Video bağlantısı eklenecek](https://www.youtube.com/watch?v=VIDEO_ID_3)

---

## Sorumluluk Bildirimi

Aquilen yalnızca sana ait olan veya yazılı test iznin bulunan web sitelerini kontrol etmek için geliştirilmiştir. İzinsiz yapılan taramalardan doğacak tüm sorumluluk kullanıcıya aittir.

Kullanılan açık kaynaklı bileşenlerin lisans bilgileri [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dosyasında yer alır.
