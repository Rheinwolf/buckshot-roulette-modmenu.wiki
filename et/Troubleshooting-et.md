<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · **Eesti** · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> See leht on tõlgitud inglise keelest tehisintellekti abiga. Põhiversioon on [ingliskeelne tekst](Troubleshooting); kui need erinevad, kehtib ingliskeelne. Parandused on väga oodatud: [kuidas aidata](Translations-et#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>Kas mod on laaditud?

Vaata mängu peamenüü alumisse vasakusse nurka. Kui mod on laaditud, järgneb seal mängu versioonile
modi rida, näiteks `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (alates
v1.5.0). See ütleb ka, milline modi versioon sul on. Kui rida puudub, ei laadinud mäng
modi: vaata [F1 ei tee midagi](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Mängu logi kontrollimine

Paljusid probleeme saab mängu logi abil kitsendada:

1. **Sulge mäng.** Logi kirjutatakse täielikult alles siis, kui mäng sulgub.
2. Ava `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (kleebi tee
   File Exploreri aadressiribale).
3. Otsi `[ModMenu]`.

Kui näed rida nagu `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)`, siis mod töötab.
Kui ühtegi `[ModMenu]` rida pole, ei laadinud mäng modi. Kui muutsid graafikaseadeid,
loetleb need teine rida nagu `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...`.
Kui beeta renderduse piir on sees, ilmub ka `[ModMenu] graphics: beta render on`.

> [!WARNING]
> Logi võib sisaldada sinu **Steami nime ja Steami ID-d**. Kui postitad selle kuhugi, kopeeri ainult
> `[ModMenu]` read ja vearead ning eemalda kõik isiklik.

## <a name="the-debug-log"></a>Silumislogi

Raskesti tabatavate probleemide korral (kokkujooksmised, hangumised, nõksud, midagi, mis juhtub ainult aeg-ajalt)
lülita modimenüüs sisse **Silumislogi**. Sellest hetkest kirjutab mod mängu kausta faili
`mods\buckshot_modmenu.log`, ka järgmistes sessioonides, kuni sa selle uuesti välja lülitad.
Igal real on ajatempel ja see salvestatakse kohe, nii et midagi ei lähe kaduma, kui mäng kokku jookseb või hangub.

See sisaldab:

- Ridu `=== start` ja `=== end` iga sessiooni ümber. Algus ilma lõputa tähendab, et mäng jooksis kokku,
  hangus või suleti jõuga. Järgmine sessioon ütleb seda siis oma esimestel ridadel.
- Sinu süsteemi: Windowsi versioon, protsessor, graafikakaart, draiveri versioon (loetakse ainult mängu käivitamisel,
  sest Windows vajab selleks paar sekundit), suurim tekstuur, mida sinu kaart lubab, ekraani
  ja akna suurus ning kõik modi ja graafika seaded.
- Kõik, mida mod teeb (`[mod]`), menüü ja aken (`[ui]`) ning see, mida kõik laua taga niikuinii
  näevad (`[game]`: iga uus laadimine koos oma arvudega, iga tulistatud või välja visatud padrun). Peidetud järjekord ilmub ainult
  siis, kui *padrunite järjekord* või *diiler teab kõike* on sees, kui mäng niikuinii enam ei loe.
- FPS, 3D resolutsioon, videomälu ja nõksud iga 10 sekundi järel (`[perf]`) ning iga hetk, mil mäng
  seisis sekundi või kauem.
- Mängu enda logi vearead sinu viimasest mängusessioonist (`[engine]`), kordused loendatud.
  Vahepealsed muud mängu exe käivitused (näiteks moditestid või tööriistad) jäetakse vahele, nii et nende vead
  ei ilmu kunagi sinu omadena.

Logi hoiab kuni 128 MB: 64 MB juures muutub `buckshot_modmenu.log` failiks `buckshot_modmenu.old.log`
(asendades vanema) ja algab uus fail. Steami ID-d ja sinu Windowsi kasutajanimi maskeeritakse, nii et
saad selle osi issue'sse postitada. Nimi muutub `<user>`-iks kõikjal, kus see on tees kausta nimi, ka
väljaspool `C:\Users` (näiteks `D:\<user>\SteamLibrary`). Kui mängu kausta ei saa kirjutada, läheb logi seadete kõrvale
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) ja mod ütleb sulle seda.

