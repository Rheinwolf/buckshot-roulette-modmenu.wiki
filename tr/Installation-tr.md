<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · **Türkçe** · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Bu sayfa yapay zekâ yardımıyla İngilizceden çevrildi. Esas olan [İngilizce sürümdür](Installation); farklılık olursa İngilizce sürüm geçerlidir. Düzeltmeler her zaman memnuniyetle karşılanır: [nasıl yardım edilir](Translations-tr#help-with-the-translations).

> [!IMPORTANT]
> Her zaman [en son sürümü](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) kullan.
> Tüm eski sürümler geçmiş eksiksiz kalsın diye GitHub'da durur, ama kurulum programlarında
> bilinen güvenlik sorunları vardır: bkz. [Eski sürümlerdeki bilinen sorunlar](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/tr/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Gereksinimler

- Buckshot Roulette, **Steam sürümü, Windows'ta** (V2.2.0 ile test edildi).
- Oyunun kendi kopyan. Mod hiçbir oyun dosyası içermez.

## <a name="install-with-the-setup-easiest"></a>Kurulum programıyla kurulum (en kolayı)

1. [En son sürümden](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)
   `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` dosyasını indir ve çalıştır.
2. Kurulum programı oyunu kendisi bulur, diğer Steam kütüphanelerinde de. „Buckshot Roulette otomatik olarak
   bulunamadı.” derse **Değiştir...**'e tıkla ve oyun klasöründeki `Buckshot Roulette.exe`'yi seç.
   Klasörü bulmak için: Steam'de Buckshot Roulette'e sağ tıkla → **Yönet** → **Yerel dosyalara göz at**.
3. **Kur**'a tıkla. „Tamam!” göründüğünde **Oyunu başlat**'a tıkla (veya oyunu Steam'den başlat) ve
   **F1**'e bas. Kurulum programını hemen kapatabilirsin, açık kalması gerekmez.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="Kurulum programı oyunu buldu ve kuruluma hazır">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="Kurulum programı bitti: oyunu başlat ve F1'e bas">
</p>

Oyunun ana menüsünün sol altında artık oyun sürümünden sonra
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` yazar (kurduğun mod sürümüyle).

Kurulum programı oyunu oynadığın dilde açılır (oyunu henüz başlatmadıysan Windows dilinde). Sağ
üstteki küre düğmesi 16 dilin hepsi arasında geçiş yapar.

Kurulum programı klavyeyle de çalışır: **Tab** düğmeler arasında gezinir, **Enter** ana işlemi başlatır,
**Esc** pencereyi kapatır.

### <a name="windows-protected-your-pc"></a>„Windows bilgisayarınızı korudu”

Kurulum programının dijital imzası yoktur, bu yüzden Windows SmartScreen ilk seferde onu durdurabilir. **Ek bilgi**'ye,
sonra **Yine de çalıştır**'a tıkla. Tarayıcın da dosyayı saklamak isteyip istemediğini sorabilir.

Dosyanın gerçek olduğundan emin olmak için sağlama toplamını
[sürüm notlarındaki](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) SHA256 ile karşılaştır:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Kurulum programının kaynak kodu depodaki [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
metinleri ise [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs) dosyasındadır. Hiç exe çalıştırmamayı tercih edersen aşağıdaki zip dosyasını kullan.

### <a name="no-write-access-to-the-game-folder"></a>„Oyun klasörüne yazma izni yok.”

Steam genellikle `C:\Program Files (x86)` altında kuruludur ve bu yönetici hakları gerektirir. Kurulum programı o zaman
**Yönetici olarak çalıştır** düğmesini gösterir: tıkla ve Windows'un sorusunu onayla.

## <a name="install-with-the-zip-installbat"></a>Zip dosyasından kurulum (install.bat)

1. [En son sürümden](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)
   `buckshot-roulette-modmenu-vX.Y.Z.zip` dosyasını indir ve çıkart.
2. **`install.bat`**'a çift tıkla. Steam kurulumunu kendisi bulur, diğer Steam kütüphanelerinde
   de.
3. Oyunu başlat ve **F1**'e bas.

### <a name="installbat-cant-find-the-game"></a>install.bat oyunu bulamıyor

Kurulum programını PowerShell'den çalıştır ve `Buckshot Roulette.exe`'nin bulunduğu klasörü ver:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat „No write access to the game folder” diyor

`install.bat`'a sağ tıkla ve **Yönetici olarak çalıştır**'ı seç.

## <a name="what-the-installers-change"></a>Kurulum programları neyi değiştirir

Kurulum programı ve `install.bat` tamamen aynı şeyi yapar:

| Nerede | Dosya | Nedir |
|---|---|---|
| Oyun klasörü | `mods\buckshot_modmenu.gd` | Modun kendisi. |
| Oyun klasörü | `override.cfg` | Oyuna başlarken modu yüklemesini söyler. |
| Oyun klasörü | `override.cfg.bak` | Yalnızca zaten bir `override.cfg` dosyan varsa: eski dosyan, kaldırırken geri yüklenir. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Mod ayarların, bir seçeneği değiştirdiğinde oluşturulur. |

Hiçbir oyun dosyası değişmez, hiçbir şey indirilmez ve bilgisayarındaki başka hiçbir şeye dokunulmaz. Güvenlik için ikisi de
oyun klasörü, `mods` klasörü veya bu dosyalardan biri bir bağlantıysa (sembolik bağlantı,
bağlantı noktası veya sabit bağlantı) çalışmayı reddeder ve çalışırken klasörleri açık tutar, böylece başka bir yere
yazacak şekilde asla yönlendirilemezler.

## <a name="update"></a>Güncelleme

En son kurulum programını indir ve çalıştır: sahip olduğun sürümü gösterir ve **X.Y.Z sürümüne güncelle** seçeneğini sunar.
Ya da yeni zip dosyasını indir ve `install.bat`'ı yeniden çalıştır. Her iki durumda da yalnızca mod dosyası değiştirilir,
ayarların kalır.

## <a name="uninstall"></a>Kaldırma

Kurulum programını çalıştır ve **Modu kaldır**'a, sonra **Evet, kaldır**'a tıkla. Ya da zip dosyasındaki **`uninstall.bat`**'a
çift tıkla. İkisi de `override.cfg` dosyasını kaldırır (yalnızca bu mod yazdıysa), yedeklenen
`override.cfg` dosyasını geri yükler ve mod dosyasını, mod ayarlarını ve hata ayıklama kaydını siler.

Elle: oyunu kapat ve oyun klasöründeki `override.cfg` ile `mods\buckshot_modmenu.gd` dosyalarını sil.

## <a name="manual-installation"></a>Elle kurulum

1. Oyun klasöründe (`Buckshot Roulette.exe`'nin bulunduğu yer) bir `mods` klasörü oluştur ve içine
   `mods/buckshot_modmenu.gd` dosyasını kopyala.
2. Exe'nin yanında bir `override.cfg` dosyası oluştur (BOM'suz UTF-8). Yol **mutlak** olmalı ve `/` eğik
   çizgilerini kullanmalı:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Başka bir moddan zaten bir `override.cfg` dosyan varsa, dosyayı değiştirmek yerine `BuckshotModMenu=...` satırını
onun `[autoload]` bölümüne ekle.

Hâlâ çalışmıyor mu? [Sorun giderme](Troubleshooting-tr) sayfasına bak veya
[Q&A'da sor](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
