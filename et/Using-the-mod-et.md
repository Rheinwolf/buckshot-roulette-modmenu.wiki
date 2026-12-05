<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · **Eesti** · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> See leht on tõlgitud inglise keelest tehisintellekti abiga. Põhiversioon on [ingliskeelne tekst](Using-the-mod); kui need erinevad, kehtib ingliskeelne. Parandused on väga oodatud: [kuidas aidata](Translations-et#help-with-the-translations).

## <a name="opening-the-menu"></a>Menüü avamine

Mängu peamenüüs näitab rida all vasakul kohe mängu versiooni järel, et mod on laaditud ja milline
versioon sul on: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Vajuta menüü avamiseks ja sulgemiseks **F1**. Igas mängusessioonis esimesel korral mängitakse lühike sissejuhatus: üks klõps
näitab kogu teksti, järgmine avab menüü.

**Esc** viib tagasi: lehelt pealehele ja pealehelt menüüst välja. Tagasilüke ning mängupuldi nupud Start ja B
teevad sama, nagu mängu enda menüüs. Kui menüü on avatud, ei saa all hoitud Esc sind kogemata mängust välja
viia.

Kui menüü on avatud, ei saa mäng ühtegi käsku. Klõpsa valikul, et see sisse või välja lülitada.

**F2** kasutab sinu käigul oma eset [*padrun taha*](Cheats-and-mods-et#custom-item-shell-to-the-back), kui see on
sees. Muidu jääb F2 mängule.

![Modimenüü](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Valikud

| Valik | Vaikimisi | Mida teeb | Edetabel ja saavutused |
|---|---|---|---|
| **Meelespea** | **sees** | Näitab, mitu teravat ja tühja padrunit on jäänud, ning rida, kus on üks padrun lasu kohta. Padrunid, mida nägid ühekordse telefoni või luubiga, on värvilised. | jäävad avatuks |
| **Suur näidik** | väljas | Teeb padrunite näidiku kaks korda suuremaks. | mõju pole |
| **Silumislogi** | väljas | Kirjutab, mida mod teeb, FPS-i, nõksud ja vead mängu kausta faili `mods\buckshot_modmenu.log`, rida-realt jooksvalt (kuni 128 MB). Vaata [Tõrkeotsing](Troubleshooting-et#the-debug-log). | mõju pole |
| **Petud** | väljas | Avab nelja vahekaardiga petulehe: padrunite järjekord, haavamatu, elude täitmine, diiler 1 elule, tõmmatava eseme valimine, sinu esemed laadimises, rauas oleva padruni pööramine, topeltkahju ja lõputud käerauad. Vaata [Petud ja modid](Cheats-and-mods-et). | blokeeritud |
| **Modid** | originaal | Avab kolme vahekaardiga modilehe: *diiler teab kõike* (hardcore-mäng), elud, padrunid ja esemed laadimises, esemete kogum ning oma ese *padrun taha*. Vaata [Petud ja modid](Cheats-and-mods-et#mods). | blokeeritud |
| **Graafika** | originaal | Avab kolme vahekaardiga graafikalehe: 3D resolutsioon kuni 8K, supersampling, beeta renderduse piir kuni 16x, MSAA, FXAA, TAA, tekstuurifiltrid, varjude kvaliteet, helk, retrofilter, heledus, teravustamine, triibude silumine, VSync, FPS piir ning FPS näidiku ja padrunite näidiku asukoht. Vaata [Graafika](Graphics-et). | mõju pole |

Sinu seaded salvestatakse ja jäävad samaks ka järgmisel mängu käivitamisel.

**Petud**, **Modid** ja **Graafika** avavad igaüks vahekaartidega lehe. Klõpsa vahekaardil, et sellele minna; tärn (\*)
vahekaardi nime kõrval tähendab, et seal on midagi muudetud. Klõps viib seade järgmisele väärtusele,
paremklõps eelmisele. **[ LÄHTESTA ]** taastab kogu lehe originaali, **[ TAGASI ]**
viib tagasi pealehele. Kõik üksikasjad on lehtedel [Petud ja modid](Cheats-and-mods-et) ja
[Graafika](Graphics-et).

## <a name="the-shell-display"></a>Padrunite näidik

Üksikmängu matši ajal näitab padrunite näidik modi teavet. See asub üleval vasakul;
saad selle viia teise nurka või üles või alla keskele valikuga **Padrunite näidik** lehe [Graafika](Graphics-et#screen)
vahekaardil EKRAAN.

![Padrunite näidik](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`TERAVAID 2 TÜHJE 3`**: järelejäänud padrunid (meelespea). Arvud jäävad ekraanile kogu
  matši ajaks; kahe laadimise vahel näitavad need `TERAVAID 0 TÜHJE 0`.
- **Padrunite rida**: üks padrun lasu kohta, esimene on rauas (kollane märk).
  - **Hall kontuur**: padrun, mida sa pole näinud.
  - **Punane / sinine**: terav / tühi. Ilma *padrunite järjekorrata* on värvilised ainult padrunid, mida **sina** nägid ühekordse telefoni või
    luubiga. Need nihkuvad, kui padruneid tulistatakse või välja visatakse, ja inverter
    pöörab need ümber. Padrunid, mida diiler vaatab, jäävad halliks. Pärast järgmist laadimist on kõik jälle hall.
  - Petuga **padrunite järjekord** on iga padrun värviline: täpne järjekord.
- Kui mängu värvipimeduse valik on sees, kasutavad padrunid selle värve (valge = terav, tumehall
  = tühi).
- **`HARDCORE`**: mod *diiler teab kõike* on sees: diiler teab iga padrunit.
- **`DUELL`**: *diiler teab kõike* ja *padrunite järjekord* on koos sees: duell võrdsetel tingimustel.
- **`PETUD`** / **`MODID`**: muud petud või modid on sees.
- **`F2 = PADRUN TAHA (2 JÄREL)`**: oma ese [*padrun taha*](Cheats-and-mods-et#custom-item-shell-to-the-back) on
  sees ja praeguses laadimises on jäänud nii mitu kasutust.
- **`RAUAS: ÜMBER PÖÖRATUD, TEADMATA`**: inverter pööras rauas oleva padruni ümber. Meelespea ei
  ütle, milleks see muutus, ja hoiab endisi arve.
- **`PETUD VÄLJAS: EDETABELI KAITSE PUUDUB`**: petud või modid on sees, kuid mod ei saa praegu tulemuse
  saatmist ja saavutusi kindlalt blokeerida, nii et need jäävad passiivseks (vaata allpool).
- **`EDETABEL: JAH / EI`**: kas see mäng võiks veel edetabelisse pääseda. See rida on
  matši ajal alati nähtav.

## <a name="leaderboard-and-achievements"></a>Edetabel ja saavutused

- Mäng saadab tulemusi ainult režiimis **Double or Nothing**, mängu lõpus.
- **Meelespea** näitab ainult seda, mida võiksid ise meeles pidada (mängu teatatud arvud,
  miinus padrunid, mida nägid tulistatuna või välja visatuna, pluss padrunid, mida ühekordne telefon või luup sulle näitasid).
  Edetabel jääb sellega avatuks.
- Niipea kui mängu ajal oli **pett või mod** sees, kasvõi hetkeks, või kasutati petunuppu, märgitakse see
  mäng: mod blokeerib selle saatmise ja ei lase mängu **Steami saavutusi** avada, kuni
  mäng läbi saab. Uuesti välja lülitamine märget ei eemalda. Järgmine mäng algab puhtalt.
- *Diiler teab kõike* teeb mängu raskemaks, kuid muudab reegleid, nii et see loeb modiks nagu teisedki.
- Esimese peti või esimese modi sisselülitamiseks puhta mängu keskel pead **klõpsama teist korda
  4 sekundi jooksul**, et sa mängu kogemata ei kaotaks.
- Kui mod ei saa tulemuse saatmist ja saavutusi kindlalt blokeerida (näiteks pärast mängu uuendust), jäävad petud
  ja modid selles mängus passiivseks. Menüü näitab siis
  `SEE MÄNG: PETUD EI TÖÖTA (EDETABELI KAITSE PUUDUB)`.
- **Mitmikmängus** on menüü ja kõik mängufunktsioonid väljas. Aktiivseks jäävad ainult sinu valitud graafikaseaded,
  sest need muudavad ainult seda, kuidas mängu sinu enda ekraanil joonistatakse.
- Graafikaseaded ei mõjuta kunagi edetabelit ega saavutusi.

Menüü allosa ütleb alati, mis seis on, näiteks `SEE MÄNG: EDETABEL VÕIMALIK` või
`SEE MÄNG: EDETABELIT POLE - PETT OLI SEES`. Väljaspool matši näitab see, mis juhtub
**järgmises** mängus.

## <a name="language"></a>Keel

Mod järgib automaatselt mängu keeleseadet. Vaata [Tõlked](Translations-et).
