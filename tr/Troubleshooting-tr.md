<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · **Türkçe** · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Bu sayfa yapay zekâ yardımıyla İngilizceden çevrildi. Esas olan [İngilizce sürümdür](Troubleshooting); farklılık olursa İngilizce sürüm geçerlidir. Düzeltmeler her zaman memnuniyetle karşılanır: [nasıl yardım edilir](Translations-tr#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>Mod yüklendi mi?

Oyunun ana menüsünün sol altına bak. Mod yüklendiğinde orada oyunun sürümünü modun satırı izler,
örneğin `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (v1.5.0'dan
beri). Hangi mod sürümüne sahip olduğunu da söyler. Satır yoksa oyun modu yüklemedi:
bkz. [F1 hiçbir şey yapmıyor](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Oyun kaydını kontrol etmek

Birçok sorun oyun kaydıyla daraltılabilir:

1. **Oyunu kapat.** Kayıt ancak oyun kapandığında tam olarak yazılır.
2. `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` dosyasını aç (yolu
   Dosya Gezgini'nin adres çubuğuna yapıştır).
3. `[ModMenu]` ara.

`[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)` gibi bir satır görürsen mod çalışıyordur.
Hiç `[ModMenu]` satırı yoksa oyun modu yüklememiştir. Grafik ayarlarını değiştirdiysen,
`[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` gibi ikinci bir satır onları listeler.
Beta işleme sınırı açıkken `[ModMenu] graphics: beta render on` da görünür.

> [!WARNING]
> Kayıt **Steam adını ve Steam kimliğini** içerebilir. Bir yerde paylaşırsan yalnızca
> `[ModMenu]` satırlarını ve hata satırlarını kopyala, kişisel olan her şeyi kaldır.

## <a name="the-debug-log"></a>Hata ayıklama kaydı

Yakalaması zor sorunlar için (çökmeler, donmalar, takılmalar, yalnızca ara sıra olan bir şey)
mod menüsünde **Hata ayıklama kaydı**'nı aç. O andan itibaren mod oyun klasöründeki
`mods\buckshot_modmenu.log` dosyasına yazar, sonraki oturumlarda da, sen onu yeniden kapatana kadar.
Her satırın bir zaman damgası vardır ve hemen kaydedilir, böylece oyun çöktüğünde veya donduğunda hiçbir şey kaybolmaz.

İçerdikleri:

- Her oturumun etrafında `=== start` ve `=== end` satırları. Sonu olmayan bir başlangıç, oyunun çöktüğü,
  donduğu veya zorla kapatıldığı anlamına gelir. Bir sonraki oturum bunu ilk satırlarında söyler.
- Sistemin: Windows sürümü, işlemci, grafik kartı, sürücü sürümü (yalnızca oyun başlarken okunur,
  çünkü Windows bunun için birkaç saniye harcar), kartının izin verdiği en büyük doku, ekran
  ve pencere boyutu ve tüm mod ve grafik ayarları.
- Modun yaptığı her şey (`[mod]`), menü ve pencere (`[ui]`) ve masadaki herkesin zaten
  gördüğü şeyler (`[game]`: sayılarıyla her yeni dolum, atılan veya çıkarılan her fişek). Gizli sıra yalnızca
  *fişek sırası* veya *krupiye her şeyi bilir* açıkken, yani oyun zaten sayılmadığında görünür.
- Her 10 saniyede FPS, 3D çözünürlük, video belleği ve takılmalar (`[perf]`) ve oyunun bir saniye veya daha uzun
  durduğu her an.
- Son oyun oturumundan oyunun kendi kaydındaki hata satırları (`[engine]`), tekrarlar sayılarak.
  Aradaki diğer oyun exe çalıştırmaları (örneğin mod testleri veya araçlar) atlanır, böylece onların hataları
  asla seninkiler gibi görünmez.

Kayıt 128 MB'a kadar saklar: 64 MB'ta `buckshot_modmenu.log`, `buckshot_modmenu.old.log` olur
(eskisinin yerine geçerek) ve yeni bir dosya başlar. Steam kimlikleri ve Windows kullanıcı adın maskelenir, böylece
parçalarını bir issue'da paylaşabilirsin. Ad, bir yolda klasör adı olduğu her yerde `<user>` olur,
`C:\Users` dışında da (örneğin `D:\<user>\SteamLibrary`). Oyun klasörüne yazılamıyorsa kayıt ayarların yanına gider
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) ve mod bunu sana söyler.

## <a name="f1-does-nothing"></a>F1 hiçbir şey yapmıyor

- Ana menü oyunun sürümünün yanında `MOD MENU LOADED` göstermiyorsa, mod hiç yüklenmemiştir.
  Aşağıdaki maddeler yardımcı olur.
- Modu kurarken oyun çalışıyorduysa **oyunu yeniden başlat**.
- Oyun klasöründe `override.cfg` ve `mods\buckshot_modmenu.gd` olduğunu kontrol et. Yoksa kurulum programını
  (o zaman **Onar** seçeneğini sunar) veya `install.bat`'ı yeniden çalıştır ve mesajlarını oku.
- **Oyunu taşıdın mı?** Oyun başka bir sürücüye veya Steam kitaplığına taşındıysa `override.cfg` mod
  dosyasının tam yolunu tuttuğu için hâlâ eski klasörü gösterir. Kurulum programını (v1.8.0'dan beri bunu fark
  eder ve **Onar** seçeneğini sunar) veya `install.bat`'ı yeniden çalıştır.
- `override.cfg` varsa ama `BuckshotModMenu`'dan bahsetmiyorsa, başka bir mod veya araç onu değiştirmiştir. Kurulum
  programını veya `install.bat`'ı yeniden çalıştır ya da satırı elle ekle ([Elle kurulum](Installation-tr#manual-installation)).
- [Oyun kaydında](#checking-the-game-log) `[ModMenu]` satırlarını kontrol et.
- Çok oyunculuda menü bilerek kapalıdır. F1 o zaman yalnızca `MOD MENÜSÜ ÇOK OYUNCULUDA KAPALI` gösterir.

## <a name="windows-says-windows-protected-your-pc"></a>Windows „Windows bilgisayarınızı korudu” diyor

Kurulum programının dijital imzası yoktur, bu yüzden SmartScreen ilk seferde onu durdurur. **Ek bilgi**'ye, sonra
**Yine de çalıştır**'a tıkla. Dosyanın gerçek olduğunu kontrol etmek için SHA256 sağlama toplamını sürüm
notlarıyla karşılaştır, bkz. [Kurulum](Installation-tr#windows-protected-your-pc). Ya da bunun yerine `install.bat` ile zip'i kullan.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>Kurulum programı „Buckshot Roulette otomatik olarak bulunamadı.” diyor

**Değiştir...**'e tıkla ve oyun klasöründeki `Buckshot Roulette.exe`'yi seç. Steam'de: oyuna sağ tıkla,
sonra **Yönet** → **Yerel dosyalara göz at**. `install.bat` ile klasörü elle ver, bkz.
[Kurulum](Installation-tr#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>„Oyun klasörüne yazma izni yok.”

`C:\Program Files (x86)` altındaki Steam yönetici hakları gerektirir. Kurulum programında
**Yönetici olarak çalıştır**'a tıkla. Zip ile `install.bat`'a sağ tıkla ve **Yönetici olarak çalıştır**'ı seç.

## <a name="the-installer-says--is-a-link"></a>Kurulum programı „... bir bağlantıdır” diyor

Oyun klasörü, onun `mods` klasörü, `override.cfg` veya kurulum programının dokunacağı başka bir dosya sembolik
bağlantı, bağlantı noktası veya sabit bağlantıdır (örneğin oyunları başka bir sürücüye taşıyan bir aracın yaptığı). Güvenlik için
kurulum programı ve `install.bat` asla bağlantılar üzerinden yazmaz, çünkü bir bağlantı bilgisayarında herhangi bir yeri gösterebilir.
Bağlantıyı gerçek klasör veya dosyayla değiştir (ya da kurulum programını gerçek oyun klasörüne yönlendir) ve yeniden dene.

Oyun klasörünün *üstündeki* bir klasörde bağlantı olması sorun değildir: kurulum programları o zaman oyun klasörünün gerçek
yolunu `override.cfg` dosyasına yazar.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>Kurulum programı „... sürümü kurulu, bu kurulum programından daha yeni.” diyor

Daha eski bir kurulum programı başlattın. En yenisini
[en son sürümden](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) indir. Gerçekten
eski sürümü istiyorsan **Yine de ... sürümünü kur**'a tıkla; ayarların kalır.

## <a name="the-setup-is-in-the-wrong-language"></a>Kurulum programı yanlış dilde

Kurulum programı oyunda ayarlı dilde açılır, oyunu henüz başlatmadıysan Windows dilinde. Başka birini seçmek için
pencerenin sağ üstündeki küre düğmesine tıkla. Kurulum programı
seçimi hatırlamaz ve oyunda hiçbir şeyi değiştirmez.

## <a name="the-shell-display-doesnt-show-up"></a>Fişek göstergesi görünmüyor

Gösterge yalnızca **tek oyunculu bir maç** sırasında görünür. Skor tablosu satırı her zaman oradadır. Fişek
sayıları ve fişek sırası yalnızca hafıza yardımı veya *fişek sırası* açıkken görünür; o zaman
tüm maç boyunca kalırlar (iki dolum arasında `GERÇEK 0 KURUSIKI 0`). Menüyü F1 ile aç ve seçenekleri kontrol et.

Taşımadıysan sol üsttedir: [Grafik](Graphics-tr#screen) sayfasının EKRAN sekmesindeki **Fişek göstergesi**'ni
kontrol et.

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Tek kullanımlık telefon veya büyüteçle gördüğüm bir fişek gri kalıyor

Mod telefonu oyunun gösterdiği metinden, büyüteci ise oyuncunun animasyonundan tanır.
Bir oyun güncellemesi ikisini de değiştirebilir. [Oyun kaydını](#checking-the-game-log) kontrol et:
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` satırı modun ikisini de bulduğu anlamına gelir ve
her açığa çıkarma `[ModMenu] burner phone showed shell 4` veya
`[ModMenu] magnifier showed shell 1` gibi bir satır ekler. `false` yazıyorsa veya açığa çıkarma satırları yoksa,
lütfen oyun sürümün ve dilinle birlikte [bunu bildir](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>Skor tablosu satırı HAYIR diyor, ama hileleri kapattım

Bu bilerek böyle. Bir oyun sırasında bir hile veya mod açık olduysa, onu yeniden kapatsan bile o oyun
işaretli kalır: skor tablosu yok, başarım yok. Bir sonraki oyunun temiz başlar.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Artık büyüteç veya tek kullanımlık telefon almıyorum

*Fişek sırası* hilesi açıkken bu bilerek böyle: zaten her fişeği biliyorsun. Bkz.
[Büyüteç ve tek kullanımlık telefon](Cheats-and-mods-tr#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Bir [ KULLAN ] düğmesi „SADECE SENİN SIRANDA” veya „ŞU AN OLMAZ” diyor

**Canları doldur**, **krupiye 1 cana** ve **namludaki fişeği çevir** yalnızca tek oyunculu bir maçta,
senin sırandayken, yapılacak bir şey olduğunda çalışır (örneğin canlar doluyken veya krupiyenin yalnızca 1
canı kaldığında olmaz).

## <a name="cheats-inactive-no-leaderboard-protection"></a>„HİLELER ETKİSİZ (SKOR KORUMASI YOK)”

Fişek göstergesinde bu `HİLELER KAPALI: SKOR KORUMASI YOK` olarak görünür. Mod skor gönderimini veya
Steam başarımlarını engellemek için güvenli bir yol bulamadı, örneğin bir oyun güncellemesi bir şeyi
değiştirdiği için. İkisini de korumak için hileler ve modlar o oyunda etkisiz kalır. Hafıza yardımı çalışmaya devam eder. Lütfen oyun sürümünle birlikte [bunu bildir](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

## <a name="the-game-looks-different"></a>Oyun farklı görünüyor

[Grafik](Graphics-tr) sayfasında bir şey değiştirilmiş. Menüyü F1 ile aç: **Grafik** satırı o zaman
`ORİJİNAL` yerine `ÖZEL` der. Onu aç: bir sekme adının yanındaki yıldız (\*) hangi sekmelerde ayarların değiştiğini
gösterir. Tüm sekmelerde oyunun orijinal görünümüne dönmek için **[ SIFIRLA ]**'ya tıkla.

Çok mu karanlık veya çok mu parlak? EKRAN sekmesindeki **Parlaklık**'ı kontrol et; %100 orijinaldir.

v0.9.9 ile v1.0.5 arasında **Keskin grafik** kullandıysan, mod bunu 3D çözünürlük **Yerel** olarak taşıdı.

## <a name="the-game-runs-slowly-or-stutters"></a>Oyun yavaş çalışıyor veya takılıyor

Daha yüksek grafik ayarları performansa mal olur ve oyunun kendisi bazı odalarda zaten zorlayıcıdır.

1. Kare hızını görmek için grafik sayfasında **FPS göstergesini** aç.
2. **İşleme sınırı** 2x'in üstündeyse önce onu 2x'e geri al. Beta son derece zorlayıcıdır.
3. Sonra **3D çözünürlüğü** düşür (örneğin FSR 1.0 ile 720p veya 1080p), sonra **MSAA**'yı.
4. AYRINTILAR sekmesinde **gölge çözünürlüğünü** 4096'ya, **gölge filtresini** düşüğe geri al.
5. FXAA ve keskinleştirme neredeyse hiçbir şeye mal olmaz ve yine de kenarları daha temiz gösterir.
6. EKRAN sekmesindeki **FPS sınırının** kapalı veya istediğin kare hızının üstünde olduğunu kontrol et.
7. **[ SIFIRLA ]** oyunun orijinal performansını geri verir.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>Görüntü yırtılıyor veya kare hızı 60'ta kalıyor

İkisi de [Grafik](Graphics-tr#screen) sayfasının EKRAN sekmesindeki **VSync** ve **FPS sınırı** ayarlarından gelir.

- **Yırtılma** (kamera hareket ederken görüntüde yatay bir kesik): VSync'i **Açık**'a ya da grafik sürücün
  destekliyorsa **Hızlı**'ya ayarla.
- **Kare hızı monitörünün hızında takılı** (örneğin 60): bu, orijinaldeki gibi VSync **Açık**'tır.
  Daha fazla FPS için **Kapalı** veya **Hızlı**'ya ayarla. Kare hızı daha düşük bir değerde kalıyorsa **FPS sınırını** kontrol et.
- **Hızlı**, grafik sürücüsü desteklemediğinde **Açık** gibi davranır.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>Bir grafik ayarını değiştirdikten sonra oyun dondu

Büyük olasılıkla grafik belleği tükendi, genellikle MSAA veya TAA ile birlikte [beta işleme sınırında](Graphics-tr#beta-render-limit)
(4x, 8x veya 16x). Oyun bunu yakalayamaz ve yanıt vermeyi bırakır.

1. **Ctrl+Alt+Del**'e bas, **Görev Yöneticisi**'ni aç ve Buckshot Roulette'i orada sonlandır.
2. Oyunu yeniden başlat. Beta açıksa, mod işleme sınırını kendiliğinden 2x'e geri alır ve
   `İŞLEME SINIRI YİNE 2X: SON OYUN DÜZGÜN KAPANMADI` gösterir. Diğer tüm ayarlar kalır.
3. Betayı yeniden denemeden önce **MSAA ve TAA'yı kapat** ve önce daha düşük bir 3D çözünürlük veya 4x dene.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>„İŞLEME SINIRI YİNE 2X: SON OYUN DÜZGÜN KAPANMADI”

Beta işleme sınırı açıkken oyun kapatıldı veya çöktü, bu yüzden mod güvenli olsun diye onu 2x'e geri aldı.
Diğer her şey ayarladığın gibi kalır. Betayı [Grafik](Graphics-tr) sayfasında yeniden açabilirsin.
Tekrar tekrar oluyorsa [yukarıdaki bölüme](#the-game-froze-after-i-changed-a-graphics-setting) bak.

## <a name="the-mod-shows-the-wrong-language"></a>Mod yanlış dili gösteriyor

Mod oyunun kendi ayarlarında ayarlı dili kullanır. Orada değiştir, mod hemen izler.
Kendi dilindeki bir metin yanlış okunuyorsa bkz. [Çeviriler](Translations-tr).

## <a name="the-mod-stopped-working-after-a-game-update"></a>Bir oyun güncellemesinden sonra mod çalışmayı bıraktı

Modsuz oynamak için modu kaldır (kurulum programı → **Modu kaldır** veya `uninstall.bat`) ve lütfen yeni
oyun sürümüyle birlikte [bir issue aç](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

---

Hâlâ takıldın mı? [Q&A'da sor](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
ve mod sürümünü, oyun sürümünü ve kayıttaki `[ModMenu]` satırlarını ekle.
