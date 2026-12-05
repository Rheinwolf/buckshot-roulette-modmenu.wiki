<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · **Türkçe** · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Bu sayfa yapay zekâ yardımıyla İngilizceden çevrildi. Esas olan [İngilizce sürümdür](Using-the-mod); farklılık olursa İngilizce sürüm geçerlidir. Düzeltmeler her zaman memnuniyetle karşılanır: [nasıl yardım edilir](Translations-tr#help-with-the-translations).

## <a name="opening-the-menu"></a>Menüyü açmak

Oyunun ana menüsünde sol alttaki satır, modun yüklendiğini ve hangi sürüme sahip olduğunu
oyun sürümünün hemen ardından gösterir: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Menüyü açıp kapatmak için **F1**'e bas. Her oyun oturumunda ilk seferde kısa bir giriş oynar: bir tıklama
tüm metni gösterir, bir sonraki menüyü açar.

**Esc** geri gider: bir sayfadan ana sayfaya, ana sayfadan da menünün dışına. Backspace ve bir oyun
kumandasının Start ve B tuşları da oyunun kendi menüsündeki gibi aynısını yapar. Menü açıkken Esc'yi basılı
tutmak seni yanlışlıkla oyundan çıkaramaz.

Menü açıkken oyun hiçbir komut almaz. Bir seçeneği açmak veya kapatmak için ona tıkla.

**F2**, açıksa sıra sendeyken özel eşya [*fişek arkaya*](Cheats-and-mods-tr#custom-item-shell-to-the-back)'yı
kullanır. Aksi halde F2 oyunda kalır.

![Mod menüsü](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Seçenekler

| Seçenek | Varsayılan | Ne yapar | Skor tablosu ve başarımlar |
|---|---|---|---|
| **Hafıza yardımı** | **açık** | Kaç gerçek ve kurusıkı fişek kaldığını ve her atış için bir fişekli bir sıra gösterir. Tek kullanımlık telefon veya büyüteçle gördüğün fişekler renklidir. | açık kalır |
| **Büyük gösterge** | kapalı | Fişek göstergesinin boyutunu iki katına çıkarır. | etkisi yok |
| **Hata ayıklama kaydı** | kapalı | Modun ne yaptığını, FPS'i, takılmaları ve hataları oyun klasöründeki `mods\buckshot_modmenu.log` dosyasına olurken satır satır yazar (en fazla 128 MB). Bkz. [Sorun giderme](Troubleshooting-tr#the-debug-log). | etkisi yok |
| **Hileler** | kapalı | Dört sekmeli hile sayfasını açar: fişek sırası, ölümsüzlük, canları doldurma, krupiyeyi 1 cana indirme, çektiğin eşyayı seçme, dolum başına eşyaların, namludaki fişeği çevirme, çift hasar ve sonsuz kelepçe. Bkz. [Hileler ve modlar](Cheats-and-mods-tr). | engellenir |
| **Modlar** | orijinal | Üç sekmeli mod sayfasını açar: *krupiye her şeyi bilir* (hardcore bir oyun), canlar, dolum başına fişek ve eşya, eşya havuzu ve özel eşya *fişek arkaya*. Bkz. [Hileler ve modlar](Cheats-and-mods-tr#mods). | engellenir |
| **Grafik** | orijinal | Üç sekmeli grafik sayfasını açar: 8K'ya kadar 3D çözünürlük, süper örnekleme, 16x'e kadar beta işleme sınırı, MSAA, FXAA, TAA, doku filtreleri, gölge kalitesi, parıltı, retro filtre, parlaklık, keskinleştirme, bant giderme, VSync, FPS sınırı ve FPS göstergesiyle fişek göstergesinin konumu. Bkz. [Grafik](Graphics-tr). | etkisi yok |

Ayarların kaydedilir ve oyunu bir sonraki başlatışında aynı kalır.

**Hileler**, **Modlar** ve **Grafik** her biri sekmeli bir sayfa açar. Bir sekmeye geçmek için ona tıkla; bir sekme adının yanındaki
yıldız (\*) orada bir şeyin değiştirildiği anlamına gelir. Bir tıklama ayarı bir sonraki değere,
sağ tıklama bir öncekine geçirir. **[ SIFIRLA ]** tüm sayfayı orijinale döndürür, **[ GERİ ]**
ana sayfaya döner. Tüm ayrıntılar [Hileler ve modlar](Cheats-and-mods-tr) ve
[Grafik](Graphics-tr) sayfalarındadır.

## <a name="the-shell-display"></a>Fişek göstergesi

Tek oyunculu bir maç sırasında fişek göstergesi modun bilgilerini gösterir. Sol üsttedir;
[Grafik](Graphics-tr#screen) sayfasının EKRAN sekmesindeki **Fişek göstergesi** seçeneğiyle onu başka bir köşeye veya üstte ya da
altta ortaya taşıyabilirsin.

![Fişek göstergesi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`GERÇEK 2 KURUSIKI 3`**: kalan fişekler (hafıza yardımı). Sayılar tüm maç boyunca ekranda
  kalır; iki dolum arasında `GERÇEK 0 KURUSIKI 0` gösterirler.
- **Fişek sırası**: her atış için bir fişek, ilki namludadır (sarı işaret).
  - **Gri çerçeve**: görmediğin bir fişek.
  - **Kırmızı / mavi**: gerçek / kurusıkı. *Fişek sırası* olmadan yalnızca **senin** tek kullanımlık telefon veya
    büyüteçle gördüğün fişekler renklidir. Fişekler atıldığında veya çıkarıldığında kayarlar, çevirici
    onları ters çevirir. Krupiyenin baktığı fişekler gri kalır. Bir sonraki dolumdan sonra her şey yine gridir.
  - **Fişek sırası** hilesiyle her fişek renklidir: tam sıra.
- Oyunun renk körlüğü seçeneği açıksa fişekler onun renklerini kullanır (beyaz = gerçek, koyu gri
  = kurusıkı).
- **`HARDCORE`**: *krupiye her şeyi bilir* modu açık: krupiye her fişeği bilir.
- **`DÜELLO`**: *krupiye her şeyi bilir* ve *fişek sırası* birlikte açık: eşit şartlarda bir düello.
- **`HİLELER`** / **`MODLAR`**: başka hileler veya modlar açık.
- **`F2 = FİŞEK ARKAYA (2 KALDI)`**: özel eşya [*fişek arkaya*](Cheats-and-mods-tr#custom-item-shell-to-the-back)
  açık; geçerli dolumda bu kadar kullanım kaldı.
- **`NAMLUDA: TERS ÇEVRİLDİ, BİLİNMİYOR`**: çevirici namludaki fişeği ters çevirdi. Hafıza yardımı
  neye dönüştüğünü açıklamaz ve önceki sayıları korur.
- **`HİLELER KAPALI: SKOR KORUMASI YOK`**: hileler veya modlar açık, ama mod şu anda skor gönderimini ve başarımları
  güvenle engelleyemiyor, bu yüzden etkisiz kalırlar (aşağıya bak).
- **`SKOR TABLOSU: EVET / HAYIR`**: bu oyunun hâlâ skor tablosuna girip giremeyeceği. Bu satır
  maç sırasında her zaman görünür.

## <a name="leaderboard-and-achievements"></a>Skor tablosu ve başarımlar

- Oyun skorları yalnızca **Double or Nothing**'de, bir oyunun sonunda gönderir.
- **Hafıza yardımı** yalnızca kendin de aklında tutabileceğin şeyleri gösterir (oyunun duyurduğu sayılar,
  eksi atıldığını veya çıkarıldığını gördüğün fişekler, artı tek kullanımlık telefonun veya büyütecin sana gösterdiği fişekler).
  Onunla skor tablosu açık kalır.
- Bir oyun sırasında bir **hile veya mod** bir an bile açık olursa ya da bir hile düğmesi kullanılırsa, o oyun
  işaretlenir: mod gönderimini engeller ve oyun bitene kadar oyunun **Steam başarımlarının**
  açılmasını engeller. Yeniden kapatmak işareti kaldırmaz. Bir sonraki oyun temiz başlar.
- *Krupiye her şeyi bilir* oyunu zorlaştırır, ama kuralları değiştirir, bu yüzden diğerleri gibi bir mod sayılır.
- Temiz bir oyunun ortasında ilk hileyi veya ilk modu açmak için **4 saniye içinde ikinci kez
  tıklaman** gerekir, böylece bir oyunu yanlışlıkla kaybetmezsin.
- Mod skor gönderimini ve başarımları güvenle engelleyemezse (örneğin bir oyun güncellemesinden sonra), hileler
  ve modlar o oyunda etkisiz kalır. Menü o zaman
  `BU OYUN: HİLELER ETKİSİZ (SKOR KORUMASI YOK)` gösterir.
- **Çok oyunculuda** menü ve tüm oynanış özellikleri kapalıdır. Yalnızca seçtiğin grafik ayarları etkin kalır,
  çünkü bunlar sadece oyunun kendi ekranında nasıl çizildiğini değiştirir.
- Grafik ayarları skor tablosunu veya başarımları asla etkilemez.

Menünün altı her zaman durumunu söyler, örneğin `BU OYUN: SKOR TABLOSU MÜMKÜN` veya
`BU OYUN: SKOR TABLOSU YOK - BİR HİLE AÇIKTI`. Maç dışında **bir sonraki** oyunda ne olacağını
gösterir.

## <a name="language"></a>Dil

Mod oyunun dil ayarını otomatik olarak izler. Bkz. [Çeviriler](Translations-tr).
