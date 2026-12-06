<div align="center">

# WORFE

**Gerçek zamanlı sesli kişisel asistan · Real-time voice personal assistant for Windows**

[![Sürüm](https://img.shields.io/github/v/release/efekkose/WorfeAI?label=s%C3%BCr%C3%BCm&color=2ea44f)](https://github.com/efekkose/WorfeAI/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4)](#sistem-gereksinimleri--system-requirements)
[![Lisans](https://img.shields.io/badge/lisans-Proprietary%20%C2%B7%20Closed%20Source-red)](LICENSE)

[**⬇ WORFE.exe'yi indir / Download**](https://github.com/efekkose/WorfeAI/releases/latest) ·
[Türkçe](#-türkçe) · [English](#-english)

</div>

> ⚠️ **Kapalı kaynaklı yazılım / Closed-source software.** Bu depo yalnızca belgeleri ve
> derlenmiş sürümleri (Releases) barındırır; kaynak kodu içermez ve açık kaynak değildir.
> This repository contains only documentation and compiled releases — no source code, and WORFE is not open source.

---

## 🇹🇷 Türkçe

WORFE, Google **Gemini Live** ile konuşan, bilgisayarınızı sesle yöneten Türkçe odaklı bir
Windows asistanıdır. **Tek bir `WORFE.exe` dosyasıdır** — Python, kurulum sihirbazı veya ek klasör gerekmez.

### Özellikler

| | |
|---|---|
| 🎙️ **Sesli sohbet** | Kesintisiz, sözünüzü kesmeye izin veren gerçek zamanlı konuşma |
| 🔊 **Çevrimdışı ses (v2.3)** | Yerel Whisper tanıma ve doğal yerel seslendirme |
| 🧠 **Yerel yapay zekâ** | Ollama ile internetsiz yerel model desteği |
| 📚 **Belge arama (RAG)** | Belgelerinizi dizinleyip sorulara kaynak göstererek yanıtlar |
| ⚡ **Rutinler ve makrolar** | Zamanlanmış rutinler, tek komutla çalışan makrolar |
| ⌨️ **Hızlı komut çubuğu** | Her yerden `Ctrl+Shift+Space` ile anında komut |
| 🖥️ **Ekran ve kamera analizi** | Aktif pencereyi ve webcam görüntüsünü yorumlar |
| 📱 **Telefondan kontrol / ekran yansıtma** | Telefon tarayıcısından bilgisayarınızı yönetin, iPhone ekranını yansıtın |
| 📺 **LAN Hub** | Yerel ağdaki TV ve cihazları tek panelden kontrol edin |
| 📅 **Takvim, anımsatıcı, WhatsApp, medya** | Sesle yönetilen günlük işler |
| 🔐 **Şifreli Kasa** | Ayar ve hafızanızı parolayla şifreli yedekleyin / geri yükleyin |
| 🔄 **Otomatik güncelleme** | Bu sayfadaki Releases'ı denetler, SHA-256 doğrular, kendini günceller |

### Kurulum ve kullanım

1. [**Releases**](https://github.com/efekkose/WorfeAI/releases/latest) sayfasından **`WORFE.exe`** dosyasını indirin.
2. (Önerilir) İndirdiğiniz dosyanın SHA-256 özetini doğrulayın — [aşağıya bakın](#sha-256-doğrulama--smartscreen).
3. `WORFE.exe`'ye çift tıklayın. İlk açılış 10–15 saniye sürebilir (tek dosya kendini hazırlar).
4. Ücretsiz bir **Gemini API anahtarı** alın: <https://aistudio.google.com/apikey> → anahtarı WORFE'deki kutuya yapıştırın.
5. Konuşmaya başlayın, ya da yazı kutusunu kullanın. Kısayollar: `F4` mikrofonu sustur · `F5` duraklat · `F6` kamera · `F11` tam ekran.

**Verileriniz:** Ayarlar, hafıza ve takvim `%LOCALAPPDATA%\WORFE` altında tutulur. Taşınabilir kullanım için `WORFE.exe`'nin yanına boş bir `WORFE_PORTABLE` dosyası koyun. Tanı için: `WORFE.exe --selftest`.

### SHA-256 doğrulama ve SmartScreen

WORFE henüz ücretli bir kod imzalama sertifikasıyla imzalanmamıştır; bu yüzden ilk açılışta
**Windows SmartScreen** "Windows bilgisayarınızı korudu" uyarısı gösterebilir. Bu, dosyanın zararlı olduğu
anlamına gelmez; imzasız ve yeni yayınlanmış dosyalar için standart bir davranıştır. Dosyanın size
ulaşırken değişmediğini şöyle doğrulayabilirsiniz:

```powershell
Get-FileHash .\WORFE.exe -Algorithm SHA256
```

Çıktıdaki özeti, aynı sürümün Releases sayfasındaki **`WORFE_v2.3_SHA256.json`** dosyası (ve sürüm notları) ile karşılaştırın.
Eşleşiyorsa dosya birebir resmî sürümdür. Ardından uyarıda **Daha fazla bilgi → Yine de çalıştır** deyin. Uygulamanın otomatik güncelleyicisi de her güncellemeyi çalıştırmadan önce bu özetle doğrular.

### Sistem gereksinimleri / System requirements

| | |
|---|---|
| İşletim sistemi / OS | Windows 10 veya Windows 11, 64-bit |
| Bileşenler / Runtime | Microsoft **WebView2 Runtime** (Windows 11'de yerleşik; Windows 10'da gerekirse [Microsoft'tan](https://developer.microsoft.com/microsoft-edge/webview2/) ücretsiz) |
| Donanım / Hardware | Mikrofon · yeterli RAM ve boş disk (çevrimdışı ses ve yerel yapay zekâ modelleri ek kaynak kullanır) |
| Ağ / Network | Bulut modu için internet bağlantısı ve Gemini API anahtarı |

---

## 🇬🇧 English

WORFE is a Turkish-first real-time voice assistant for Windows, powered by Google **Gemini Live**. It ships as
**one self-contained `WORFE.exe`** — no Python, installer, or extra folders needed.

### Highlights

- 🎙️ Real-time, interruptible voice conversation · 🔊 offline speech (local Whisper STT + natural local TTS)
- 🧠 Local AI via Ollama · 📚 document search (RAG) with cited answers · ⚡ routines & macros
- ⌨️ Global quick-command bar (`Ctrl+Shift+Space`) · 🖥️ screen & webcam understanding
- 📱 Phone remote control and iPhone screen mirroring · 📺 LAN Hub for TVs and local devices
- 📅 Calendar, reminders, WhatsApp, media · 🔐 password-encrypted Vault backups
- 🔄 Built-in updater that checks this repo's Releases and verifies SHA-256 before applying updates

### Install & use

1. Download **`WORFE.exe`** from [**Releases**](https://github.com/efekkose/WorfeAI/releases/latest).
2. Optionally verify its SHA-256: `Get-FileHash .\WORFE.exe -Algorithm SHA256` and compare with
   `WORFE_v2.3_SHA256.json` from the same release.
3. Double-click `WORFE.exe` (first launch can take 10–15 s while the single file prepares itself).
4. Get a free **Gemini API key** at <https://aistudio.google.com/apikey> and paste it into WORFE.
5. Speak or type. Data lives in `%LOCALAPPDATA%\WORFE` (drop an empty `WORFE_PORTABLE` file next to the exe for portable mode).

> **SmartScreen:** the executable is not yet code-signed with a paid certificate, so Windows may warn on first
> launch. Verify the SHA-256 against the published manifest, then choose **More info → Run anyway**.

---

## Destek / Support

- 🐞 Hata ve özellik talepleri için [Issues](https://github.com/efekkose/WorfeAI/issues/new/choose) şablonlarını kullanın. *Use the issue templates for bugs and feature requests.*
- Lütfen API anahtarı, parola veya kişisel veri paylaşmayın. *Never post API keys, passwords or private data.*

## Geliştirici / Developer

**Efe Köse** — [@efekkose](https://github.com/efekkose)

## Lisans / License

© 2026 Efe Köse. **Proprietary — All Rights Reserved / Tüm hakları saklıdır.** Ayrıntılar: [LICENSE](LICENSE).
