<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · **Türkçe** · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Bu sayfa yapay zekâ yardımıyla İngilizceden çevrildi. Esas olan [İngilizce sürümdür](Translations); farklılık olursa İngilizce sürüm geçerlidir. Düzeltmeler her zaman memnuniyetle karşılanır: [nasıl yardım edilir](Translations-tr#help-with-the-translations).

Mod **oyunun kendi dil ayarını** otomatik olarak izler, oyun çalışırken onu değiştirdiğinde
de. Ayarlanacak hiçbir şey yok.

## <a name="supported-languages"></a>Desteklenen diller

| Dil | Oyundaki kod |
|---|---|
| İngilizce | `EN` |
| Estonca | `EE` |
| Rusça | `RU` |
| İspanyolca (Latin Amerika) | `ES LATAM` |
| İspanyolca (İspanya) | `ES` |
| Fransızca | `FR` |
| İtalyanca | `IT` |
| Japonca | `JA` |
| Korece | `KO` |
| Lehçe | `PL` |
| Portekizce | `PT` |
| Almanca | `DE` |
| Türkçe | `TR` |
| Ukraynaca | `UA` |
| Basitleştirilmiş Çince | `ZHS` |
| Geleneksel Çince | `ZHT` |

Oyun bir gün modun bilmediği bir dil kullanırsa, mod İngilizceye geçer.

## <a name="the-setup"></a>Kurulum programı

Kurulum penceresi aynı 16 dili konuşur. Açıldığında dili şöyle seçer:

1. oyunda ayarladığın dil (oyunun seçenekler dosyasından okunur, kurulum programı onu değiştirmez),
2. oyunu henüz başlatmadıysan: Windows görüntüleme dilin,
3. aksi halde İngilizce.

Sağ üstteki küre düğmesi dili istediğin zaman değiştirir, fareyle veya
klavyeyle (ona kadar Tab, Enter, ok tuşları, Enter). `install.bat` ve `uninstall.bat` yalnızca İngilizcedir.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="İngilizce kurulum programı, 16 dilin listesi açık">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="Aynı kurulum programı Japonca">
</p>

Mümkün olan yerlerde çeviriler oyunun kendi kelimelerini kullanır, örneğin gerçek ve kurusıkı fişekler,
krupiye, çevirici ve „Double or Nothing” için. Hile ve mod sayfalarındaki eşya adları doğrudan
oyunun kendi çevirilerinden gelir. Mod oyunun kendi yazı tipini kullanır, böylece bu dillerin hepsi
doğru görüntülenir.

## <a name="this-wiki-and-the-documentation"></a>Bu wiki ve belgeler

Bu wiki ve deponun belgeleri (README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
ve CODE_OF_CONDUCT.md) aynı 16 dilde mevcuttur: her sayfanın üstündeki dil çubuğunu
veya kenar çubuğundaki listeyi kullan. Depoda çeviriler
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations) klasöründedir,
her dil için bir klasör. Bu çeviriler yapay zekâ yardımıyla yapıldı. İngilizce ana sürüm
olarak kalır: bir çeviri farklı bir şey söylüyorsa İngilizce sayfa doğrudur.

## <a name="help-with-the-translations"></a>Çevirilere yardım

Çeviriler bu mod için yazıldı ve henüz anadili konuşanlar tarafından kontrol edilmedi. Bu dillerden
birini konuşuyorsan, yardımın çok makbule geçer:

- **Hızlı geri bildirim:**
  [çeviri geri bildirim konusunda](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3) yanıt ver.
- **Somut bir düzeltme:**
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml)
  issue formunu kullan.
- **Daha büyük değişiklikler:** bir pull request aç. Modun metinleri `mods/buckshot_modmenu.gd` dosyasının sonundaki
  `STRINGS` tablosunda, kurulum programının metinleri `setup/Strings.cs` dosyasındadır. Bkz.
  [CONTRIBUTING.md'deki çeviri kuralları](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/tr/CONTRIBUTING.md#translations).
- **Wiki ve belgeler:** wiki'yi yalnızca ortak çalışanlar düzenleyebilir, bu yüzden bir wiki sayfası için Translation fix
  formunu kullan ve sayfayı belirt. Deponun bir belgesi için yalnızca `translations` içindeki o dosyayı
  değiştiren bir pull request aç. Bkz.
  [CONTRIBUTING.md'deki belgeler](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/tr/CONTRIBUTING.md#the-documentation).

Issue'lar, tartışmalar ve pull request'ler kendi dilinde yazılabilir.
