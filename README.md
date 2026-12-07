<div align="center">

# WORFE

**Gerçek zamanlı sesli kişisel asistan · Real-time voice personal assistant for Windows**

[![Sürüm](https://img.shields.io/github/v/release/efekkose/WorfeAI?label=s%C3%BCr%C3%BCm&color=2ea44f)](https://github.com/efekkose/WorfeAI/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4)](#sistem-gereksinimleri--system-requirements)
[![Lisans](https://img.shields.io/badge/lisans-T%C3%BCm%20haklar%C4%B1%20sakl%C4%B1d%C4%B1r-lightgrey)](LICENSE)

[**⬇ WORFE.exe'yi indir / Download**](https://github.com/efekkose/WorfeAI/releases/latest) ·
[Türkçe](#-türkçe) · [English](#-english)

</div>

---

## 🇹🇷 Türkçe

WORFE, Google **Gemini Live** ile konuşan, bilgisayarınızı sesle yöneten Türkçe odaklı bir
Windows asistanıdır. Python veya ayrı bir kurulum gerektirmez; `WORFE.exe` dosyasını indirip çalıştırmanız yeterlidir.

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
2. (Önerilir) İndirdiğiniz dosyanın SHA-256 özetini doğrulayın — [aşağıya bakın](#sha-256-doğrulama-ve-smartscreen).
3. `WORFE.exe`'ye çift tıklayın. İlk açılış 10–15 saniye sürebilir .
4. Ücretsiz bir **Gemini API anahtarı** alın: <https://aistudio.google.com/apikey> → anahtarı WORFE'deki kutuya yapıştırın.
5. Konuşmaya başlayın, ya da yazı kutusunu kullanın. Kısayollar: `F4` mikrofonu sustur · `F5` duraklat · `F6` kamera · `F11` tam ekran.

**Verileriniz:** Ayarlar, hafıza ve takvim `%LOCALAPPDATA%\WORFE` altında tutulur. Taşınabilir kullanım için `WORFE.exe`'nin yanına boş bir `WORFE_PORTABLE` dosyası koyun. Tanı için: `WORFE.exe --selftest`.

### SHA-256 doğrulama ve SmartScreen

**Dürüst not:** WORFE şu anda dijital olarak **imzalı değildir**. Kod imzalama sertifikaları yıllık ücretlidir ve
bağımsız bir geliştirici olarak bu sertifikayı almadım. Bu yüzden ilk açılışta Windows şunları gösterebilir:

- **"Windows bilgisayarınızı korudu"** (Microsoft Defender SmartScreen) uyarısı,
- **Yayımcı: Bilinmeyen yayıncı** satırı.

Bunun anlamı yalnızca şudur: dosya bir sertifikayla imzalanmamış ve Microsoft'un itibar sisteminde henüz yeterince
yaygın değil. Uyarı, dosyanın zararlı olduğunu kanıtlamaz; ama dosyanın güvenli olduğunu da kanıtlamaz.
Uygulamanın kaynak kodu herkese açık değildir, bu yüzden güven; geliştiriciye ve bu sayfadaki resmî sürümlere dayanır.
Yine de şüphe duyuyorsanız dosyayı çalıştırmayın.

**Önerilen adımlar**

1. Dosyayı yalnızca bu deponun [Releases](https://github.com/efekkose/WorfeAI/releases/latest) sayfasından indirin.
2. Dosyanın değişmediğini doğrulayın:

   ```powershell
   Get-FileHash .\WORFE.exe -Algorithm SHA256
   ```

   Çıktıyı, aynı sürümün Releases sayfasındaki **`WORFE_v<sürüm>_SHA256.json`** dosyasıyla karşılaştırın.
   Eşleşiyorsa dosya, yayınlanan resmî dosyayla birebir aynıdır. (Bu, indirme sırasında bozulma veya değiştirilme
   olmadığını gösterir; dosyanın içeriğinin zararsız olduğunu tek başına garanti etmez.)
3. İsterseniz dosyayı [VirusTotal](https://www.virustotal.com) gibi bir hizmetle kendiniz de taratabilirsiniz.
4. Uyarıda **Daha fazla bilgi → Yine de çalıştır** seçeneğini kullanın.

Uygulamanın otomatik güncelleyicisi de her güncellemeyi çalıştırmadan önce bu SHA-256 özetiyle doğrular.

### Sistem gereksinimleri / System requirements

| | |
|---|---|
| İşletim sistemi / OS | Windows 10 veya Windows 11, 64-bit |
| Bileşenler / Runtime | Microsoft **WebView2 Runtime** (Windows 11'de yerleşik; Windows 10'da gerekirse [Microsoft'tan](https://developer.microsoft.com/microsoft-edge/webview2/) ücretsiz) |
| Donanım / Hardware | Mikrofon · yeterli RAM ve boş disk (çevrimdışı ses ve yerel yapay zekâ modelleri ek kaynak kullanır) |
| Ağ / Network | Bulut modu için internet bağlantısı ve Gemini API anahtarı |

---

## 🇬🇧 English

WORFE is a Turkish-first real-time voice assistant for Windows, powered by Google **Gemini Live**. It needs no Python or separate installer — download `WORFE.exe` and run it.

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
   `WORFE_v<version>_SHA256.json` from the same release.
3. Double-click `WORFE.exe` (first launch can take 10–15 s).
4. Get a free **Gemini API key** at <https://aistudio.google.com/apikey> and paste it into WORFE.
5. Speak or type. Data lives in `%LOCALAPPDATA%\WORFE` (drop an empty `WORFE_PORTABLE` file next to the exe for portable mode).

#### SmartScreen and "Unknown publisher" — please read

**Honest note:** WORFE is currently **not code-signed**. Code-signing certificates cost money every year, and as an
independent developer I have not bought one. On first launch Windows may therefore show a
**"Windows protected your PC"** (SmartScreen) warning and **Publisher: Unknown publisher**.

This only means the file is unsigned and not yet widely downloaded in Microsoft's reputation system. It does not prove
the file is malicious, but it does not prove it is safe either. The source code is not public, so trust rests on the
developer and the official releases on this page. If you are not comfortable, do not run it.

1. Download only from this repository's [Releases](https://github.com/efekkose/WorfeAI/releases/latest).
2. Compare `Get-FileHash .\WORFE.exe -Algorithm SHA256` with the published `WORFE_v<version>_SHA256.json`.
   A match proves the file is identical to the official release (integrity), not that its contents are harmless.
3. Optionally scan it yourself with a service such as [VirusTotal](https://www.virustotal.com).
4. Then choose **More info → Run anyway**.

---

## Destek / Support

- 🐞 Hata bildirimi ve önerileriniz için [Issues](https://github.com/efekkose/WorfeAI/issues) bölümünü kullanabilirsiniz. *Report bugs or suggest features in [Issues](https://github.com/efekkose/WorfeAI/issues).*
- Lütfen API anahtarı, parola veya kişisel veri paylaşmayın. *Never post API keys, passwords or private data.*

## Geliştirici / Developer

**Efe Köse** — [@efekkose](https://github.com/efekkose)

## Lisans / License

© 2026 Efe Köse. **Proprietary — All Rights Reserved / Tüm hakları saklıdır.** Ayrıntılar: [LICENSE](LICENSE).
