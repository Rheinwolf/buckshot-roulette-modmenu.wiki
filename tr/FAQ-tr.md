<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · **Türkçe** · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Bu sayfa yapay zekâ yardımıyla İngilizceden çevrildi. Esas olan [İngilizce sürümdür](FAQ); farklılık olursa İngilizce sürüm geçerlidir. Düzeltmeler her zaman memnuniyetle karşılanır: [nasıl yardım edilir](Translations-tr#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>Bu resmî bir mod mu?

Hayır. Hobi olarak mod yapan birinin yaptığı bir hayran modudur. Mike Klubnika veya CRITICAL REFLEX ile
bir bağı yoktur ve onlar tarafından onaylanmamıştır.

### <a name="does-it-change-game-files"></a>Oyun dosyalarını değiştiriyor mu?

Hayır. Kurulum programı (veya `install.bat`) oyun klasörüne yalnızca `override.cfg` ve `mods\buckshot_modmenu.gd` ekler.
Oyun başlarken `override.cfg` dosyasını okur ve modu da yükler. Bkz.
[Kurulum](Installation-tr#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>Kurulum exe'si güvenli mi? Windows onun hakkında uyarıyor.

Uyarı („Windows bilgisayarınızı korudu”) exe'nin dijital imzası olmadığı için çıkar: bir imza
sertifikası her yıl para tutar, ücretsiz bir hobi modunun da bu parası yoktur. **Ek bilgi**'ye, sonra
**Yine de çalıştır**'a tıkla. Kurulum programı yalnızca yukarıdaki iki dosyayı yazar, hiçbir şey indirmez ve başka hiçbir şeyi değiştirmez.
Kaynak kodu [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
sürüm notları da her indirmenin SHA256 sağlama toplamını listeler, böylece kendi dosyanı
`Get-FileHash` ile kontrol edebilirsin. Exe çalıştırmamayı tercih edersen zip'i al: `install.bat`, çalıştırmadan önce
okuyabileceğin düz bir PowerShell betiği olan `install.ps1`'i çalıştırır.

### <a name="is-the-memory-aid-cheating"></a>Hafıza yardımı hile mi?

Yalnızca kendin de takip edebileceğin şeyleri gösterir: oyunun tüfeği doldururken duyurduğu sayılar,
eksi gözünün önünde atılan veya çıkarılan fişekler ve tek kullanımlık telefonun veya
büyütecin sana gösterdiği fişekler. Bu yüzden onunla skor tablosu açık kalır. Bunun adil sayılıp sayılmayacağına sonuçta geliştirici ve topluluk karar verir. Emin
olmak istiyorsan onu kapat.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Hileli veya modlu bir oyun skor tablosuna girebilir veya başarım açabilir mi?

Hayır. Bir oyun sırasında bir hile veya mod açık olduğu anda mod o oyunun skor gönderimini engeller ve
oyun bitene kadar oyunun Steam başarımlarının açılmasını engeller. İkisini de güvenle engelleyemezse,
hileler ve modlar o oyunda etkisiz kalır. Bkz.
[Skor tablosu ve başarımlar](Using-the-mod-tr#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Hileler ile modlar arasındaki fark ne?

**Hileler** sana yardım eder: fişek sırası, canlar, eşyalar, tüfek. **Modlar** iki taraf için de kuralları değiştirir:
dolum başına canlar, fişekler ve eşyalar, eşya havuzu, namludaki fişeği arkaya gönderen özel bir eşya ve oyunu
hatta çok daha zor yapan *krupiye her şeyi bilir*. İkisi de oyunun skor tablosu kaydına ve başarımlarına mal
olur. Bkz. [Hileler ve modlar](Cheats-and-mods-tr).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>Hile modu ve düello modu nereye gitti?

v1.6.0'dan beri *hile modu* **fişek sırası** hilesidir (hile sayfası, BİLGİ sekmesi), *düello modu* ise
**krupiye her şeyi bilir** modudur (mod sayfası, KURALLAR sekmesi). Eski ayarların aktarılır.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Neden artık büyüteç veya tek kullanımlık telefon almıyorum?

*Fişek sırası* hilesiyle zaten her fişeği biliyorsun, bu yüzden bu iki eşya işe yaramazdı: artık
onları çekmezsin ve yerlerine diğer eşyaların daha sık gelir. Krupiye onları almaya devam eder. Aynısı
*krupiye her şeyi bilir* ile krupiye için tersine geçerlidir. Onları yine de tutmak için eşya havuzunda
**Açık**'a ayarla. Bkz. [Büyüteç ve tek kullanımlık telefon](Cheats-and-mods-tr#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Çok oyunculuda çalışıyor mu?

Hayır. Çok oyunculuda menü ve tüm oynanış özellikleri kapalıdır ve F1
`MOD MENÜSÜ ÇOK OYUNCULUDA KAPALI` gösterir. Moda çok oyunculu veya çevrimiçi hileler gelmeyecek. Yalnızca
tek oyunculuda seçtiğin grafik ayarları etkin kalır, çünkü bunlar sadece oyunun kendi ekranında nasıl
çizildiğini değiştirir.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Oyunu 4K veya 8K'da daha keskin gösterebilir mi?

Evet. Menüdeki [Grafik](Graphics-tr) sayfası 3D çözünürlüğü (720p'den 4320p'ye (8K) kadar veya yerel
çözünürlüğün) ve üstüne süper örneklemeyi ayarlar. Motorun kendisi kenar başına ekran çözünürlüğünün iki katına
kadar çıkar: 1080p ekranda 4K, 1440p ekranda 5K, 4K ekranda 8K. Ayrıca MSAA, FXAA, TAA, 16x anizotropiğe kadar doku
filtreleri, daha keskin gölgeler, keskinleştirme ve oyunun retro filtresi için bir anahtar da vardır.
Her şey oyunun orijinal görünümünden başlar. Neler yapabildiğinin 16K'da işlenmiş resimleri:
[Motorun yapabildikleri](Graphics-tr#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>İşleme sınırı 2x ve 4x-16x ne anlama geliyor?

İşleme sınırı, 3D görüntünün kenar başına ekranından ne kadar büyük olabileceğidir. **2x** motorun
kendi başına yapabildiğidir ve her PC'de güvenlidir. **4x, 8x ve 16x** modun daha da ileri giden bir
betasıdır: çok daha keskin, ama son derece zorlayıcı. Yalnızca 3D çözünürlük ve süper örnekleme ekranının
iki katından fazlasını istediğinde önemlidir. Bkz. [İşleme sınırı: 2x mi 4x-16x mi?](Graphics-tr#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Daha da yükseğe, 16K gibi çıkabilir mi?

Evet, beta olarak: [Grafik](Graphics-tr#beta-render-limit) sayfasındaki işleme sınırı 4x, 8x veya 16x motorun 2x'ini aşar,
15360×8640'a (16K) kadar. Bu en iyi grafik kartlarını test etmek içindir ve son derece
zorlayıcıdır. Önce MSAA ve TAA'yı kapat: orada da çalışırlar, ama çok grafik belleği gerektirirler ve bellek
tükenirse oyun donar. Beta açıkken oyun düzgün kapanmazsa, bir sonraki başlangıç kendiliğinden
2x'e döner.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Grafik kartım yapamıyorken neden 262144'e kadar gölge boyutu seçebiliyorum?

Mod her başlangıçta kartının ne kadar büyük bir dokuya izin verdiğini kontrol eder (bugünün kartlarında 16384 veya 32768). Daha
fazlasını seçersen o sınırı kullanır ve değerin yanında „(MAKS)” gösterir, böylece hiçbir şey bozulmaz. Daha büyük
değerler bir gün daha fazlasına izin verecek grafik kartları içindir: o zaman mod güncellemesi olmadan çalışırlar. Bkz.
[Ayrıntılı gölge çözünürlüğü](Graphics-tr#shadow-resolution-in-detail), her boyutun ne kadar grafik belleği
gerektirdiği için de.
### <a name="can-i-make-the-game-brighter"></a>Oyunu daha parlak yapabilir miyim?

Evet. [Grafik](Graphics-tr#screen) sayfasının EKRAN sekmesindeki **Parlaklık** 3D sahneyi daha aydınlık
(%200'e kadar) veya daha karanlık (%50'ye kadar) yapar. Menüler ve metinler olduğu gibi kalır.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Kare hızını sınırlayabilir veya VSync'i kapatabilir miyim?

Evet, [Grafik](Graphics-tr#screen) sayfasının EKRAN sekmesinde: **VSync** (açık, kapalı, uyarlamalı, hızlı) ve
30 ile 240 arası bir **FPS sınırı**.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Fişek göstergesini veya FPS göstergesini taşıyabilir miyim?

Evet. [Grafik](Graphics-tr#screen) sayfasının EKRAN sekmesinde **Fişek göstergesi** ve **FPS göstergesi** her biri
birbirinden bağımsız olarak herhangi bir köşeye veya üstte ya da altta ortaya gider. İkisi aynı yeri kullanırsa,
FPS göstergesi fişek göstergesinin hemen üstüne yerleşir. Ana menüdeki **Büyük gösterge** fişek göstergesini hâlâ iki katına çıkarır.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Neden ortam perdelemesi veya görüş alanı ayarı yok?

Ortam perdelemesi (SSAO, SSIL) ve ekran alanı yansımaları oyunun sahnelerinde test edildi ve orada görünür
hiçbir şey değiştirmiyor. Görüş alanını oyun her karede kendisi ayarlar, bu yüzden bir mod ayarının üzerine
hemen yazılırdı.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>16:10 veya ultra geniş bir ekranda çalışıyor mu?

Evet. Oyun diğer en boy oranlarında her zaman siyah çubuklu 16:9 bir görüntü gösterir ve modun çözünürlük
değerleri o görüntünün yüksekliğini ifade eder. Bkz. [Grafik](Graphics-tr#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Renkler neden basamaklı görünüyor (renk bantlanması)?

Bu oyunun kendi retro filtresidir, görünümünün parçası olan bir renk azaltmasıdır. Onu
[Grafik](Graphics-tr#screen) sayfasında kapatabilirsin (EKRAN sekmesi, retro filtre: kapalı). Daha da yumuşak karanlık geçişler için
hemen altındaki **bant gidermeyi** de aç.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>Grafik ayarları skor tablosunu etkiliyor mu?

Hayır, başarımları da etkilemez. Yalnızca oyunun ekranında nasıl çizildiğini değiştirirler.

### <a name="which-game-versions-are-supported"></a>Hangi oyun sürümleri destekleniyor?

**Windows'ta Buckshot Roulette V2.2.0 (Steam)** ile test edildi. Bir oyun güncellemesi onu bozabilir. Böyle
olursa modu kaldır (kurulum programı → **Modu kaldır** veya `uninstall.bat`) ya da bir mod güncellemesini bekle ve lütfen
[bunu bildir](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>Oyun çöktü veya dondu. Nedenini nasıl öğrenebilirim?

Mod menüsünde **Hata ayıklama kaydı**'nı aç ve oynamaya devam et. Mod yaptığı her şeyi, FPS'i, takılmaları
ve oyunun hata satırlarını oyun klasöründeki `mods\buckshot_modmenu.log` dosyasına satır satır kaydederek yazar, böylece
bir çökmede hiçbir şey kaybolmaz. Birçok oturum boyunca 128 MB'a kadar saklar. Bkz.
[Hata ayıklama kaydı](Troubleshooting-tr#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Modun çalıştığını ve hangi sürüme sahip olduğumu nasıl anlarım?

Oyunun ana menüsünün sol altına bak. v1.5.0'dan beri mod kendi satırını oyunun
sürümünün hemen ardına ekler: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. İkinci sayı mod
sürümüdür. Kurulum programı da başlattığında hangi sürümün kurulu olduğunu gösterir. Satır yalnızca ekranındaki metni değiştirir; çok oyunculu lobilere katılmak etkilenmez.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Linux, Steam Deck veya Mac'te çalışıyor mu?

Test edilmedi. Kurulum programı ve `install.bat` Windows gerektirir. Proton altında elle kurulum denersen, lütfen nasıl
gittiğini [Q&A'da](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a) paylaş.

### <a name="how-do-i-change-the-language"></a>Dili nasıl değiştiririm?

Oyunun kendi ayarlarında değiştir. Mod otomatik olarak izler, oyun çalışırken de.
Bu wiki de aynı 16 dilde: sayfanın üstündeki dil çubuğunu kullan. Bkz.
[Çeviriler](Translations-tr).

### <a name="can-i-use-another-key-than-f1"></a>F1 yerine başka bir tuş kullanabilir miyim?

Henüz menüden değil. Betiği düzenlemekten çekinmiyorsan, oyun klasöründeki `mods\buckshot_modmenu.gd` dosyasının
başına yakın `const MENU_KEY := KEY_F1` satırını değiştir (örneğin `KEY_F3` olarak; F2, *fişek arkaya* özel
eşyasının tuşudur). Modu yeniden kurmak, güncellemek veya onarmak bu değişikliğin üzerine yazar.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Ayarlarım nerede ve onları nasıl sıfırlarım?

`%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg` içinde. Varsayılanlara dönmek için oyunu kapat ve
dosyayı sil (yalnızca hafıza yardımı açık, grafik orijinal gibi). Yalnızca
grafik için grafik sayfasında **[ SIFIRLA ]**'ya tıkla; üç sekmenin hepsini sıfırlar.

### <a name="does-it-work-together-with-other-mods"></a>Diğer modlarla birlikte çalışıyor mu?

Başka bir mod da `override.cfg` kullanıyorsa, ikisinin de aynı dosyada olması gerekir. Kurulum programı ve `install.bat` mevcut
`override.cfg` dosyasını `override.cfg.bak` olarak yedekler. Diğer modun `[autoload]` satırlarını elle geri ekle, bkz.
[Elle kurulum](Installation-tr#manual-installation).

### <a name="what-does-it-cost"></a>Ne kadar tutuyor?

Hiçbir şey. Mod ücretsizdir ve
[MIT Lisansı](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE) altında açık kaynaklıdır.

---

Aradığın soru burada yok mu? [Q&A'da sor](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