## <a name="f1-does-nothing"></a>F1 ei tee midagi

- Kui peamenüü ei näita mängu versiooni kõrval `MOD MENU LOADED`, ei laaditud modi üldse.
  Allolevad punktid aitavad.
- **Taaskäivita mäng**, kui see töötas, kui sa modi paigaldasid.
- Kontrolli, et mängu kaustas on `override.cfg` ja `mods\buckshot_modmenu.gd`. Kui ei, käivita uuesti
  paigaldaja (see pakub siis **Paranda**) või `install.bat` ja loe selle teateid.
- **Teisaldasid mängu** teisele kettale või teise Steami teeki? `override.cfg` sisaldab modifaili täielikku
  teed ja nimetab endiselt vana kausta. Käivita paigaldaja uuesti (alates v1.8.0 märkab see seda ja pakub
  **Paranda**) või `install.bat`.
- Kui `override.cfg` on olemas, kuid ei maini `BuckshotModMenu`, asendas selle mõni teine mod või tööriist. Käivita
  uuesti paigaldaja või `install.bat` või lisa rida käsitsi ([Käsitsi paigaldamine](Installation-et#manual-installation)).
- Kontrolli [mängu logist](#checking-the-game-log) `[ModMenu]` ridu.
- Mitmikmängus on menüü meelega väljas. F1 näitab siis ainult `MODIMENÜÜ ON MITMIKMÄNGUS VÄLJAS`.

## <a name="windows-says-windows-protected-your-pc"></a>Windows ütleb „Windows kaitses teie arvutit”

Paigaldajal pole digiallkirja, nii et SmartScreen peatab selle esimesel korral. Klõpsa **Lisateave**, siis
**Käivita siiski**. Et kontrollida, kas fail on ehtne, võrdle selle SHA256 kontrollsummat
väljalaskemärkmetega, vaata [Paigaldamine](Installation-et#windows-protected-your-pc). Või kasuta selle asemel zip-faili koos `install.bat`-iga.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>Paigaldaja ütleb „Buckshot Roulette'i ei leitud automaatselt.”

Klõpsa **Muuda...** ja vali mängu kaustast `Buckshot Roulette.exe`. Steamis: tee mängul paremklõps,
siis **Manage** → **Browse local files**. `install.bat`-iga anna kaust käsitsi, vaata
[Paigaldamine](Installation-et#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>„Mängu kausta ei saa kirjutada.”

Steam kaustas `C:\Program Files (x86)` vajab administraatoriõigusi. Paigaldajas klõpsa
**Käivita administraatorina**. Zip-failiga tee `install.bat`-il paremklõps ja vali **Käivita administraatorina**.

## <a name="the-installer-says--is-a-link"></a>Paigaldaja ütleb „... on link”

Mängu kaust, selle kaust `mods`, `override.cfg` või mõni muu fail, mida paigaldaja puudutaks, on sümbolink,
ühenduspunkt või kõvalink (näiteks loonud tööriist, mis viib mänge teisele kettale). Turvalisuse huvides
ei kirjuta paigaldaja ja `install.bat` kunagi linkide kaudu, sest link võib osutada ükskõik kuhu sinu arvutis.
Asenda link päris kausta või failiga (või suuna paigaldaja päris mängu kausta) ja proovi uuesti.

Link mängu kaustast *kõrgemal* asuvas kaustas ei sega: paigaldajad kirjutavad siis `override.cfg`-sse mängu kausta
päris tee.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>Paigaldaja ütleb „Paigaldatud on versioon ..., mis on sellest paigaldajast uuem.”

Sa käivitasid vanema paigaldaja. Laadi uusim alla
[uusimast väljalaskest](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). Kui sa tõesti
tahad vanemat versiooni, klõpsa **Paigalda ikkagi ...**; sinu seaded jäävad alles.

## <a name="the-setup-is-in-the-wrong-language"></a>Paigaldaja on vales keeles

Paigaldaja avaneb mängus määratud keeles või sinu Windowsi keeles, kui sa pole mängu veel
käivitanud. Klõpsa akna üleval paremal gloobusega nuppu, et valida mõni teine. Paigaldaja
ei jäta valikut meelde ega muuda mängus midagi.

## <a name="the-shell-display-doesnt-show-up"></a>Padrunite näidik ei ilmu

Näidik ilmub ainult **üksikmängu matši** ajal. Edetabeli rida on alati olemas. Padrunite
arvud ja padrunite rida ilmuvad ainult siis, kui meelespea või *padrunite järjekord* on sees; siis jäävad need
kogu matšiks (kahe laadimise vahel `TERAVAID 0 TÜHJE 0`). Ava menüü F1-ga ja kontrolli valikuid.

See asub üleval vasakul, kui sa seda ei liigutanud: kontrolli **Padrunite näidikut** lehe
[Graafika](Graphics-et#screen) vahekaardil EKRAAN.

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Padrun, mida nägin ühekordse telefoni või luubiga, jääb halliks

Mod tunneb telefoni ära mängu näidatava teksti järgi ja luubi mängija animatsiooni järgi.
Mängu uuendus võib mõlemat muuta. Kontrolli [mängu logi](#checking-the-game-log): rida
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` tähendab, et mod leidis mõlemad, ja
iga paljastus lisab rea nagu `[ModMenu] burner phone showed shell 4` või
`[ModMenu] magnifier showed shell 1`. Kui seal on `false` või paljastuse read puuduvad,
palun [teata sellest](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) koos oma
mänguversiooni ja keelega.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>Edetabeli rida ütleb EI, kuigi lülitasin petud välja

Nii on mõeldud. Kui mängu ajal oli pett või mod sees, jääb see mäng märgituks, isegi kui lülitad selle
uuesti välja: edetabelit pole, saavutusi pole. Sinu järgmine mäng algab puhtalt.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Ma ei saa enam luupi ega ühekordset telefoni

Nii on mõeldud, kui pett *padrunite järjekord* on sees: sa tead niikuinii iga padrunit. Vaata
[Luup ja ühekordne telefon](Cheats-and-mods-et#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Nupp [ KASUTA ] ütleb „AINULT SINU KÄIGUL” või „PRAEGU EI SAA”

**Täida elud**, **diiler 1 elule** ja **pööra rauas olev padrun** töötavad ainult üksikmängu matšis,
sinu käigul, kui on midagi teha (näiteks mitte täis eludega või kui diileril on jäänud ainult 1
elu).

## <a name="cheats-inactive-no-leaderboard-protection"></a>„PETUD EI TÖÖTA (EDETABELI KAITSE PUUDUB)”

Padrunite näidikus näidatakse seda kui `PETUD VÄLJAS: EDETABELI KAITSE PUUDUB`. Mod ei leidnud turvalist
viisi tulemuse saatmise või Steami saavutuste blokeerimiseks, näiteks seetõttu, et mängu uuendus muutis
midagi. Mõlema kaitsmiseks jäävad petud ja modid selles mängus passiivseks. Meelespea töötab endiselt. Palun [teata sellest](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
koos oma mänguversiooniga.

## <a name="the-game-looks-different"></a>Mäng näeb teistsugune välja

Lehel [Graafika](Graphics-et) on midagi muudetud. Ava menüü F1-ga: rida **Graafika** ütleb siis
`KOHANDATUD`, mitte `ORIGINAAL`. Ava see: tärn (\*) vahekaardi nime kõrval näitab, millistel vahekaartidel on muudetud
seadeid. Klõpsa **[ LÄHTESTA ]**, et minna kõigil vahekaartidel tagasi mängu algse välimuse juurde.

Liiga tume või liiga hele? Kontrolli **Heledust** vahekaardil EKRAAN; 100 % on originaal.

Kui kasutasid versioonides v0.9.9 kuni v1.0.5 **teravat graafikat**, viis mod selle üle 3D resolutsiooniks **Natiivne**.

## <a name="the-game-runs-slowly-or-stutters"></a>Mäng töötab aeglaselt või nõksub

Kõrgemad graafikaseaded maksavad jõudlust ja mäng ise on mõnes ruumis juba nõudlik.

1. Lülita graafikalehel sisse **FPS näidik**, et näha kaadrisagedust.
2. Kui **renderduse piir** on üle 2x, sea see esmalt tagasi 2x peale. Beeta on äärmiselt nõudlik.
3. Siis langeta **3D resolutsiooni** (näiteks 720p või 1080p koos FSR 1.0-ga), siis **MSAA-d**.
4. Vahekaardil DETAILID sea **varjude resolutsioon** tagasi 4096 peale ja **varjufilter** madalaks.
5. FXAA ja teravustamine ei maksa peaaegu midagi ja muudavad servad ikkagi puhtamaks.
6. Kontrolli, et **FPS piir** vahekaardil EKRAAN on väljas või üle soovitud kaadrisageduse.
7. **[ LÄHTESTA ]** annab tagasi mängu algse jõudluse.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>Pilt rebeneb või kaadrisagedus jääb 60 peale

Mõlemad tulenevad lehe [Graafika](Graphics-et#screen) vahekaardi EKRAAN seadetest **VSync** ja **FPS piir**.

- **Rebenemine** (horisontaalne lõige läbi pildi, kui kaamera liigub): sea VSync olekusse **Sees** või
  **Kiire**, kui sinu graafikadraiver seda toetab.
- **Kaadrisagedus kinni sinu monitori sagedusel** (näiteks 60): see on VSync **Sees**, nagu originaalis.
  Sea see rohkema FPS-i jaoks olekusse **Väljas** või **Kiire**. Kui kaadrisagedus jääb madalamale väärtusele, kontrolli **FPS piiri**.
- **Kiire** käitub nagu **Sees**, kui graafikadraiver seda ei toeta.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>Mäng hangus pärast graafikaseade muutmist

Kõige tõenäolisemalt sai graafikamälu otsa, tavaliselt [beeta renderduse piiriga](Graphics-et#beta-render-limit)
(4x, 8x või 16x) koos MSAA või TAA-ga. Mäng ei suuda seda püüda ja lõpetab reageerimise.

1. Vajuta **Ctrl+Alt+Del**, ava **tegumihaldur** ja lõpeta Buckshot Roulette seal.
2. Käivita mäng uuesti. Kui beeta oli sees, läheb mod ise tagasi renderduse piirile 2x ja näitab
   `RENDERDUSE PIIR TAGASI 2X: EELMINE MÄNG EI LÕPPENUD KORRALIKULT`. Kõik teised seaded jäävad.
3. Enne kui proovid beetat uuesti, lülita **MSAA ja TAA välja** ja proovi esmalt madalamat 3D resolutsiooni või 4x-i.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>„RENDERDUSE PIIR TAGASI 2X: EELMINE MÄNG EI LÕPPENUD KORRALIKULT”

Mäng suleti või jooksis kokku, kui beeta renderduse piir oli sees, nii et mod seadis selle ohutuse mõttes tagasi 2x peale.
Kõik muu jääb nii, nagu sa selle seadsid. Beeta saad lehel [Graafika](Graphics-et) uuesti sisse lülitada.
Kui see kordub, vaata [ülalolevat jaotist](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>Mod näitab vale keelt

Mod kasutab mängu enda seadetes määratud keelt. Muuda seda seal ja mod järgib kohe.
Kui tekst sinu keeles kõlab valesti, vaata [Tõlked](Translations-et).

## <a name="the-mod-stopped-working-after-a-game-update"></a>Mod lakkas pärast mängu uuendust töötamast

Eemalda mod, et ilma selleta mängida (paigaldaja → **Eemalda mod** või `uninstall.bat`), ja palun
[ava issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) koos uue
mänguversiooniga.

---

Ikka hädas? [Küsi Q&A-s](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
ja lisa oma modi versioon, mänguversioon ja logist `[ModMenu]` read.
