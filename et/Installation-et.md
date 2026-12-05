<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · **Eesti** · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> See leht on tõlgitud inglise keelest tehisintellekti abiga. Põhiversioon on [ingliskeelne tekst](Installation); kui need erinevad, kehtib ingliskeelne. Parandused on väga oodatud: [kuidas aidata](Translations-et#help-with-the-translations).

> [!IMPORTANT]
> Kasuta alati [uusimat väljalaset](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Kõik vanemad versioonid jäävad GitHubi, et ajalugu oleks täielik, kuid nende paigaldajatel on
> teadaolevad turvaprobleemid: vaata [Vanemate versioonide teadaolevad probleemid](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/et/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Nõuded

- Buckshot Roulette, **Steami versioon, Windowsis** (testitud V2.2.0-ga).
- Sinu enda mängukoopia. Mod ei sisalda ühtegi mängufaili.

## <a name="install-with-the-setup-easiest"></a>Paigaldamine paigaldajaga (kõige lihtsam)

1. Laadi [uusimast väljalaskest](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)
   alla `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` ja käivita see.
2. Paigaldaja leiab mängu ise, ka teistest Steami teekidest. Kui see ütleb „Buckshot Roulette'i ei leitud
   automaatselt.”, klõpsa **Muuda...** ja vali mängu kaustast `Buckshot Roulette.exe`.
   Kausta leidmiseks: Steamis tee Buckshot Roulette'il paremklõps → **Manage** → **Browse local files**.
3. Klõpsa **Paigalda**. Kui ilmub „Valmis!”, klõpsa **Käivita mäng** (või käivita see Steamist) ja vajuta
   **F1**. Paigaldaja võid kohe sulgeda, see ei pea avatuks jääma.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="Paigaldaja leidis mängu ja on paigaldamiseks valmis">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="Paigaldaja on valmis: käivita mäng ja vajuta F1">
</p>

Mängu peamenüü all vasakul on nüüd mängu versiooni järel
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (sinu paigaldatud modi versiooniga).

Paigaldaja avaneb keeles, milles sa mängid (või Windowsi keeles, kui sa pole mängu veel
käivitanud). Gloobusega nupp üleval paremal vahetab kõigi 16 keele vahel.

Paigaldaja töötab ka klaviatuuriga: **Tab** liigub nuppude vahel, **Enter** käivitab peamise
toimingu ja **Esc** sulgeb akna.

### <a name="windows-protected-your-pc"></a>„Windows kaitses teie arvutit”

Paigaldajal pole digiallkirja, nii et Windows SmartScreen võib selle esimesel korral peatada. Klõpsa **Lisateave**,
siis **Käivita siiski**. Ka sinu brauser võib küsida, kas faili säilitada.

Et olla kindel, et fail on ehtne, võrdle selle kontrollsummat SHA256-ga
[väljalaskemärkmetes](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Paigaldaja lähtekood on hoidlas [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
selle tekstid on failis [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Kui sa ei taha ühtegi exe-faili käivitada, kasuta allpool kirjeldatud zip-faili.

### <a name="no-write-access-to-the-game-folder"></a>„Mängu kausta ei saa kirjutada.”

Steam on sageli paigaldatud kausta `C:\Program Files (x86)`, mis vajab administraatoriõigusi. Paigaldaja näitab siis
nuppu **Käivita administraatorina**: klõpsa seda ja kinnita Windowsi küsimus.

## <a name="install-with-the-zip-installbat"></a>Paigaldamine zip-failist (install.bat)

1. Laadi [uusimast väljalaskest](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)
   alla `buckshot-roulette-modmenu-vX.Y.Z.zip` ja paki see lahti.
2. Topeltklõpsa **`install.bat`**. See leiab Steami paigalduse ise, ka teistest Steami
   teekidest.
3. Käivita mäng ja vajuta **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat ei leia mängu

Käivita paigaldaja PowerShellist ja anna kaust, kus on `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat ütleb „No write access to the game folder”

Tee `install.bat`-il paremklõps ja vali **Käivita administraatorina**.

## <a name="what-the-installers-change"></a>Mida paigaldajad muudavad

Paigaldaja ja `install.bat` teevad täpselt sama asja:

| Kus | Fail | Mis see on |
|---|---|---|
| Mängu kaust | `mods\buckshot_modmenu.gd` | Mod ise. |
| Mängu kaust | `override.cfg` | Ütleb mängule, et see laadiks käivitamisel modi. |
| Mängu kaust | `override.cfg.bak` | Ainult siis, kui sul oli juba `override.cfg`: sinu vana fail, taastatakse eemaldamisel. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Sinu modi seaded, luuakse, kui muudad mõnda valikut. |

Ühtegi mängufaili ei muudeta, midagi ei laadita alla ja millegi muu külge sinu arvutis ei puututa. Turvalisuse huvides keelduvad mõlemad
töötamast, kui mängu kaust, kaust `mods` või mõni neist failidest on link (sümbolink,
ühenduspunkt või kõvalink), ja hoiavad kaustu töö ajal avatuna, nii et neid ei saa kunagi ümber suunata,
et kirjutada kuhugi mujale.

## <a name="update"></a>Uuendamine

Laadi alla uusim paigaldaja ja käivita see: see näitab sinu versiooni ja pakub **Uuenda versioonile X.Y.Z**.
Või laadi alla uus zip-fail ja käivita uuesti `install.bat`. Mõlemal juhul vahetatakse ainult modi fail, sinu
seaded jäävad alles.

## <a name="uninstall"></a>Eemaldamine

Käivita paigaldaja ja klõpsa **Eemalda mod**, siis **Jah, eemalda**. Või topeltklõpsa zip-faili
**`uninstall.bat`**. Mõlemad eemaldavad `override.cfg` (ainult siis, kui selle kirjutas see mod), taastavad varundatud
`override.cfg` ja kustutavad modi faili, sinu modi seaded ja silumislogi.

Käsitsi: sulge mäng ja kustuta mängu kaustast `override.cfg` ja `mods\buckshot_modmenu.gd`.

## <a name="manual-installation"></a>Käsitsi paigaldamine

1. Loo mängu kausta (seal, kus on `Buckshot Roulette.exe`) kaust `mods` ja kopeeri sinna
   `mods/buckshot_modmenu.gd`.
2. Loo exe-faili kõrvale fail `override.cfg` (UTF-8 ilma BOM-ita). Tee peab olema **absoluutne** ja kasutama
   kaldkriipse `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Kui sul on juba mõne teise modi `override.cfg`, lisa rida `BuckshotModMenu=...` selle
jaotisesse `[autoload]`, selle asemel et faili asendada.

Ikka ei tööta? Vaata [Tõrkeotsingut](Troubleshooting-et) või
[küsi Q&A-s](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
