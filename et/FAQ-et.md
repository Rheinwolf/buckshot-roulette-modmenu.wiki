<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · **Eesti** · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> See leht on tõlgitud inglise keelest tehisintellekti abiga. Põhiversioon on [ingliskeelne tekst](FAQ); kui need erinevad, kehtib ingliskeelne. Parandused on väga oodatud: [kuidas aidata](Translations-et#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>Kas see on ametlik mod?

Ei. See on hobimoddija tehtud fänni-mod. See pole seotud Mike Klubnika ega
CRITICAL REFLEXiga ega nende poolt heaks kiidetud.

### <a name="does-it-change-game-files"></a>Kas see muudab mängufaile?

Ei. Paigaldaja (või `install.bat`) lisab mängu kausta ainult `override.cfg` ja `mods\buckshot_modmenu.gd`.
Mäng loeb käivitamisel `override.cfg` faili ja laadib ka modi. Vaata
[Paigaldamine](Installation-et#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>Kas paigaldaja exe on turvaline? Windows hoiatab selle eest.

Hoiatus („Windows kaitses teie arvutit”) tuleb sellepärast, et exe-l pole digiallkirja: allkirjastamise
sertifikaat maksab igal aastal raha, mida tasuta hobimodil pole. Klõpsa **Lisateave**, siis
**Käivita siiski**. Paigaldaja kirjutab ainult ülaltoodud kaks faili, ei laadi midagi alla ega muuda midagi muud.
Selle lähtekood on [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
ja väljalaskemärkmed loetlevad iga allalaadimise SHA256 kontrollsumma, nii et saad enda oma kontrollida käsuga
`Get-FileHash`. Kui sa ei taha exe-faili käivitada, võta zip: `install.bat` käivitab `install.ps1`, tavalise
PowerShelli skripti, mida saad enne käivitamist lugeda.

### <a name="is-the-memory-aid-cheating"></a>Kas meelespea on petmine?

See näitab ainult seda, mida saaksid ise jälgida: arve, mida mäng püssi laadimisel teatab,
miinus padrunid, mida su silme all tulistati või välja visati, ja padrunid, mida ühekordne telefon või
luup sulle näitasid. Seepärast jääb edetabel sellega avatuks. Kas see loeb ausaks, otsustavad lõpuks arendaja ja kogukond. Kui
tahad kindel olla, lülita see välja.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Kas petude või modidega mäng võib pääseda edetabelisse või avada saavutusi?

Ei. Niipea kui mängu ajal oli pett või mod sees, blokeerib mod selle mängu tulemuse saatmise ja
ei lase mängu Steami saavutusi avada, kuni mäng läbi saab. Kui see ei saa mõlemat kindlalt blokeerida,
jäävad petud ja modid selles mängus passiivseks. Vaata
[Edetabel ja saavutused](Using-the-mod-et#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Mis vahe on petudel ja modidel?

**Petud** aitavad sind: padrunite järjekord, elud, esemed, haavlipüss. **Modid** muudavad mõlema poole reegleid:
elud, padrunid ja esemed laadimises, esemete kogum, oma ese, mis saadab rauas oleva padruni taha, ja *diiler
teab kõike*, mis teeb mängu isegi palju raskemaks. Mõlemad maksavad mängule edetabelikoha ja saavutused. Vaata
[Petud ja modid](Cheats-and-mods-et).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>Kuhu kadusid petmisrežiim ja duellirežiim?

Alates v1.6.0 on *petmisrežiim* pett **padrunite järjekord** (petuleht, vahekaart TEADMINE) ja *duellirežiim* on
mod **diiler teab kõike** (modileht, vahekaart REEGLID). Sinu vanad seaded võetakse üle.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Miks ma ei saa enam luupi ega ühekordset telefoni?

Petuga *padrunite järjekord* tead sa juba iga padrunit, nii et need kaks eset oleksid kasutud: sa ei
tõmba neid enam ja nende asemel tulevad su teised esemed sagedamini. Diiler saab neid endiselt. Sama kehtib
vastupidi diileri kohta valikuga *diiler teab kõike*. Et neid siiski hoida, sea need esemete kogumis
olekusse **Sees**. Vaata [Luup ja ühekordne telefon](Cheats-and-mods-et#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Kas see töötab mitmikmängus?

Ei. Mitmikmängus on menüü ja kõik mängufunktsioonid väljas ning F1 näitab
`MODIMENÜÜ ON MITMIKMÄNGUS VÄLJAS`. Mod ei saa mitmikmängu ega võrgumängu petusid. Aktiivseks jäävad ainult
üksikmängus valitud graafikaseaded, sest need muudavad ainult seda, kuidas mängu sinu
enda ekraanil joonistatakse.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Kas see suudab mängu teravamaks teha, 4K või 8K peale?

Jah. Menüü leht [Graafika](Graphics-et) määrab 3D resolutsiooni (720p kuni 4320p (8K) või sinu
natiivne resolutsioon) ja lisaks supersamplingu. Mootor ise läheb kuni sinu ekraani kahekordse resolutsioonini küljepikkuse
kohta: 1080p ekraanil 4K, 1440p ekraanil 5K, 4K ekraanil 8K. Sellel on ka MSAA, FXAA, TAA, tekstuurifiltrid
kuni anisotroopse 16x-ni, teravamad varjud, teravustamine ja lüliti mängu retrofiltri jaoks.
Kõik algab mängu algsest välimusest. Pildid sellest, mida see suudab, renderdatud 16K juures:
[Mida mootor suudab](Graphics-et#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>Mida tähendavad renderduse piir 2x ja 4x-16x?

Renderduse piir on see, kui palju suurem võib 3D pilt olla sinu ekraanist küljepikkuse kohta. **2x** on see, mida
mootor ise suudab, ja on igas arvutis ohutu. **4x, 8x ja 16x** on modi beeta, mis läheb
kaugemale: palju teravam, kuid äärmiselt nõudlik. Sellel on tähtsust ainult siis, kui 3D resolutsioon ja supersampling
nõuavad rohkem kui kaks korda sinu ekraani. Vaata [Renderduse piir: 2x või 4x-16x?](Graphics-et#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Kas see saab veel kõrgemale, näiteks 16K?

Jah, beetana: renderduse piir 4x, 8x või 16x lehel [Graafika](Graphics-et#beta-render-limit) läheb mootori
2x-st kaugemale, kuni 15360×8640 (16K). See on mõeldud tippgraafikakaartide testimiseks ja äärmiselt
nõudlik. Lülita esmalt MSAA ja TAA välja: ka seal need töötavad, kuid vajavad palju graafikamälu, ja kui see
otsa saab, mäng hangub. Kui mäng ei lõpe korralikult, kui beeta on sees, läheb järgmine käivitamine ise tagasi
2x peale.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Miks saan valida varjude suuruse kuni 262144, kui mu graafikakaart seda ei suuda?

Mod kontrollib igal käivitamisel, kui suurt tekstuuri sinu kaart lubab (tänastel kaartidel 16384 või 32768). Kui
valid rohkem, kasutab see seda piiri ja näitab väärtuse kõrval „(MAKS)”, nii et midagi ei lähe katki. Suuremad
väärtused on graafikakaartide jaoks, mis ühel päeval lubavad rohkem: siis töötavad need ilma modi uuenduseta. Vaata
[Varjude resolutsioon üksikasjalikult](Graphics-et#shadow-resolution-in-detail), ka selle kohta, kui palju graafikamälu
iga suurus vajab.
### <a name="can-i-make-the-game-brighter"></a>Kas ma saan mängu heledamaks teha?

Jah. **Heledus** lehe [Graafika](Graphics-et#screen) vahekaardil EKRAAN teeb 3D stseeni heledamaks
(kuni 200 %) või tumedamaks (kuni 50 %). Menüüd ja tekstid jäävad samaks.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Kas ma saan kaadrisagedust piirata või VSynci välja lülitada?

Jah, lehe [Graafika](Graphics-et#screen) vahekaardil EKRAAN: **VSync** (sees, väljas, adaptiivne, kiire) ja
**FPS piir** 30 kuni 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Kas ma saan padrunite näidikut või FPS näidikut liigutada?

Jah. Lehe [Graafika](Graphics-et#screen) vahekaardil EKRAAN saab **padrunite näidiku** ja **FPS näidiku** kumbagi
viia mis tahes nurka või üles või alla keskele, teineteisest sõltumatult. Kui mõlemad kasutavad sama kohta,
asub FPS näidik kohe padrunite näidiku kohal. **Suur näidik** peamenüüs kahekordistab endiselt padrunite näidiku.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Miks pole ümbritseva varjutuse ega vaatevälja seadet?

Ümbritsevat varjutust (SSAO, SSIL) ja ekraaniruumi peegeldusi testiti mängu stseenidel ja need ei muuda seal
midagi nähtavat. Vaatevälja määrab mäng igas kaadris ise, nii et modi seade kirjutataks kohe
üle.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>Kas see töötab 16:10 või ülilaial ekraanil?

Jah. Mäng näitab muude kuvasuhete korral alati mustade ribadega 16:9 pilti ja modi resolutsiooniväärtused
viitavad selle pildi kõrgusele. Vaata [Graafika](Graphics-et#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Miks näevad värvid astmelised välja (värvitriibud)?

See on mängu enda retrofilter, värvide vähendamine, mis kuulub selle välimuse juurde. Saad selle välja lülitada
lehel [Graafika](Graphics-et#screen) (vahekaart EKRAAN, retrofilter: väljas). Veel sujuvamate tumedate üleminekute jaoks
lülita sisse ka kohe selle all olev **triibude silumine**.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>Kas graafikaseaded mõjutavad edetabelit?

Ei, ega ka saavutusi. Need muudavad ainult seda, kuidas mängu sinu ekraanil joonistatakse.

### <a name="which-game-versions-are-supported"></a>Milliseid mänguversioone toetatakse?

Seda testiti versiooniga **Buckshot Roulette V2.2.0 (Steam) Windowsis**. Mängu uuendus võib selle katki teha. Kui see
juhtub, eemalda mod (paigaldaja → **Eemalda mod** või `uninstall.bat`) või oota modi uuendust ja palun
[teata sellest](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>Mäng jooksis kokku või hangus. Kuidas ma saan teada, miks?

Lülita modimenüüs sisse **Silumislogi** ja mängi edasi. Mod kirjutab kõik, mida see teeb, FPS-i, nõksud
ja mängu vearead mängu kausta faili `mods\buckshot_modmenu.log`, salvestades rida-realt, nii et
kokkujooksmisel ei lähe midagi kaduma. See hoiab paljude sessioonide jooksul kuni 128 MB. Vaata
[Silumislogi](Troubleshooting-et#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Kuidas ma tean, et mod töötab ja milline versioon mul on?

Vaata mängu peamenüü alumisse vasakusse nurka. Alates v1.5.0 lisab mod oma rea kohe mängu
versiooni järele: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. Teine number on modi
versioon. Ka paigaldaja näitab käivitamisel, milline versioon on paigaldatud. Rida muudab ainult teksti sinu ekraanil; mitmikmängu fuajeedega liitumist see ei mõjuta.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Kas see töötab Linuxis, Steam Deckil või Macis?

Pole testitud. Paigaldaja ja `install.bat` vajavad Windowsi. Kui proovid käsitsi paigaldamist Protoni all, jaga palun,
kuidas läks, [Q&A-s](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>Kuidas keelt muuta?

Muuda seda mängu enda seadetes. Mod järgib automaatselt, ka siis, kui mäng töötab.
See viki on samas 16 keeles: kasuta lehe ülaosas olevat keeleriba. Vaata
[Tõlked](Translations-et).

### <a name="can-i-use-another-key-than-f1"></a>Kas ma saan F1 asemel kasutada mõnda teist klahvi?

Menüüst veel mitte. Kui julged skripti muuta, muuda mängu kaustas faili `mods\buckshot_modmenu.gd`
alguse lähedal rida `const MENU_KEY := KEY_F1` (näiteks `KEY_F3` peale; F2 on oma eseme *padrun taha* klahv).
Modi uuesti paigaldamine, uuendamine või parandamine kirjutab muudatuse üle.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Kus on minu seaded ja kuidas neid lähtestada?

Failis `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Sulge mäng ja kustuta
fail, et minna tagasi vaikeväärtuste juurde (ainult meelespea sees, graafika nagu originaalis). Ainult
graafika jaoks klõpsa graafikalehel **[ LÄHTESTA ]**; see lähtestab kõik kolm vahekaarti.

### <a name="does-it-work-together-with-other-mods"></a>Kas see töötab koos teiste modidega?

Kui mõni teine mod kasutab samuti `override.cfg` faili, peavad mõlemad olema samas failis. Paigaldaja ja `install.bat` varundavad
olemasoleva `override.cfg` faili nimega `override.cfg.bak`. Lisa teise modi `[autoload]` read käsitsi tagasi, vaata
[Käsitsi paigaldamine](Installation-et#manual-installation).

### <a name="what-does-it-cost"></a>Mis see maksab?

Mitte midagi. Mod on tasuta ja avatud lähtekoodiga
[MIT litsentsi](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE) all.

---

Sinu küsimust siin pole? [Küsi Q&A-s](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
