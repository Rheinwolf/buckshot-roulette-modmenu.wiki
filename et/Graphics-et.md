<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · **Eesti** · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> See leht on tõlgitud inglise keelest tehisintellekti abiga. Põhiversioon on [ingliskeelne tekst](Graphics); kui need erinevad, kehtib ingliskeelne. Parandused on väga oodatud: [kuidas aidata](Translations-et#help-with-the-translations).

Modimenüü (F1) rida **Graafika** avab eraldi lehe. See võib muuta mängu palju teravamaks,
kuni 8K pildini ja kaugemalegi, või hoida selle algset välimust. Saadaval alates modi versioonist **v1.1.0**,
1440p, 2160p ja eraldi supersamplingu seade alates **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
ja renderduse piir alates **v1.3.0**, kolm vahekaarti varjude, helgi, heleduse, teravustamise,
triibude silumise, VSynci ja FPS piiriga alates **v1.4.0**, varjude resolutsioon 32 kuni 262144, liigutatavad FPS ja padrunite näidikud ning silumislogi alates **v1.5.0**.
Alates **v1.6.0** on petudel ja modidel oma lehed ([Petud ja modid](Cheats-and-mods-et)); graafikaleht
ei muutunud.

![Graafikaleht, vahekaart KVALITEET](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Vahekaardid DETAILID ja EKRAAN</summary>

![Graafikaleht, vahekaart DETAILID](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Graafikaleht, vahekaart EKRAAN](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Näidisväärtused. Pildid näitavad menüüd inglise keeles; sinu mängus on see sinu keeles.*

## <a name="what-the-engine-can-do"></a>Mida mootor suudab

Mängu enda mootor, need seaded täiesti üles keeratud, renderdatud **15360×8640 (16K)** juures. Mitte
ühtegi uut tekstuuri ega mudelit: ainult see, mis paigaldatud mänguga kaasas on.

[![Diileri laud, renderdatud 15360x8640 juures ja vähendatud 3840x2160-ni](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![Vasakul: mängu enda 960x540 pilt. Paremal: sama vaade, renderdatud 15360x8640 juures](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![Diileri nägu: originaalis 192x108 pikslit, modiga 3072x1728 pikslit](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Veel renderdusi</summary>

![Mängija vaade lauale](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![Mängija vaade: originaal ja mod kõrvuti](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![Diiler lähedalt](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![Tualettruum](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![Defibrillaator ja kassetimakk](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![Klubi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Klubi külaline](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Kuidas need tehti:

- Iga pilt on **üks 15360×8640 kaader**, renderdatud GeForce RTX 3050-l (6 GB, madal profiil) umbes
  1 kaadriga sekundis, siis vähendatud 4K või 1080p peale, nii et iga nähtav piksel on 16 või 64
  renderdatud piksli keskmine.
- Seaded: tekstuurifilter anisotroopne 16x, varjude resolutsioon 16384, varjufilter Ultra, FXAA, triibude silumine,
  retrofilter väljas, helk väljas (helk poleks selles suuruses 6 GB sisse mahtunud). MSAA ja TAA olid väljas, nagu
  [beeta](#beta-render-limit) palub.
- Graafikamälu: renderduse jaoks kuni umbes 4,6 GB, lisaks sellele, mida Windows ja teised programmid juba kasutasid:
  tipul 5,6 kaardi 6 GB-st.
- Kaamera seisab mängu enda kaamerapositsioonides. Nende piltide jaoks töötas stseen ilma mängu
  skriptideta, nii et laual ei lebi midagi ja klõpsumärgid `[ ]` on alati nähtavad.
- „Originaali” pool on mängu enda 960×540 pilt koos selle retrofiltriga, suurendatud ilma silumiseta.
- Mängus on sama suurus 3D resolutsioon **4320p** koos supersamplinguga **200 %** ja renderduse piiriga
  **8x** 1080p või 1440p ekraanil (4K ekraanil 4x). Oota sellisel kaardil umbes 1 FPS-i.

## <a name="how-to-use-it"></a>Kuidas kasutada

- Lehel on kolm vahekaarti: **KVALITEET**, **DETAILID** ja **EKRAAN**. Klõpsa vahekaardil, et sellele minna. Tärn
  (\*) vahekaardi nime kõrval tähendab, et vähemalt üks seade sellel vahekaardil erineb originaalist.
- **Klõpsa** seadel, et minna järgmisele väärtusele, **paremklõpsa**, et minna tagasi eelmisele. Väärtused
  korduvad ringiga, nii et ainult vasaku hiirenupuga jõuab iga väärtuseni.
- Iga muudatus on kohe näha, ilma taaskäivituseta.
- **[ LÄHTESTA ]** viib kõik kolmel vahekaardil tagasi mängu algse välimuse juurde. **[ TAGASI ]** viib tagasi
  pealehele.
- Lehe allosa näitab alati praegust kaadrisagedust ja 3D resolutsiooni.
- Seaded salvestatakse ja rakendatakse järgmisel käivitamisel uuesti.

## <a name="settings"></a>Seaded

**Paks kiri** = mängu algne välimus ja vaikeväärtus.

### <a name="quality"></a>KVALITEET

| Seade | Väärtused | Mida teeb |
|---|---|---|
| **3D resolutsioon** | **Originaal**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Natiivne | Resolutsioon, milles 3D stseen renderdatakse. *Originaal* on mängu 960×540. *Natiivne* on sinu ekraan. Töötavad ka väärtused üle sinu ekraani: stseen renderdatakse suuremana ja vähendatakse. Niipea kui see pole *Originaal*, joonistatakse ka tekstid ja menüüd akna resolutsioonis teravalt. |
| **Supersampling** | **Väljas**, 125 %, 150 %, 200 % | Korrutab valitud 3D resolutsiooni, renderdab selle ja vähendab seda kõige puhtamate servade jaoks. Väga nõudlik. Töötab ka *Originaaliga*: 200 % renderdab 1920×1080 ja hoiab pikslilise välimuse. |
| **Renderduse piir** | **2x**, 4x (beeta), 8x (beeta), 16x (beeta) | Kui palju võib 3D resolutsioon sinu ekraani küljepikkust ületada. 2x on mootori enda piir. 4x, 8x ja 16x on beeta, mis läheb sellest kaugemale, vaata [Renderduse piir: 2x või 4x-16x?](#render-limit-2x-or-4x-16x). **Lülita esmalt MSAA ja TAA välja**, muidu võib mäng hanguda. Mõjub ainult siis, kui 3D resolutsioon pole *Originaal*. |
| **Skaleerimine** | **Bilineaarne**, FSR 1.0 | Kuidas 3D pilti suurendatakse, kui see on aknast väiksem (näiteks 720p 1440p monitoril). FSR 1.0 on teravam. Natiivses resolutsioonis või kõrgemal mõju pole. |
| **MSAA** | **Väljas**, 2x, 4x, 8x | Silub 3D objektide servi. Maksab palju jõudlust ja graafikamälu. |
| **FXAA** | **Väljas**, Sees | Silub servi järelefektina. Ei maksa peaaegu midagi, pilt muutub veidi pehmemaks. |
| **TAA** | **Väljas**, Sees | Silub servi ja virvendust mitme kaadri jooksul. Liikumisel võib hägustada. |

### <a name="details"></a>DETAILID

| Seade | Väärtused | Mida teeb |
|---|---|---|
| **Tekstuurifilter** | **Originaal**, Bilineaarne, Trilineaarne, Anisotroopne 2x, 4x, 8x, 16x | *Originaal* hoiab mängu pikslitäpsete ja sujuvate tekstuuride segu. Teised väärtused rakendavad kõigile 3D tekstuuridele üht filtrit. Anisotroopne filtreerimine hoiab tekstuurid lamedate nurkade all teravana, näiteks laual. |
| **Varjude resolutsioon** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | Valgusallikate varjukaardi suurus. Kõrgemad väärtused annavad teravamad varjuservad, kuid vajavad rohkem graafikamälu ja maksavad kaadrisagedust. 2048 juures muutuvad servad nähtavalt sakiliseks, sellest allpool kaob enamik varje. Mod kontrollib suurimat tekstuuri, mida sinu graafikakaart lubab (tänastel kaartidel 16384 või 32768): sellest üle kasutab ta seda piiri ja lisab väärtusele „(MAKS)”. Vaata [Varjude resolutsioon üksikasjalikult](#shadow-resolution-in-detail). |
| **Varjufilter** | Kõva, Väga madal, **Madal**, Keskmine, Kõrge, Ultra | Kui pehmed on varjude servad. *Kõva* on täiesti ilma pehmenduseta. Kõrge ja Ultra maksavad palju kaadrisagedust. |
| **Helk** | **Väljas**, Madal, Kõrge | Pehme kuma eredate valgusallikate ja pindade ümber. Ei kuulu algse välimuse juurde. |

### <a name="screen"></a>EKRAAN

| Seade | Väärtused | Mida teeb |
|---|---|---|
| **Heledus** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Teeb 3D stseeni heledamaks või tumedamaks. Menüüd, tekstid ja modi näidik jäävad samaks. Mängu enda üleminekud töötavad ikka peal. |
| **Teravustamine** | **Väljas**, 25 %, 50 %, 75 %, 100 % | Teravustusfilter 3D pildil, selgemate servade ja tekstuuride jaoks, ka pärast FXAA-d või TAA-d. Menüüsid ja tekste ei teravustata. Ei maksa peaaegu üldse kaadrisagedust. |
| **Retrofilter** | **Sees**, Väljas | Mängu enda värvide vähendamine. See on vaikimisi sees, nagu originaalis. Lülita välja sujuvate värviüleminekute jaoks. See asub kohe triibude silumise kohal, mis töötab kõige paremini, kui see on väljas. |
| **Triibude silumine** | **Väljas**, Sees | Silub nähtavaid värviastmeid tumedates üleminekutes. Kõige parem koos väljalülitatud retrofiltriga, sest retrofilter lisab meelega oma värviastmed. |
| **VSync** | **Sees**, Väljas, Adaptiivne, Kiire | *Sees* sünkroniseerib sinu monitoriga, ilma rebenemiseta. *Väljas* lubab rohkem FPS-i, kuid pilt võib rebeneda. *Adaptiivne* rebeneb ainult siis, kui kaadrisagedus langeb alla monitori sageduse. *Kiire* (mailbox) on ilma rebenemiseta ja väiksema sisendviivitusega; kõik graafikadraiverid seda ei toeta. |
| **FPS piir** | **Väljas**, 30, 60, 90, 120, 144, 165, 240 | Piirab kaadrisagedust. Vähem soojust ja ventilaatorimüra, eriti kui VSync on väljas. |
| **FPS näidik** | **Väljas**, Üleval paremal, All paremal, All keskel, All vasakul, Üleval vasakul, Üleval keskel | Näitab kaadrisagedust ja praegust 3D resolutsiooni valitud kohas, ka mängimise ajal, näiteks `60 FPS - 1920X1080`. |
| **Padrunite näidik** | **Üleval vasakul**, Üleval keskel, Üleval paremal, All paremal, All keskel, All vasakul | Koht, kus [padrunite näidik](Using-the-mod-et#the-shell-display) (arvud, padrunite rida ja edetabeli rida) matši ajal asub. Paremal või keskel joondub selle tekst selle poole järgi. Kui FPS näidik kasutab sama kohta, asub see kohe padrunite näidiku kohal, selle asemel et seda katta. |

## <a name="shadow-resolution-in-detail"></a>Varjude resolutsioon üksikasjalikult

Iga lamp mängus joonistab oma varju ühte ühisesse tekstuuri, **varjukaarti** (Godot nimetab seda
varjuatlaseks). Valitud väärtus on selle küljepikkus pikslites. Mäng jagab selle kaardi neljaks
veerandiks ja veerandid pesadeks: suur, lähedane valgusallikas saab suure pesa, väikesed ja kauged valgusallikad
jagavad veerandit kuni 8 × 8 pesaks. Algse 4096 juures on selline väike pesa 64 × 64 pikslit;
16384 juures 256 × 256.

Mida sa näed (testitud mängu laual, varjufilter *Kõva*):

| Väärtus | Mis juhtub |
|---|---|
| 32 - 1024 | Enamik varje kaob. 64 ja 128 juures ilmuvad lauale rõngamustrid („shadow acne”). |
| 2048 | Varjud on tagasi, selgelt sakiliste, nurgeliste servadega. |
| **4096** | Originaal. |
| 8192, 16384 | Teravamad, puhtamad varjuservad. |
| 32768 ja rohkem | Teravam ainult graafikakaardil, mis lubab nii suurt tekstuuri (vaata allpool). Muidu näeb välja täpselt nagu kaardi piir. |

Väärtusi alla 32 ei pakuta: pesa saaks vähem kui 2 pikslit, mootor ebaõnnestub siis igas
kaadris ja pilt muutub mustaks.

### <a name="the-automatic-check-max"></a>Automaatne kontroll: „(MAKS)”

Graafikakaart saab luua tekstuure ainult kuni teatud küljepikkuseni. Igal käivitamisel küsib mod kaardilt
seda piiri:

| Graafikakaardid (2026. aasta seisuga) | Suurim tekstuur |
|---|---|
| Intel (integreeritud ja Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, kuni RTX 5090-ni | 32768 |

Ükski arvuti graafikakaart ei luba täna rohkem kui 32768 (allikas:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Kui valid rohkem, kui sinu kaart lubab, kasutab mod kaardi piiri ja lisab väärtusele **(MAKS)**,
näiteks `65536 PX (MAKS)`. Midagi ei lähe katki. Ja kui ühel päeval tuleb välja kaart, mis lubab suuremaid tekstuure,
töötavad suuremad väärtused sellel lihtsalt, ilma modi uuenduseta.

### <a name="graphics-memory"></a>Graafikamälu

Varjukaart vajab 2 baiti piksli kohta. Mod annab päikesesarnaste (suunatud) valgusallikate kaardile sama
suuruse; kui stseen seda kasutab, kahekordistub mälu:

| Väärtus | Üks varjukaart | Mõlemad kaardid |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

Seega vajaks 131072 juba suure mäluga serveri graafikakaarti ja 262144 rohkem mälu, kui
ühelgi graafikakaardil täna on. Kui kaart lubab suurust, kuid mälu saab otsa, võivad varjud katki minna või
mäng hanguda, nagu [beeta renderduse piiri](#beta-render-limit) puhul. Siis sea väärtus jälle madalamaks.
## <a name="what-the-3d-resolution-means-on-your-monitor"></a>Mida 3D resolutsioon sinu monitoril tähendab

| Monitor | 2160p | 4320p | Kõrgeim renderduse piiriga 2x | Kõrgeim beetas |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAKS) 2x-ga, 7680×4320 4x-ga | 3840×2160 (4K) | 15360×8640 (16K) 8x-ga |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAKS) 2x-ga, 7680×4320 4x-ga | 5120×2880 (5K) | 15360×8640 (16K) 8x-ga |
| 3840×2160 | 3840×2160 (= Natiivne) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) 4x-ga |

Mäng töötab Godot 4.1 peal, mis renderdab 3D stseeni kõige rohkem **sinu ekraani kahekordses resolutsioonis
küljepikkuse kohta** (neli korda rohkem piksleid). Renderduse piiriga 2x on see kõige rohkem, mida saad, näiteks
*Natiivse* ja 200 % supersamplinguga. Kui resolutsioon ja supersampling koos nõuavad rohkem, kui renderduse piir
lubab, renderdab mod nii palju, kui lubatud, ja FPS näidik lisab **(MAKS)**, näiteks
2160p koos 150 % supersamplinguga 1440p ekraanil. Veerg *Kõrgeim beetas* on 4320p koos
200 % supersamplingu ja selleks vajaliku renderduse piiriga. Godot 4.1-l pole SMAA-d; veel siledamate servade jaoks lisa
MSAA, FXAA või TAA.

## <a name="render-limit-2x-or-4x-16x"></a>Renderduse piir: 2x või 4x-16x?

Renderduse piir otsustab, kui palju suurem võib 3D pilt olla sinu ekraanist, **küljepikkuse kohta**. Sellel
on tähtsust ainult siis, kui 3D resolutsioon ja supersampling koos nõuavad rohkem kui kaks korda sinu ekraani. Leht näitab
sama selgitust seade all.

- **2x** (vaikimisi) on see, mida mängu mootor ise suudab: kuni kahekordne laius ja kahekordne kõrgus
  sinu ekraanist, seega neli korda rohkem piksleid. Ohutu ja stabiilne igas arvutis.
- **4x, 8x ja 16x** on modi **beeta**: kuni 4, 8 või 16 korda küljepikkuse kohta. Mod renderdab stseeni
  peidetud, palju suuremasse pilti ja vähendab selle aknasse. Servad ja peened detailid muutuvad veelgi
  puhtamaks, kuid see on **äärmiselt nõudlik** ja mõeldud võimsatele graafikakaartidele. Lülita esmalt MSAA ja TAA välja.

Näide **1080p ekraanil** (1920×1080):

| Renderduse piir | Suurim 3D pilt | Vajalik |
|---|---|---|
| **2x** | 3840×2160 (4K) | kuni 2160p või 1080p koos 200 % supersamplinguga |
| 4x (beeta) | 7680×4320 (8K) | 4320p või 2160p koos 200 % supersamplinguga |
| 8x (beeta) | 15360×8640 (16K) | 4320p koos 200 % supersamplinguga, kõrgeim, mida mod pakub |
| 16x (beeta) | siin sama mis 8x | ainult 1080p-st väiksematel ekraanidel, näiteks 1366×768 |

Renderduse piir on seega ohutuspiir: jäta see 2x peale, kui sa just tõesti kõrgemale ei taha minna.

## <a name="beta-render-limit"></a>Beeta renderduse piir

Renderduse piir **4x**, **8x** ja **16x** läheb mootori 2x-st kaugemale. Aken lõpetab siis ise 3D joonistamise.
Peidetud pilt, mis on 2, 4 või 8 korda suurem kui sinu ekraani pilt, renderdab stseeni jälle kõige rohkem 2x juures ja
filter keskmistab selle tagasi aknasse. Mängu enda ekraaniefektid, nagu retrofilter,
on ikka peal. Klõpsud töötavad nagu tavaliselt. Varjud, heledus, helk, teravustamine ja triibude silumine
töötavad ka beetas.

- **See on beeta ja äärmiselt nõudlik.** Mõeldud selleks, et testida, mida võimas graafikakaart suudab.
  Integreeritud Inteli GPU sai 10240×5760 juures umbes 1 FPS-i, GeForce RTX 3050 (6 GB)
  15360×8640 juures umbes 1 FPS-i (vaata [Mida mootor suudab](#what-the-engine-can-do)).
- **Suurim pilt on 15360×8640 (16K):** 4320p koos 200 % supersamplinguga. Vajalik renderduse piir
  sõltub sinu ekraanist: 4K ekraanil 4x, 1080p ja 1440p juures 8x, väiksematel ekraanidel nagu
  1366×768 16x. Kui renderduse piir on madalam, renderdab mod nii palju, kui lubatud, ja FPS näidik lisab
  **(MAKS)**. Godot 4.1 piirab ka iga 3D pildi 16384 piksliga küljepikkuse kohta, igal graafikakaardil.
- **Lülita MSAA ja TAA välja, enne kui lähed üle 2x.** Leht ise tuletab seda meelde. Need töötavad ka
  beetas, kuid korrutavad graafikamälu. Mõõdetud integreeritud Inteli GPU-l:

  | 3D pildi piksli kohta | Graafikamälu |
  |---|---|
  | Ilma MSAA ja TAA-ta | umbes 26 baiti |
  | 8x MSAA | umbes 102 baiti rohkem |
  | TAA | umbes 53 baiti rohkem |

  15360×8640 juures on see ilma MSAA-ta umbes 3,5 GB ja 8x MSAA-ga umbes 17 GB. Teised kaardid erinevad:
  GeForce RTX 3050 vajas 15360×8640 juures FXAA ja varjude resolutsiooniga 16384, ilma MSAA,
  TAA ja helgita kuni umbes 4,6 GB.
- **Kui graafikamälu saab otsa, mäng hangub.** Godot ei suuda seda püüda. Vajuta Ctrl+Alt+Del,
  ava tegumihaldur ja lõpeta mäng seal.
- **Kokkujooksmise kaitse:** kui mäng ei lõpe korralikult, kui beeta on sees, läheb järgmine käivitamine tagasi
  renderduse piirile 2x ja näitab `RENDERDUSE PIIR TAGASI 2X: EELMINE MÄNG EI LÕPPENUD KORRALIKULT`. Kõik teised
  seaded jäävad nagu olid.

## <a name="other-aspect-ratios"></a>Muud kuvasuhted

16:10, 21:9 või muudel ekraanidel näitab mäng alati 16:9 pilti ja täidab ülejäänud ekraani mustade ribadega. Resolutsiooni
väärtused viitavad selle 16:9 pildi kõrgusele. Näiteks 1920×1200 ekraanil on pilt
1920×1080, nii et kõik töötab nagu 1080p ekraanil.

## <a name="suggestions"></a>Soovitused

| Sa tahad | Proovi |
|---|---|
| Algset välimust | **[ LÄHTESTA ]** |
| Algset pikslilist välimust, kuid puhaste servadega | Originaal, supersampling 200 % |
| Teravamat, kuid ikka originaalilähedast | Natiivne, retrofilter sees, tekstuurifilter originaal |
| Väga teravat võimsal graafikakaardil | Natiivne, supersampling 200 %, MSAA 4x, anisotroopne 16x, teravustamine 25 % |
| Nii teravat, kui mäng suudab (beeta, ainult tippgraafikakaardid) | 4320p, supersampling 200 %, renderduse piir 8x (4K ekraanil 4x), MSAA väljas, TAA väljas, FXAA sees |
| Teravamat nõrgal või integreeritud graafikal | 720p või 1080p, FSR 1.0, FXAA sees, teravustamine 50 % |
| Selgemaid varje | Varjude resolutsioon 8192, varjufilter keskmine või kõrge |
| Nurgelisi retrovarje | Varjude resolutsioon 2048, varjufilter kõva |
| Natuke rohkem FPS-i nõrgas arvutis | Varjude resolutsioon 2048 (sellest allpool kaob enamik varje) |
| Näidikud eest ära | Padrunite näidik ja FPS näidik all, näiteks all vasakul ja all paremal |
| Sujuvaid värve ilma retrovälimuseta | Retrofilter väljas, triibude silumine sees |
| Tumedad ruumid paremini nähtavad | Heledus 130 % või 150 % |
| Vaiksemat ja jahedamat arvutit | FPS piir 60 (või sinu monitori sagedus) |

## <a name="performance"></a>Jõudlus

Kõrgemad seaded maksavad jõudlust ja mäng ise on mõnes ruumis juba nõudlik. Nõrgal või
integreeritud graafikal võib *Natiivne* või rohkem kaadrisagedust poole võrra vähendada. Lülita sisse **FPS näidik**, et näha,
mida seade sinu arvutis maksab. Kui mäng nõksub, sea esmalt renderduse piir tagasi 2x peale, siis lülita
supersampling välja, siis langeta 3D resolutsiooni, siis MSAA-d, siis varjude resolutsiooni ja varjufiltrit.
Heledus, teravustamine, triibude silumine, VSync ja FPS piir ei maksa peaaegu midagi.

## <a name="good-to-know"></a>Hea teada

- Graafikaseaded muudavad ainult seda, kuidas mängu sinu enda ekraanil joonistatakse. Need **ei mõjuta kunagi
  edetabelit ega Steami saavutusi**.
- Need jäävad aktiivseks ka **mitmikmängus**, kus menüü ise on väljas. Nende muutmiseks mine tagasi
  üksikmängu.
- Mod kasutab Godot enda renderdusseadeid (renderduse mastaap, servade silumine, tekstuurifiltrid, varjukaardi suurus
  ja filter, stseeni säritus ja helk, triibude silumine, VSync, kaadrisageduse piir) ja näitab või peidab
  mängu enda värvide vähendamise filtrit. Teravustamine on modi väike ekraanivarjutaja, mis asub ainult 3D
  pildi peal. Beeta renderduse piiri jaoks lisab see oma peidetud pildi. See ei muuda mängu seadetefaili
  ega ühtegi mängufaili.
- **Ei pakuta:** ümbritsev varjutus (SSAO, SSIL), ekraaniruumi peegeldused ja helk ilma bloomita
  testiti mängu stseenidel ja need ei muuda seal midagi nähtavat. Vaatevälja ei saa muuta,
  sest mäng määrab selle igas kaadris ise.
- Vanemate versioonide seaded säilivad; uued seaded algavad originaalist. FPS näidik, mis oli enne v1.5.0 „sees”, jääb üles paremale.
- Seaded v1.1.0-st: vanad resolutsiooniväärtused **150 %** ja **200 %** muutuvad **Natiivseks** koos
  supersamplinguga 150 % või 200 %.
- Seaded v0.9.9 kuni v1.0.5: kui sul oli **terav graafika** sisse lülitatud, viib mod selle üle
  3D resolutsioonile **Natiivne**.
