<div align="center">

<img src="docs/banner-tr.webp" alt="Hess: bilgisayarında gerçekten iş yapar, kritik olanı önce sana sorar" width="100%">

[English](README.md) · **Türkçe**

[Asterion](#asterion-yapay-zekâ-ekibi) · [Neler yapar](#neler-yapar) · [Güvenlik](#güvenlik) · [Telefon](#telefon) · [Atölye](#elektronik-atölyesi) · [Nasıl çalışır](#nasıl-çalışır) · [Teknik](#teknik)

</div>

Hess, Haziran 2026'dan beri kendi günlük kullanımım için tasarlayıp geliştirdiğim, Windows'ta çalışan kişisel bir asistan. Yazarak, "Hess" diye seslenerek ya da telefondan konuşuyorsun. 171 araç (dosyalar, kabuk, git, belgeler, tarayıcı, Windows programları, takvim, donanım) arasından gerekeni seçip işi yapıyor. Kritik her adım senin onayını bekliyor.

> [!NOTE]
> Burası bir vitrin. Hess özel bir proje, kaynak kodu yayımlanmıyor. Görüntüler gerçek arayüzden, uydurma verilerle alındı.

<a href="https://kadircandogan2034-ux.github.io/Project_Hestia/"><img src="docs/video-thumb.jpg" alt="Hess'in bir dakikalık filmini izle" width="100%"></a>

<sub>Filmi izle. Bir dakika, sesli, İngilizce.</sub>

<p align="center"><img src="docs/chat.webp" alt="Hess bir konuyu araştırıyor: plan yazıyor, adım adım ilerliyor ve raporluyor" width="78%"></p>

<sub>Araştırma istediğinde Hess plan yazar, ilerledikçe işaretler, sonunda kaynaklarıyla anlatır.</sub>

## Asterion, yapay zekâ ekibi

Büyük işler için Hess'in ikinci bir ekranı var. Kullandığın yapay zekâları bağlıyorsun, her biri kendi adı ve şekliyle gerçek Samanyolu'nun içinde bir üye oluyor. İlk bağladığın lider.

<img src="docs/asterion.webp" alt="Bir projede çalışan üç ekip üyesi, aralarındaki bağlarda ışık akıyor" width="100%">

<sub>İki üye konuşurken aralarındaki bağ parlar. Üyeleri istediğin yere sürükleyebilirsin.</sub>

**Önce neyin "bitti" sayılacağına karar verirsin.** Proje klasörünü seçip işi anlatırsın. Lider kodu okur, sonunda nelerin doğru olması gerektiğini kısa bir listeyle gösterir. Listeyi düzeltip onaylarsın, iş ondan sonra başlar.

<img src="docs/screens/team-criteria.webp" alt="Liderin onay bekleyen bitti listesi" width="100%">

**Aynı anda çalışırlar.** Lider işi ortak bir panoda böler. Her üye kendi kopyasında çalışır, boşa çıkınca sıradaki parçayı alır, kopyalar sonunda birleştirilir. Riskli parçaları başka bir üye okur.

<img src="docs/screens/team-board.webp" alt="Biten, süren ve bekleyen parçalarıyla iş panosu" width="100%">

**Dener, sonra teslim eder.** Listendeki her maddeyi, o kodu yazmayan bir üye dener. Sonucu ve değişen dosyaları görürsün; istersen GitHub'a gönderir, istersen bütün işi geri alırsın.

<img src="docs/screens/team-result.webp" alt="Biten iş: dört madde geçti, dört dosya değişti" width="100%">

- Üyeler Claude, ChatGPT, Gemini, Grok, DeepSeek, OpenAI uyumlu herhangi bir servis ya da yerel bir Ollama modeli olabilir. Bugün projede çalışabilenler Claude ve ChatGPT; diğerleri sohbete katılır.
- Komutlar tek tek sorulur ya da otomatik modu açarsın. Yayımlama, kurulum, var olan dosyalarını silme ve klasörün dışına çıkma her zaman sorulur.
- Kullanım sınırı işi yarıda keserse kaldığı yerden devam eder.

## Neler yapar

<img src="docs/forms-tr.webp" alt="Hess'in dört formu: Büyük Bilge, Raphael, Ciel ve Kara Seraf" width="100%">

<sub>Küre, Hess'i kullandıkça evrilir. Kara Seraf karanlık olanı; Hess'in kendi hatalarından beslenir.</sub>

| | |
|---|---|
| **Dosya ve kod** | PDF, Word, Excel ve resim okur, projelerde arar, renkli farkla düzenler ve geri alır, testleri çalıştırır, commit eder |
| **Belgeler** | Word, Excel ve düzgün matematikli PDF; biçimler arası dönüştürür, çıktıyı denetler |
| **Bilgisayar bakımı** | Disk temizliği, şüpheli süreçler, açılış programları, Defender; sorun çıkınca bir kez haber verir |
| **Takvim ve hatırlatıcı** | Sürükle bırak çalışan gün, hafta ve ay görünümü, sabah özeti, zamanlanmış işler |
| **Ses** | "Hess" diye seslenince ekran kartında yerelde uyanır, her programa dikte yazar, kendi yerel sesiyle konuşur |
| **Hızlı çubuk** | `Ctrl+Alt+H` ile pencereyi açmadan, her yerden sorarsın |
| **Sağlık ve ders** | Kalori, makro, su ve spor; el yazısı notlardan PDF |
| **Modüller** | Uygulamanın içinde küçük bir mağaza. Kapattığın modülün araçları modele de verilmez |

<table>
<tr>
<td width="50%"><img src="docs/screens/calendar.webp" alt="Takvimin hafta görünümü"></td>
<td width="50%"><img src="docs/screens/maintenance.webp" alt="Kürenin yanında bakım paneli"></td>
</tr>
<tr>
<td align="center"><sub>Etkinliği sürükleyip taşırsın, kenarından çekip uzatırsın</sub></td>
<td align="center"><sub>Pencereler kürenin içinden, kendi bağıyla açılır</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screens/health.webp" alt="Kalori, makro ve su ile sağlık sayfası"></td>
<td width="50%"><img src="docs/screens/evolution.webp" alt="Formlar ve günün mühürleriyle evrim sayfası"></td>
</tr>
<tr>
<td align="center"><sub>Günün kalorisi, makroları ve suyu</sub></td>
<td align="center"><sub>Formlar, günün mühürleri ve başarımlar</sub></td>
</tr>
</table>

## Güvenlik

Kural basit: kritik hiçbir şey "evet" denmeden yapılmaz, cevap yoksa cevap "hayır" sayılır.

<p align="center"><img src="docs/screens/approval.webp" alt="Onay kartı: Hess bir dosyayı geri dönüşüm kutusuna taşımak istiyor" width="78%"></p>

- **Onay kartları** ne olacağını önizlemesiyle, düz Türkçe anlatır. Telefona da gelir.
- **Dışarıdan gelen metin veridir.** Web sayfasına, dosyaya, maile ya da ekrana gizlenmiş talimatlara uyulmaz; anahtarlar modele ulaşmadan maskelenir.
- **Korunan yerlere** (Windows, SSH anahtarları, Hess'in kendi kodu) onay verilse bile yazılamaz.
- **Acil durdurma** (`Ctrl+Alt+F12`) her şeyi keser ve Hess'i yalnızca sohbete kilitler.
- **Plan modu** önce okur, bir şey değiştirmeden numaralı planını gösterir.

## Telefon

<img src="docs/phone.webp" alt="Telefonda canlı ekran, onay kartı ve takvim" width="100%">

Telefon uygulaması ev ağında ya da Tailscale üzerinden çalışır. Bilgisayarın ekranını H.264 video olarak canlı gösterir, dokunarak kontrol ettirir, onay kartlarını cevaplatır ve aynı takvimi taşır. Bilgisayar, küçük bir ESP8266 kartıyla telefondan açılabilir. Hiçbir şey herkese açık internete açılmaz.

## Elektronik atölyesi

<img src="docs/screens/workshop.webp" alt="3B kart ve tasarım bulgularıyla elektronik atölyesi" width="100%">

Hess KiCad ve Proteus projelerini okur, malzeme listesini çekmecedekilerle karşılaştırır ve tasarımı düz Türkçe denetler: ters kondansatör, eksik dekuplaj, boşta kalan kapı ucu, akımına göre ince yol. ngspice ile simülasyon yapar, JLCPCB üretim paketini hazırlar, KiCad'in yanında durup her kayıtta kartı yeniden denetler.

## Nasıl çalışır

```mermaid
flowchart LR
    U([Sen]) -->|yazı, ses, telefon| UI[Masaüstü · hızlı çubuk<br/>telefon uygulaması]
    UI --> B{{Beyin<br/>Claude · yerel model}}
    UI --> A{{Asterion<br/>yapay zekâ ekibi}}
    B -->|araç çağrısı| G{Koruma<br/>onay · sızıntı süzgeci<br/>korunan yerler}
    A -->|komutlar| G
    G -->|onay kartı| U
    G -->|izin verildi| W[Dosyalar · programlar · tarayıcı<br/>git · donanım]
    S[Gözcüler<br/>hatırlatıcı · sağlık denetimi<br/>tasarım denetimi] -->|bildirim| UI
```

Kısa ve sık komutlar modele hiç gitmeden çalışır. Diğer istekler hızlı bir Claude modeliyle başlar, yalnızca zor işte daha güçlüsüne geçer. **Yerel** düğmesi bir mesajı tamamen bilgisayarda tutar.

## Gizlilik

Kişisel veri bilgisayarda kalır, anahtarlar Windows Kimlik Bilgisi Kasası'nda durur. Claude kullanılırken Hess dosya, mail, ekran ya da panoyu okumadan önce sorar. Seslenme için dinlenen ses bilgisayardan çıkmaz, kulaklık kapalıyken mikrofonu bırakılır. Dış servisler varsayılan olarak kapalıdır.

## Sayılarla

| Araç | Otomatik kontrol | Python | Arayüz | Commit |
|:---:|:---:|:---:|:---:|:---:|
| **171** | **2.600+** | **~68 bin** satır, 17 bini test | **~20 bin** satır | Haziran 2026'dan beri **410+** |

## Teknik

Python 3.12 · pywebview ve WebView2 · sade JavaScript, WebGL ve Canvas · Claude API · Ollama · faster-whisper · XTTS-v2 · SQLite · Playwright · FFmpeg · KiCad · ngspice · Arduino ve ESP8266 · Tailscale

## Lisans

Tüm hakları saklıdır. Bu depoda yalnızca metin ve görsel var; ayrıntı [LICENSE](LICENSE). Demo ya da ayrıntı için LinkedIn'den ulaşabilirsin.
